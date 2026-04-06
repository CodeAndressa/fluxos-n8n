Status Report:
Workflow n8n que automatiza a geração e envio de Status Reports diários a partir de dados do Jira Software Cloud, segmentados por componente de software.

O que faz
Extrai dados de 3 fontes simultâneas: Sprint atual, Backlog geral e Concluídos da semana via Jira API v3
Calcula aging de tickets por análise do Changelog (tempo em cada status)
Gera relatório HTML responsivo com KPIs, tabelas de entregas por profissional, alertas de SLA e visão de backlog
Distribui por e-mail (Gmail OAuth2) com destinatários dinâmicos por componente
Stack
n8n Engine (Schedule Trigger + 30+ nós)
Jira Software Cloud API v3 (JQL + Changelog)
Gmail API (OAuth2)
Node.js (lógica de enriquecimento e renderização HTML)
Estrutura do pipeline
Schedule Trigger → Busca paralela (Sprint | Backlog | Done) → Enriquecimento via Changelog → Normalização → Merge → Motor de renderização HTML → Switch por componente → Gmail

Observações
Credenciais e dados sensíveis foram removidos/mockados para publicação
URLs, emails e metadados apontam para domínios fictícios
Workflow exportado com active: false (requer configuração de credenciais)
Campos personalizados documentados nos Sticky Notes do fluxo