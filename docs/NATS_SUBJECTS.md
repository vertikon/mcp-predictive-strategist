# NATS Subjects Documentation

Este documento descreve todos os subjects NATS utilizados no MCP-HULK para comunicação entre serviços.

## Visão Geral

O MCP-HULK utiliza NATS JetStream para comunicação assíncrona entre componentes. Os subjects seguem o padrão hierárquico do NATS.

## Convenções de Nomenclatura

- **Formato:** `mcp-predictive-strategist.<componente>.<ação>.<recurso>`
- **Exemplo:** `mcp-predictive-strategist.state.update.mcp`
- **Wildcards:** `*` para qualquer palavra, `>` para qualquer sufixo

## Subjects por Componente

### State Management (B3)

#### Estado de MCPs
- `mcp-predictive-strategist.state.mcp.create` - Criação de novo MCP
- `mcp-predictive-strategist.state.mcp.update` - Atualização de MCP existente
- `mcp-predictive-strategist.state.mcp.delete` - Exclusão de MCP
- `mcp-predictive-strategist.state.mcp.snapshot` - Criação de snapshot de estado

#### Eventos de Estado
- `mcp-predictive-strategist.state.events.>` - Todos os eventos de estado
- `mcp-predictive-strategist.state.events.mcp` - Eventos relacionados a MCPs
- `mcp-predictive-strategist.state.events.template` - Eventos relacionados a templates
- `mcp-predictive-strategist.state.events.deployment` - Eventos relacionados a deployments

#### Cache
- `mcp-predictive-strategist.state.cache.invalidate` - Invalidação de cache
- `mcp-predictive-strategist.state.cache.update` - Atualização de cache

### MCP Protocol (B2)

#### Operações MCP
- `mcp-predictive-strategist.mcp.generate` - Geração de projeto MCP
- `mcp-predictive-strategist.mcp.validate` - Validação de projeto MCP
- `mcp-predictive-strategist.mcp.deploy` - Deploy de projeto MCP
- `mcp-predictive-strategist.mcp.status` - Status de operações MCP

#### Handlers
- `mcp-predictive-strategist.mcp.handlers.>` - Todos os handlers MCP
- `mcp-predictive-strategist.mcp.handlers.tools` - Handlers de tools
- `mcp-predictive-strategist.mcp.handlers.resources` - Handlers de resources

### AI Layer (B6)

#### Operações de IA
- `mcp-predictive-strategist.ai.chat` - Requisições de chat
- `mcp-predictive-strategist.ai.rag` - Operações de RAG
- `mcp-predictive-strategist.ai.memory` - Operações de memória
- `mcp-predictive-strategist.ai.finetune` - Operações de fine-tuning

#### Modelos
- `mcp-predictive-strategist.ai.models.>` - Operações com modelos
- `mcp-predictive-strategist.ai.models.load` - Carregamento de modelo
- `mcp-predictive-strategist.ai.models.unload` - Descarregamento de modelo

### Infrastructure (B7)

#### Mensageria
- `mcp-predictive-strategist.infrastructure.messaging.>` - Mensagens de infraestrutura
- `mcp-predictive-strategist.infrastructure.storage.>` - Operações de storage
- `mcp-predictive-strategist.infrastructure.compute.>` - Operações de compute

### Services Layer (B15)

#### Orquestração
- `mcp-predictive-strategist.services.orchestration.>` - Operações de orquestração
- `mcp-predictive-strategist.services.workflows.>` - Workflows de serviços

### Monitoring (B14)

#### Métricas
- `mcp-predictive-strategist.monitoring.metrics.>` - Publicação de métricas
- `mcp-predictive-strategist.monitoring.alerts` - Alertas do sistema

#### Health Checks
- `mcp-predictive-strategist.monitoring.health.>` - Health checks de componentes

## Padrões de Uso

### Request/Response
Para operações síncronas, use o padrão request/reply do NATS:
- **Request:** `mcp-predictive-strategist.<componente>.<ação>`
- **Reply:** `_INBOX.<unique-id>`

### Pub/Sub
Para eventos assíncronos:
- **Publisher:** Publica em `mcp-predictive-strategist.<componente>.<evento>`
- **Subscriber:** Subscreve em `mcp-predictive-strategist.<componente>.<evento>` ou `mcp-predictive-strategist.<componente>.>` para múltiplos eventos

### JetStream
Para garantia de entrega e persistência:
- **Stream:** `MCP_HULK_STREAM`
- **Consumer:** `mcp-predictive-strategist-consumer-<componente>`

## Exemplos de Uso

### Publicar Evento de Criação de MCP
```go
nc.Publish("mcp-predictive-strategist.state.mcp.create", data)
```

### Subscrever a Todos os Eventos de Estado
```go
nc.Subscribe("mcp-predictive-strategist.state.events.>", handler)
```

### Request/Response para Validação
```go
msg, err := nc.Request("mcp-predictive-strategist.mcp.validate", data, timeout)
```

## Segurança

- Todos os subjects são prefixados com `mcp-predictive-strategist.` para evitar conflitos
- Use autenticação NATS para proteger os subjects
- Considere usar JetStream para operações críticas que requerem garantia de entrega

## Manutenção

Este documento deve ser atualizado sempre que novos subjects forem adicionados ao sistema.

**Última atualização:** 2025-11-18

