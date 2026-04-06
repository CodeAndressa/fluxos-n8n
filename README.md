# Fluxos n8n

Coleção de fluxos n8n preparados para portfólio, com versões seguras para publicação no GitHub.

## Visão Geral

Este repositório reúne automações construídas no n8n para cenários reais de operação, atendimento, planejamento e reporte. Os fluxos foram organizados por contexto de uso e ajustados para exposição pública sempre que necessário.

## Estrutura do Projeto

- `Status Report`: consolidação e distribuição automática de relatório operacional
- `Alerta de bug`: identificação e roteamento de bugs por componente responsável
- `Assistente jira n1`: triagem automatizada de tickets com decisão de resposta ou escalada
- `Scrum Master`: planejamento e encerramento automatizado de sprint
- `Matriz de priorização`: priorização objetiva de backlog com base em critérios de negócio

## Preparação para Portfólio

- credenciais removidas
- dados sensíveis anonimizados
- fluxos com dependências externas convertidos para dados mockados quando necessário
- documentação adicionada em cada pasta para facilitar leitura no GitHub

## Organização

Cada pasta contém:

- o arquivo JSON principal do fluxo
- documentação específica em `README.md` ou arquivo equivalente

## Observações

- Os fluxos mantêm a lógica principal das automações originais.
- Alguns projetos foram adaptados para demonstração segura em ambiente público.
