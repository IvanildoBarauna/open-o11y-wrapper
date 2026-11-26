# Plano de implementação: Refactor da SDK de Observabilidade

**Data**: 2026-10-09  
**Spec**: [spec.md](spec.md)  
**Status**: Proposto

## Resumo

Substituir os adapters singleton e serviços atuais por uma SDK Python baseada em instância, com configuração central validada, fachadas de sinais, exporters OTLP configuráveis e instrumentação HTTP opcional. A versão major terá um contrato novo e documentará a migração. A ordem de resolução será por campo: argumento da instância > ambiente > YAML > padrão.

## Contexto técnico

- **Linguagem**: Python 3.9+.
- **Pacote**: manter distribuição Poetry/PyPI `otel-wrapper` e importar pelo pacote `otel_wrapper`.
- **Dependências base**: OpenTelemetry API/SDK, exporters OTLP gRPC e HTTP, parser YAML e validação de configuração.
- **Extras opcionais**: `fastapi`, `flask`, `requests`, `dotenv` e `auto` (agregado dos instrumentadores suportados).
- **Testes**: pytest, mocks e exporters em memória; sem rede em testes automatizados.
- **Protocolo padrão**: `http/protobuf`; `grpc` selecionável via configuração. A escolha segue a recomendação OTLP para uma nova SDK major.
- **Métrica de desempenho**: as fachadas não devem fazer I/O de exportação síncrono durante a gravação; usar processors/readers batch/periodic compatíveis com o SDK oficial.
- **Ambiente**: aplicação Python que exporta para Collector local/remoto compatível com OTLP.
- **Estado global**: providers criados pela SDK ficam vinculados à instância e são passados explicitamente aos instrumentadores suportados. A SDK não configura nem substitui providers globais; se um instrumentador selecionado não aceitar provider explícito, a ativação falha sem alterar o estado global.

## Arquitetura e fluxo

```text
Argumentos da instância ─┐
Variáveis do processo ───┼─> Config resolver/validator ─> TelemetryConfig imutável
otel-wrapper.yaml ──────┤                                   │
Padrões locais ─────────┘                                   ├─> providers/exporters habilitados
                                                           ├─> fachadas logs/metrics/traces
Integrações opcionais <── auto_instrument() ───────────────┘
                                                           │
                                            flush()/shutdown()
```

1. `Telemetry` carrega `.env` somente se opt-in, lê YAML implícito ou explícito e resolve cada campo seguindo a precedência estabelecida.
2. `TelemetryConfig` valida sinais, protocolo, URLs, endpoints por sinal, headers e atributos antes de construir providers.
3. Um provider/exporter é construído somente para cada sinal habilitado. Todos recebem os atributos de recurso do serviço.
4. As fachadas registram telemetria via OpenTelemetry; os processors/readers exportam em background para o destino resolvido.
5. `auto_instrument()` conecta instrumentadores oficiais solicitados; instrumentação de servidor recebe a app FastAPI/Flask e `requests` habilita instrumentação de cliente.
6. `flush()` e `shutdown()` delegam aos componentes habilitados em ordem determinística; shutdown é seguro quando repetido.

## Contrato Python proposto

```python
from otel_wrapper import Telemetry

telemetry = Telemetry(
    service_name="checkout",
    signals=("traces", "metrics", "logs"),
    endpoint="http://localhost:4318",
    protocol="http/protobuf",
)

with telemetry.traces.span("checkout.place_order", attributes={"order.id": "42"}):
    telemetry.logs.info("Order accepted", attributes={"order.id": "42"})
    telemetry.metrics.counter("orders.created", unit="{order}").add(
        1, attributes={"channel": "web"}
    )

telemetry.shutdown()
```

Pontos do contrato:

