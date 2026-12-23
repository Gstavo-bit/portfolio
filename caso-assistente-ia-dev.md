# Assistente de desenvolvimento com IA

**Problema:** agentes de IA esquecem o contexto e erram de forma repetida.

## Solução

- **Memória persistente** em notas Markdown: o que foi feito, decisões e pendências
- **Hooks** que injetam só o contexto necessário no início da sessão
- **Portão antes do envio:** script que bloqueia o push quando há erro conhecido ou texto baseado em suposição
- **Regras que aprendem:** cada correção de revisão vira uma verificação automática
- Fluxo de pull request automatizado, sem tocar no trabalho não salvo

```mermaid
flowchart LR
  N[Notas] --> S[Início da sessão]
  S --> A[Agente]
  A --> G{Verificações}
  G -->|ok| PR[Pull request]
  PR --> REV[Revisão] --> REG[Nova regra] --> G
```
