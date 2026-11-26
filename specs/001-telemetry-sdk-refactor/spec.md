# Especificação: Refactor da SDK de Observabilidade

**Data**: 2026-10-09  
**Status**: Draft  
**Entrada**: Refactor da biblioteca para simplificar instrumentação automática e manual de aplicações Python, suportar uso independente de logs, métricas e traces e tornar explícita a configuração do destino por ambiente, instância ou YAML.

## Cenários de usuário e testes

### US1 — Instalar a SDK e configurar o destino (Prioridade: P1)

Como pessoa desenvolvedora Python, quero configurar uma única instância da SDK com o nome do serviço e o destino OTLP, para enviar telemetria a um Collector local ou remoto sem conhecer os detalhes dos exporters do OpenTelemetry.

**Por que P1**: Sem uma configuração confiável, nenhum dos demais fluxos envia dados ao destino esperado.

**Teste independente**: Criar a SDK em um processo isolado e verificar, sem rede, os providers, protocolo e endpoints resolvidos para cada sinal.

**Cenários de aceite**:

1. Dada uma instância com endpoint e protocolo explícitos, quando a SDK é criada, então todos os sinais habilitados usam esses valores, salvo overrides por sinal.
2. Dadas variáveis de ambiente, um arquivo YAML e valores padrão, quando mais de uma fonte define o mesmo campo, então prevalece instância, ambiente, YAML e padrão, nessa ordem.
3. Dado nenhum destino configurado, quando a SDK é criada, então o destino é o Collector local: gRPC em `localhost:4317` ou HTTP/protobuf em `localhost:4318`.
4. Dado `load_dotenv=True`, quando a instância é criada, então o `.env` é carregado sem substituir variáveis que já existiam no processo.
5. Dada configuração YAML inválida, quando a SDK é criada, então ocorre um erro de configuração que identifica arquivo e campo sem iniciar exportadores parcialmente.

### US2 — Instrumentar traces automaticamente para HTTP (Prioridade: P1)

Como pessoa desenvolvedora de uma aplicação web ou cliente HTTP, quero habilitar instrumentação para FastAPI, Flask e `requests`, para obter traces de entrada e saída sem criar spans de infraestrutura manualmente.

**Por que P1**: A instrumentação automática é o caminho de menor fricção solicitado para adotar a SDK.

**Teste independente**: Instrumentar uma aplicação FastAPI ou Flask e uma chamada `requests` em testes isolados; verificar spans exportados para um exporter de teste.

**Cenários de aceite**:

1. Dado FastAPI ou Flask habilitado e uma requisição recebida, quando a rota é executada, então um span HTTP de servidor é criado com atributos semânticos consistentes.
2. Dada a integração `requests` habilitada, quando a aplicação faz uma chamada HTTP de saída, então um span cliente é criado e o contexto de trace é propagado.
3. Dada uma integração opcional não instalada, quando ela é solicitada, então a SDK informa qual extra instalar sem impedir o uso dos demais sinais.
4. Dada uma integração já aplicada à mesma aplicação, quando a instrumentação for solicitada novamente, então não há instrumentação duplicada.

### US3 — Registrar sinais manualmente com contrato padronizado (Prioridade: P1)

Como pessoa desenvolvedora, quero criar logs, métricas e spans por métodos simples e consistentes, para instrumentar regras de negócio sem depender diretamente das APIs de baixo nível do OpenTelemetry.

**Teste independente**: Usar cada fachada manualmente e conferir os dados emitidos em exporters de teste, sem depender de frameworks HTTP.

**Cenários de aceite**:

1. Dado um span criado por context manager, quando seu bloco termina normalmente ou com exceção, então o span é encerrado e a exceção é registrada conforme convenções OpenTelemetry.
2. Dado um log criado dentro de um span ativo, quando exportado, então carrega os atributos comuns e a correlação de trace disponível.
3. Dada uma métrica Counter, Histogram ou Gauge, quando atualizada, então o instrumento mantém identidade estável e recebe atributos de forma consistente.
4. Dado atributos comuns na instância e atributos específicos no sinal, quando exportados, então os atributos específicos podem complementar/substituir valores comuns com regra documentada.