- `Telemetry(service_name, signals=..., config_file=..., load_dotenv=False, **overrides)` é a entrada pública; `signals` aceita qualquer subconjunto não vazio de `logs`, `metrics`, `traces`.
- `telemetry.logs.info|warning|error|exception(message, attributes=...)` registra logs estruturados. Não altera o root logger por padrão.
- `telemetry.metrics.counter(name, unit=None, description=None)` devolve instrumento com `.add(value, attributes=None)`; `histogram(...)` devolve `.record(value, attributes=None)`; `gauge(...)` devolve `.set(value, attributes=None)`.
- `telemetry.traces.span(name, attributes=None, kind=...)` é context manager e fecha o span em todos os caminhos de saída; `inject(carrier)` e `extract(carrier)` mantêm a propagação manual para transports próprios.
- `telemetry.auto_instrument(app=None, integrations=(...))` aceita `fastapi`, `flask` e `requests`; `app` é requerido para FastAPI/Flask e ignorado para instrumentação global de `requests`.
- Acesso a fachada desabilitada lança `SignalDisabledError`; configuração malformada lança `TelemetryConfigurationError`; extra ausente lança `MissingInstrumentationError` com nome de instalação.
- `flush(timeout=None)` e `shutdown(timeout=None)` são públicos e idempotentes.
- APIs de baixo nível de OpenTelemetry não fazem parte do caminho feliz. Exposição de provider/tracer bruto deve ser explicitamente separada como escape hatch e documentada como avançada.

## Contrato de configuração

Exemplo `otel-wrapper.yaml`:

```yaml
service:
  name: checkout
  environment: production
  attributes:
    team: payments
signals: [traces, metrics, logs]
exporter:
  protocol: http/protobuf
  endpoint: http://collector:4318
  headers: {}
  endpoints:
    traces: null
    metrics: null
    logs: null
logging:
  level: INFO
auto_instrumentation:
  integrations: []
```

- O YAML padrão é opcional; se existir, deve ser um mapping UTF-8 válido. `config_file=` explícito aponta para um arquivo obrigatório.
- As chaves YAML mapeiam para campos tipados equivalentes de `TelemetryConfig`; chaves desconhecidas devem produzir erro com caminho para evitar configuração ignorada.
- Para cada campo de destino/protocolo/serviço, resolver: argumento explícito > variável de ambiente > YAML > padrão. `.env` injeta valores no ambiente somente quando opt-in e não sobrescreve o processo.
- Variáveis OTLP oficiais a suportar: `OTEL_SERVICE_NAME`, `OTEL_RESOURCE_ATTRIBUTES`, `OTEL_EXPORTER_OTLP_PROTOCOL`, `OTEL_EXPORTER_OTLP_ENDPOINT`, `OTEL_EXPORTER_OTLP_HEADERS`, e seus overrides `OTEL_EXPORTER_OTLP_{TRACES,METRICS,LOGS}_{PROTOCOL,ENDPOINT,HEADERS}`. Manter `OTEL_LOG_LEVEL` e oferecer `logging.level` em YAML para configuração do nível dos logs.
- Nomes do protocolo público: `grpc` e `http/protobuf`. Default `http/protobuf`; sem endpoint explícito usa `http://localhost:4318`. gRPC sem endpoint explícito usa `http://localhost:4317`.
- Com gRPC, endpoint é autoridade/base de conexão. Com HTTP/protobuf, endpoint global é base e o exporter acrescenta a rota OTLP do sinal; endpoint específico de sinal é usado exatamente como URL final daquele sinal. Não concatenar caminhos duas vezes.
- Endpoint específico para sinal vence o global, após a precedência entre fontes. Override explícito com valor vazio é inválido.
- `service_name` é obrigatório na construção se `OTEL_SERVICE_NAME` não fornecer nome; não usar nome de pacote ou hostname como identidade silenciosa.
- As configurações de autenticação ficam em headers OTLP; segredos não são registrados em logs ou mensagens de erro.

## Organização de código proposta

```text
src/otel_wrapper/
├── __init__.py                 # exports: Telemetry, TelemetryConfig, erros públicos
├── client.py                   # instância, fachadas e ciclo de vida
├── config/
│   ├── models.py               # modelo validado
│   ├── loader.py               # YAML, env, dotenv opt-in e precedência
│   └── errors.py
├── signals/
│   ├── logs.py
│   ├── metrics.py
│   └── traces.py
├── exporters/
│   └── otlp.py                 # construção protocol-aware por sinal
└── instrumentation/
    ├── manager.py
    └── errors.py
tests/
├── unit/
├── integration/
└── contract/
```

