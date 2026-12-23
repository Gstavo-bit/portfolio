# Plataforma de gestão comercial

**Contexto:** plataforma web interna de uma distribuidora, usada por vendas, comercial, crédito e gestão.

## Telas e módulos em que trabalhei

- **Reunião matinal:** indicadores do dia, devoluções, cancelamentos, rankings, campanhas e exportação para apresentação
- **Faturamento ao fabricante (sell-in):** hierarquia, filtros, comparação com ano anterior, detalhe por loja, Excel
- **Acompanhamento diário e calendário:** faturamento, cobertura, dias úteis, feriados e ciclos comerciais
- **Metas:** upload de planilha, desdobramento (linha > equipe > rota), pontuação de programa de incentivo
- **Verba comercial:** solicitação, aprovação por nível, saldo por produto, rastreio do uso
- **Análise de crédito:** ações em lote, histórico, busca por documento
- **Clientes sem compra e estoque do cliente:** cobertura de estoque x compras x visita
- **Administração:** acessos, vínculos de equipe e painel do app de campo

## Problemas interessantes

- **Duas telas, um número:** unifiquei o cálculo num adaptador único para telas diferentes não divergirem
- **Lentidão:** consultas em paralelo, cache com aquecimento em horário de uso e índices
- **Permissões:** nível de consulta separado de nível de gravação, validado também na API

```mermaid
flowchart LR
  ERP[ERP] --> DB[(SQL Server)]
  PL[Planilhas] --> DB
  DB --> API[API Python]
  API --> WEB[Telas web]
  API --> APPS[Apps móveis]
```