### US4 — Usar somente um ou alguns sinais (Prioridade: P1)

Como pessoa desenvolvedora que precisa apenas de logs, apenas de métricas ou apenas de traces, quero habilitar somente esses sinais, para reduzir configuração, dependências operacionais e recursos inicializados.

**Teste independente**: Inicializar uma instância por sinal e verificar que apenas o provider/exporter solicitado é criado e utilizável.

**Cenários de aceite**:

1. Dado `signals=("metrics",)`, quando a SDK é inicializada, então só o provider/exporter de métricas é criado.
2. Dado acesso a uma fachada desabilitada, quando um método dessa fachada é chamado, então é levantado erro claro indicando como habilitar o sinal.
3. Dada falha de configuração de um sinal não habilitado, quando a SDK inicia, então essa falha não bloqueia o sinal que foi habilitado.

### US5 — Encerrar exportação corretamente (Prioridade: P2)

Como pessoa desenvolvedora ou responsável pelo runtime, quero descarregar e encerrar os providers explicitamente, para evitar perda de telemetria em encerramentos normais.

**Teste independente**: Emitir telemetria, executar `flush()` e `shutdown()` e verificar chamadas aos providers, inclusive repetindo cada operação.

**Cenários de aceite**:

1. Quando `flush()` é chamado, então todos os sinais habilitados recebem flush.
2. Quando `shutdown()` é chamado, então todos os sinais habilitados são encerrados e chamadas repetidas são seguras.

## Casos limite

- Endpoint global e endpoint específico de sinal são ambos configurados; o específico vence para aquele sinal.
- Valor de ambiente existe, mas está vazio ou malformado; a configuração falha de forma explícita, sem cair silenciosamente em outro destino.
- YAML não existe no caminho explícito; inicialização informa o arquivo ausente. YAML padrão ausente é permitido.
- FastAPI, Flask ou `requests` não estão instalados; somente a integração solicitada falha, com orientação de extra.
- Providers globais OpenTelemetry já foram definidos ou conflitantes por outra biblioteca; a SDK não substitui silenciosamente o estado global.
- `requests` já foi instrumentado em nível de processo por outra instância; a SDK deve evitar segunda aplicação ou reportar configuração incompatível.
- Usuário inicializa mais de uma instância com configurações divergentes no mesmo processo; o conflito global deve ser diagnosticável e documentado.
- Exportação falha após inicialização; os métodos de negócio continuam sem exceções de rede síncronas, e o erro segue a política de diagnóstico da SDK.
- Apenas um sinal está habilitado; recursos e configuração dos outros sinais não são necessários.

## Requisitos

### Funcionais

- **FR-001**: A SDK MUST oferecer uma instância pública com nome de serviço, seleção de sinais e configuração opcional.
- **FR-002**: A SDK MUST expor fachadas independentes para logs, métricas e traces e permitir habilitar qualquer subconjunto dos três sinais.
- **FR-003**: A SDK MUST oferecer instrumentação HTTP automática para FastAPI, Flask e `requests` usando bibliotecas oficiais do ecossistema OpenTelemetry.
- **FR-004**: A SDK MUST permitir criar logs estruturados, Counter, Histogram, Gauge e spans manuais sem exigir tipos de implementação do OpenTelemetry no contrato de uso comum.
- **FR-005**: A SDK MUST aceitar OTLP/gRPC e OTLP/HTTP-protobuf.
- **FR-006**: A SDK MUST aceitar configurações por argumentos da instância, variáveis de ambiente e arquivo YAML, resolvendo cada campo na ordem instância > ambiente > YAML > padrão.
- **FR-007**: A SDK MUST procurar `otel-wrapper.yaml` no diretório atual por padrão e aceitar caminho alternativo explícito.
- **FR-008**: A SDK MUST carregar `.env` somente quando solicitado e preservar variáveis já definidas no processo.
- **FR-009**: A SDK MUST permitir endpoint global e endpoint específico para cada sinal; endpoint por sinal MUST vencer o endpoint global.
- **FR-010**: A SDK MUST usar Collector local como padrão e tornar protocolo, endpoint e overrides por sinal claros na documentação e nas mensagens de inicialização.
- **FR-011**: A SDK MUST fornecer `flush()` e `shutdown()` idempotentes para os sinais habilitados.
- **FR-012**: A SDK MUST apresentar erros de configuração e dependências opcionais com ação corretiva, sem fallback silencioso para destino remoto.
- **FR-013**: A versão major MUST remover `wrapper_builder`, `OpenObservability` e a antiga API de serviços como contrato público; README e notas de migração MUST explicar a mudança.
- **FR-014**: A distribuição MUST suportar Python 3.9 ou superior e separar instrumentadores opcionais em extras instaláveis.
- **FR-015**: A SDK MUST associar atributos de recurso do serviço aos sinais e incluir contexto de trace nos logs quando disponível.

