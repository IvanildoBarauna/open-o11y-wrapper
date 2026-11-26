# Pesquisa técnica: Refactor da SDK de Observabilidade

**Data**: 2026-10-09  
**Status**: Pesquisa inicial; validar novamente ao iniciar implementação.

## Decisões confirmadas

| Tema | Decisão | Motivo |
|---|---|---|
| Natureza do pacote | SDK Python, não API de serviço | O consumidor integra a biblioteca no processo da própria aplicação. |
| Migração | Major com quebra da API atual | Simplifica o contrato novo; requer guia de migração. |
| Construção | Instância explícita `Telemetry` | Evita singleton de domínio e deixa dependências/configuração visíveis. |
| Seleção de sinais | Instância aceita qualquer subconjunto de logs, métricas e traces | Atende consumidores de um único sinal e evita criar exporters inúteis. |
| Auto instrumentação | FastAPI, Flask e `requests` | Cobre HTTP de entrada/saída inicialmente com instrumentadores oficiais opcionais. |
| Protocolo | OTLP/gRPC e OTLP/HTTP-protobuf | Compatibilidade com Collector em diferentes ambientes. |
| Precedência | Instância > ambiente > YAML > padrões | Permite valores de deploy no processo e overrides locais explícitos. |
| `.env` | Opt-in | Evita leitura/modificação ambiental inesperada em produção. |
| YAML | Busca `otel-wrapper.yaml` e permite caminho explícito | Mantém descoberta simples e permite configuração fora do diretório atual. |
| Runtime | Python 3.9+ | Mantém a faixa atual declarada pelo pacote. |
| Destino padrão | Collector local | Evita envio silencioso a backend externo; portas variam por protocolo. |
| Protocolo padrão | HTTP/protobuf | Segue a recomendação OTLP para nova SDK; gRPC permanece configurável. |

## Evidências do repositório

- `pyproject.toml` declara Python `^3.9`, Pydantic 2, exporters OTLP e instrumentação `requests` como dependências base.
- `src/otel_wrapper/deps_injector.py` cria trace, log e metric exporters sempre, e os adapters mantêm singletons de classe.
- Os três adapters usam gRPC e `OTEL_EXPORTER_OTLP_ENDPOINT`; o DTO define endpoints individuais, mas os adapters consultados não consomem os valores individuais.
- `src/otel_wrapper/__init__.py` também expõe `OpenObservability`, enquanto README documenta principalmente `wrapper_builder`.
- `tests/conftest.py` injeta ambiente globalmente e `tests/mocks.py` substitui módulos OpenTelemetry por mocks; testes de integração reais devem evitar depender desses mocks globais.
- A suíte não foi validada nesta sessão: `poetry run pytest -q` não encontrou o executável `pytest` no ambiente recém-criado.

## Referências técnicas a validar durante implementação

- [OpenTelemetry Python: instrumentação baseada em código](https://opentelemetry.io/docs/languages/python/instrumentation/) — padrões de providers e instrumentação manual.
- [OpenTelemetry Python: bibliotecas instrumentadas](https://opentelemetry.io/docs/languages/python/libraries/) — catálogo e pacotes de instrumentação disponíveis.
- [Especificação OTLP exporter](https://opentelemetry.io/docs/specs/otel/protocol/exporter/) — defaults de protocolo, portas e formação de endpoints por sinal.
- [FastAPI Instrumentor](https://opentelemetry-python-contrib.readthedocs.io/en/latest/instrumentation/fastapi/fastapi.html), [Flask Instrumentor](https://opentelemetry-python-contrib.readthedocs.io/en/latest/instrumentation/flask/flask.html) e [Requests Instrumentor](https://opentelemetry-python-contrib.readthedocs.io/en/latest/instrumentation/requests/requests.html) aceitam tracer provider explícito; FastAPI e Flask também aceitam meter provider explícito.
- Confirmar nas versões de dependência escolhidas os nomes dos extras oficiais para FastAPI, Flask, Requests e OTLP HTTP exporter; manter cada integração opcional.
- Confirmar a semântica das variáveis OTLP oficiais para endpoint global, endpoint por sinal, protocolo, headers e rota HTTP por sinal.

## Perguntas técnicas fechadas por este plano

- Instrumentação automática na primeira entrega é centrada em traces HTTP; criação de logs e métricas de negócio continua manual via fachadas.
- Métricas produzidas por uma integração automática só são garantidas quando o instrumento oficial da integração as fornecer nessa versão; não prometer métricas de framework próprias.
- Configuração incorreta falha antes de registrar providers; falha de rede do exporter ocorre no fluxo assíncrono oficial.
- Providers ficam vinculados à instância e são passados explicitamente às integrações suportadas; a SDK não altera providers globais registrados por outras bibliotecas.
- Para integrações que não aceitem provider explícito, `auto_instrument()` falha antes de aplicar instrumentação, informando a integração incompatível. Validar suporte nas versões fixadas é uma tarefa de implementação, não uma decisão em aberto.
- OTLP recomenda HTTP/protobuf como padrão de protocolo salvo quando um SDK estável já tenha estabelecido outro padrão; esta versão major adota HTTP/protobuf e mantém gRPC disponível. O endpoint OTLP/HTTP global é base e ganha `/v1/{signal}`; endpoint específico de sinal é usado como informado.
- `requests` aplica monkeypatch em nível de processo, embora aceite tracer provider explícito. Por isso, a primeira ativação vence; reuso idêntico é no-op e provider/configuração divergente em outra instância gera erro explícito.
