# Matriz de Priorização Automática — Jira (n8n)

## Visão Geral

Workflow n8n que automatiza a priorização de tarefas no Jira utilizando uma **matriz de scoring multi-critério**. A cada execução, o sistema busca os itens em status de Refinamento, calcula um score objetivo baseado em variáveis de negócio e atualiza automaticamente os campos do Jira — eliminando decisões subjetivas e padronizando o processo independentemente de quem opera.

## Problema Resolvido

Em times de desenvolvimento, a priorização de backlog costuma ser subjetiva: depende de quem está avaliando, do último stakeholder que reclamou ou da urgência percebida. Isso gera retrabalho, desalinhamento e foco em itens de baixo valor.

Este fluxo transforma a priorização em um **processo técnico, rastreável e justo**.

## Como Funciona

### Pipeline

```
Schedule Trigger (a cada 2 min)
  → Busca JQL: itens em REFINAMENTO
  → Loop item a item
    → Normaliza dados (campos Jira → formato limpo)
    → Decisor da Matriz (cálculo de score)
    → Atualiza campo "Matriz de Priorização" no Jira
    → Move item para próximo status
```

### Critérios de Scoring

O score final é composto por 5 dimensões com pesos diferentes:

| Dimensão | O que avalia | Peso |
|----------|-------------|------|
| **Impacto Financeiro** | Peso do cliente por faturamento (tabela de tiers) | Alto |
| **Impacto Operacional** | Criticidade × Impacto técnico | Médio-Alto |
| **Tipo de Atividade** | Implantação vs. Sustentação vs. outros | Médio |
| **Urgência de Prazo** | Proximidade da data limite | Variável |
| **Esforço** | Complexidade estimada (aplicado como penalidade) | Negativo |

### Classificação Final

O score numérico é convertido em categoria:

| Categoria | Significado |
|-----------|------------|
| **Impeditivo** | Ação imediata necessária |
| **Altíssimo** | Próximo da fila, alta prioridade |
| **Alto** | Prioridade relevante |
| **Baixo** | Pode aguardar |
| **Muito baixo** | Menor urgência |

### Tabela de Pesos por Cliente

Os clientes são organizados em tiers baseados em relevância estratégica:

| Tier | Peso | Descrição |
|------|------|-----------|
| Tier 1 | 10 | Clientes estratégicos de maior faturamento |
| Tier 2 | 6-8 | Clientes de médio porte |
| Tier 3 | 5-6 | Clientes regulares |
| Tier 4-5 | 1-4 | Clientes menores ou novos |
| Não listado | 0 | Sem peso adicional de faturamento |

> **Nota:** Os nomes reais de clientes foram substituídos por identificadores genéricos (`cliente_tier1_a`, `cliente_tier2_b`, etc.) para fins de portfólio.

## Stack Tecnológica

- **n8n Engine** — Orquestração e agendamento
- **Jira Software Cloud API v3** — Busca (JQL) e atualização de campos
- **Node.js** — Lógica de scoring e normalização
- **Campos personalizados Jira** — `customfield_10835` (Matriz), `customfield_10868` (Score), entre outros

## Estrutura dos Nós

| Nó | Tipo | Função |
|----|------|--------|
| Schedule Trigger | Trigger | Executa a cada 2 minutos |
| Busca jiras em refinamento | Jira | Query JQL para itens em REFINAMENTO |
| Loop Over Items | Split in Batches | Processa item a item |
| Normaliza dados | Set | Extrai e padroniza campos do Jira |
| Decisor da matriz | Code (JS) | Calcula score e classifica prioridade |
| Atualiza matriz de priorização | Jira | Grava score e categoria no card |
| Atualiza Status | Jira | Move para o próximo status |

## Como Usar

1. Importe o arquivo `matriz-priorizacao-portfolio.json` no n8n
2. Configure as credenciais do Jira Software Cloud
3. Ajuste a tabela de pesos por cliente no nó "Decisor da matriz" com seus clientes reais
4. Verifique se os IDs dos campos personalizados correspondem ao seu projeto Jira
5. Ative o workflow

### Campos Personalizados Necessários

| ID | Campo |
|----|-------|
| `customfield_10835` | Matriz de priorização (dropdown) |
| `customfield_10868` | Score atribuído (numérico) |
| `customfield_10460` | Tipo de atividade |
| `customfield_10015` | Início do atendimento |

## Valor Gerado

- **Objetividade**: Score numérico elimina viés pessoal
- **Rastreabilidade**: Cada prioridade tem justificativa calculada
- **Velocidade**: Priorização automática a cada 2 minutos
- **Padronização**: Mesma regra independente de quem opera
- **Foco no valor**: Clientes estratégicos e itens críticos sobem naturalmente na fila

## Observações de Portfólio

- Credenciais removidas — requer configuração antes do uso
- Nomes de clientes substituídos por tiers genéricos
- Workflow exportado com `active: false`
- Metadados de instância anonimizados
