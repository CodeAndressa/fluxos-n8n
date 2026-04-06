# Scrum Master

## Visão Geral

Workflow n8n criado para apoiar o planejamento e o encerramento de sprint de forma automatizada. Nesta versão de portfólio, o fluxo foi adaptado para usar **backlog mockado**, criação de sprint simulada, fechamento simulado e envio mockado de relatório.

## O que o fluxo demonstra

- leitura e normalização de backlog
- priorização objetiva para montagem de sprint
- seleção de itens com base em capacidade e criticidade
- agrupamento de issues escolhidas
- simulação de criação, início e encerramento de sprint
- geração automática de relatório HTML

## Fluxos incluídos

### Planejamento da sprint

```text
Planejar sprint (demo)
  → Mock backlog
  → Normalizar dados
  → Planejador de Sprint Preone
  → Agrupa issues da Sprint
  → Criar sprint mock
  → Adicionar chamados à sprint mock
  → Iniciar sprint mock
  → Geração de HTML
  → Registrar envio de report mock
```

### Encerramento da sprint

```text
Concluir sprint (demo)
  → Buscar sprint ativa mock
  → Concluir sprint mock
```

## Ajustes feitos para portfólio

- triggers agendados substituídos por triggers manuais
- Jira e HTTP Requests reais substituídos por nós mockados
- envio real por e-mail substituído por saída simulada
- backlog e sprint ativa convertidos para dados de exemplo
- HTML do relatório simplificado para versão neutra
- credenciais removidas
- sticky notes removidos
- `pinData` limpo
- workflow marcado como `active: false`

## Arquivo principal

Importe o arquivo `SCRUM MASTER - CRIAÇÃO DE SPRINTS - jira.json` no n8n para visualizar o fluxo.

## Observações

- A lógica do planejador foi preservada para demonstrar priorização e alocação de capacidade.
- O relatório final continua útil como preview do que seria enviado em uma automação real.