Estrutura é orientação para o refactor da biblioteca existente; preservar `src/otel_wrapper` como raiz importável e remover módulos antigos que não façam mais parte da API.

## Estratégia de tratamento de falhas e segurança

- Validar toda configuração antes de registrar qualquer provider, evitando inicialização parcial por configuração inválida.
- Não capturar e suprimir erros de validação, instrumentação ou uso de sinal desabilitado; erros de exportação assíncrona devem seguir diagnóstico padrão do OpenTelemetry.
- Não apontar para backend externo proprietário por padrão; Collector local é destino seguro e explícito.
- Não sobrescrever ou alterar providers globais de terceiros. Criar providers por instância e passá-los explicitamente às integrações suportadas. Se a integração não aceitar provider explícito, falhar antes de instrumentar.
- Nunca incluir valores de headers/segredos em mensagens; sanitizar configuração ao reportar falhas.
- Instrumentação repetida da mesma app/integration será no-op registrado; instrumentar apps diferentes será permitido quando o instrumentador oficial suportar. FastAPI/Flask são aplicados por app. `requests` altera hooks do processo: a primeira configuração registra o provider e integrações seguintes com a mesma configuração são no-op; provider/configuração diferente gera `InstrumentationConflictError`.

## Plano de validação

- Testes de unidade para parsing YAML, descoberta de arquivo, precedência por campo, env/dotenv, campos vazios, validação e cálculo de endpoints por protocolo/sinal.
- Testes de contrato para exemplos públicos, seleção de sinais, erros públicos, assinatura de `Telemetry` e métodos das fachadas.
- Testes de integração com exporters em memória para logs, spans, atributos de recurso, contexto e métricas; sem Collector real na suíte normal.
- Testes de auto instrumentação com aplicações FastAPI/Flask de teste e cliente `requests` substituído/isolado; validar spans e idempotência.
- Testes de ciclo de vida com sucesso, exceção durante span, flush e shutdown repetidos.
- CI em Python 3.9, 3.10 e 3.11; build do wheel e validação dos extras de instalação.
- Atualizar exemplos e README; exemplos devem ser executáveis contra Collector local quando o desenvolvedor o fornece e não fazer parte de testes dependentes de rede.

## Sequência de entrega

1. Fixar o contrato público, modelo de configuração e erros; implementar o resolver com testes de precedência.
2. Criar providers/exporters independentes por sinal e fachada `Telemetry`; validar cada sinal isoladamente e em combinação.
3. Implementar APIs manuais padronizadas, correlação de logs e métricas cacheadas.
4. Acrescentar instrumentadores opcionais FastAPI, Flask e `requests` e o gerenciador idempotente.
5. Implementar flush/shutdown, erros globais claros e exemplos de configuração YAML, ambiente e instância.
6. Remover superfície legada, atualizar dependências/CI, README e guia de migração para a major.

## Riscos e verificações técnicas

- **Providers globais**: validar que as versões escolhidas de FastAPI, Flask e Requests aceitam providers explícitos. O requisito é não alterar estado global; integração incompatível deve falhar antes de instrumentar.
- **Semântica de logs**: correlacionar logs gerados dentro de spans exige integração correta do SDK de logs. Não instalar handler no root logger implicitamente; avaliar um bridge opcional como requisito separado.
- **Gauge**: a API de métricas OpenTelemetry atual usa observable gauge com callbacks; a facade `.set()` precisa armazenar valores por atributos e atualizar o estado observado sem recriar o instrumento.
- **Compatibilidade de exporters**: confirmar versão e disponibilidade de exporters gRPC e HTTP/protobuf dentro das faixas suportadas de OpenTelemetry em Python 3.9 antes de fixar limites no pacote.
- **Semver**: coordenar versão major do pacote, release PyPI e breaking changes na mesma janela de publicação.

## Próximos artefatos

- `research.md`: validar compatibilidade de providers explícitos nas versões suportadas.
- `quickstart.md`: exemplos de Collector, configuração por `.env`, instância e YAML.
- `tasks.md`: decompor implementação em tarefas após revisão deste plano; este documento permanece um plano, não autorização para executar o refactor.
