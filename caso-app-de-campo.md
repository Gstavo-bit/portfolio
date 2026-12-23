# App de campo para promotores (PWA)

**Problema:** a visita à loja não gerava dado confiável de preço, estoque e exposição.

## O que fiz

- Agenda e rotas de visita, com visão do promotor, do gerente e da gestão
- Funcionamento offline com fila de envio
- Preço lido por **foto** (OCR), sem digitação
- **Participação na gôndola por IA:** produtos da marca sobre o total visto, por categoria
- Câmera guiada para padronizar a foto (protótipo em revisão)
- Painel com mapa, mapa de calor, ocorrências e exportação para Excel
- Termo de privacidade (LGPD) e registro de acesso

## Qualidade e segurança

- Auditoria de servidor, implantação e front, com correções
- Controle de escopo por usuário: sem vínculo, sem acesso
- Testes sem banco e sem rede rodando no CI

**Stack:** JavaScript puro, Service Worker, Python, SQL Server, Tesseract, Ollama.
