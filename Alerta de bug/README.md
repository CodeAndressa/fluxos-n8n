# Alerta de Bug — DX

## Visão Geral

Workflow n8n criado para identificar novos bugs no Jira e gerar uma notificação formatada por componente responsável. Nesta versão de portfólio, o fluxo foi adaptado para funcionar com **dados mockados** e sem qualquer dependência de credenciais reais.

## O que o fluxo demonstra

- leitura de itens com estrutura semelhante à resposta do Jira
- normalização dos campos principais do card
- geração dinâmica de um template HTML de alerta
- roteamento por componente usando `Switch`
- saída simulada por time, preservando a lógica de distribuição

## Como o fluxo funciona

```text
Manual Trigger
  → Mock bugs recentes
  → Normaliza backlog geral
  → Criar template de e-mail
  → Switch por componente
  → Registrar saída mock por time
```

## Componentes simulados

- Implantação AD
- Barramento
- PreOne
- Files
- Portal
- Telecobrança

## Ajustes feitos para portfólio

- credenciais do Jira removidas
- credenciais de envio de e-mail removidas
- `Schedule Trigger` substituído por `Manual Trigger`
- busca real no Jira substituída por um nó com bugs mockados
- destinatários reais substituídos por e-mails fictícios
- URL real do Jira substituída por endereço demonstrativo
- workflow marcado como `active: false`
- metadados sensíveis da instância removidos

## Arquivo principal

Importe o arquivo `Alerta de bug - DX.json` no n8n para visualizar o fluxo.

## Observações

- O HTML gerado no fluxo continua pronto para ser reutilizado em um node real de envio caso você queira adaptar depois.
- Os dados mockados foram mantidos próximos de um cenário real para demonstrar regra de roteamento e composição de alerta.
