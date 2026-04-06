# Assistente Jira N1

## Visão Geral

Workflow n8n voltado para triagem inicial de tickets Jira, com foco em identificar padrões de erro e sugerir a ação mais adequada para o atendimento N1. Nesta versão de portfólio, o fluxo foi convertido para uma execução **100% mockada**, sem credenciais reais e sem dependência de serviços externos.

## O que o fluxo demonstra

- normalização de dados de um ticket
- triagem automatizada com regras determinísticas
- identificação de erro conhecido versus erro não mapeado
- decisão entre resposta automática e escalada
- simulação de comentário e transição de status no Jira

## Como o fluxo funciona

```text
Manual Trigger
  → Mock ticket normalizado
  → Triagem mockada
  → If
  → Registrar comentário mock
  → Registrar transição mock
```

## Ajustes feitos para portfólio

- `Webhook` substituído por `Manual Trigger`
- entrada real de ticket substituída por ticket mockado
- agente com LLM removido da execução
- consulta à base de conhecimento removida da execução
- credenciais de Jira, Google Docs e Mistral removidas
- ações reais no Jira substituídas por saídas simuladas
- `pinData` limpo
- workflow marcado como `active: false`

## Arquivo principal

Importe o arquivo JSON desta pasta no n8n para visualizar o fluxo.

## Observações

- A lógica de triagem foi mantida em formato demonstrativo para evidenciar a tomada de decisão automática.
- O fluxo está pronto para ser adaptado novamente para integrações reais, se necessário.