### Entidades principais

- **Telemetry**: Instância de execução que possui configuração resolvida, fachadas de sinais habilitadas e ciclo de vida.
- **TelemetryConfig**: Configuração tipada do serviço, protocolo, destinos, recursos, sinais e instrumentação automática.
- **SignalFacade**: Interface de alto nível específica para logs, métricas ou traces.
- **Instrumentation**: Integração automática solicitada para uma biblioteca HTTP e seu estado de instalação/aplicação.
- **Resource attributes**: Identidade e atributos estáveis do serviço anexados aos dados exportados.

## Critérios de sucesso

- **SC-001**: Uma pessoa usuária consegue iniciar os três sinais e configurar um Collector por código em até 5 linhas de configuração, sem importar APIs do OpenTelemetry.
- **SC-002**: Uma pessoa usuária consegue configurar o destino por YAML ou por variáveis de ambiente sem editar o código da aplicação.
- **SC-003**: Uma aplicação que habilita um único sinal cria apenas o provider/exporter correspondente.
- **SC-004**: Cada integração HTTP suportada gera spans verificáveis em testes sem acesso de rede externo.
- **SC-005**: Todos os cenários de precedência e seleção de sinal são verificáveis em testes automatizados isolados.
- **SC-006**: A instalação base não instala FastAPI, Flask, `requests` ou python-dotenv; cada dependência opcional está documentada como extra.
- **SC-007**: Usuários da versão atual encontram exemplos de migração e uma lista explícita das chamadas públicas removidas.

## Premissas

- A mudança será uma versão major sem compatibilidade de execução para a API antiga.
- O protocolo padrão será HTTP/protobuf; gRPC continuará selecionável.
- Destinos padrão: `http://localhost:4318` para HTTP/protobuf e `http://localhost:4317` para gRPC.
- A auto instrumentação inicial cria traces HTTP; logs e métricas de negócio são registrados manualmente pela SDK. Instrumentadores podem expor outras medições apenas quando fizerem parte do suporte oficial da integração.
- O nome padrão do arquivo YAML é `otel-wrapper.yaml` e sua localização implícita é o diretório de trabalho do processo.
- O carregamento opt-in de `.env` não substitui variáveis existentes no processo; variáveis de ambiente provenientes do shell vencem valores carregados do arquivo.
- A SDK usa exporters OTLP e o destino pode ser qualquer Collector ou backend compatível, sem dependência de vendor.
- Inicialização de providers OpenTelemetry tem limitações globais no processo; instâncias múltiplas com configuração divergente serão detectadas e reportadas, não reconfiguradas silenciosamente.

## Fora de escopo nesta versão

- Instrumentação automática de Django, bancos de dados, mensageria, jobs e bibliotecas além de FastAPI, Flask e `requests`.
- Instalação automática de pacotes opcionais em runtime.
- Configurar ou provisionar um Collector, backend, dashboard ou credenciais externas.
- Compatibilidade de wire format com exporters não OTLP.
