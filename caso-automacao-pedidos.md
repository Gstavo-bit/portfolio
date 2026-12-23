# Automação de pedidos (RPA)

**Problema:** montar e enviar as cargas de pedidos era manual, repetitivo e sujeito a erro num ERP de desktop sem API.

## Solução

- **Motor de decisão:** cada pedido sobe, é segurado ou não sobe, considerando crédito e mínimo de entrega
- **Robô de interface:** opera o ERP, confere a tela por OCR e trata janelas de erro
- **Rastreio:** compara o ERP e o sistema de origem com o que a plataforma registrou
- **Travas humanas:** ações de risco exigem aprovação e podem ser desligadas

```mermaid
flowchart LR
  P[Pedidos] --> D{Motor de decisão}
  D -->|sobe| R[Robô no ERP]
  D -->|segura| H[Análise humana]
  R --> C[Conferência e rastreio]
  C -->|divergência| H
```

**Aprendizado:** automatizar tela é frágil; vale conferir cada passo e parar em vez de adivinhar.
