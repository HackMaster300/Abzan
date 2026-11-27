# Abzan Multiservices (site institucional)

Página única de apresentação da ABZAN Multiservices (Nampula, Moçambique): energia e electricidade, automação e segurança, tecnologia e informática. Feita em HTML, CSS e JavaScript, sem frameworks.

## Funcionalidades

- Secções: Início, Serviços, Sobre, Contacto
- Tema claro/escuro (guardado em `localStorage`)
- Menu para telemóvel e animações ao fazer scroll
- Formulários de contacto e de pedido de serviço: ao enviar, abrem uma conversa de WhatsApp com a mensagem preenchida (não há servidor)
- Código QR do WhatsApp (gerado por `api.qrserver.com`)

## Executar

Abra `index.html` no browser (requer internet para Font Awesome, Google Fonts e o QR code).

## Estrutura

| Ficheiro | Descrição |
|---|---|
| `index.html` | Página completa (CSS e JS inline) |

## Limitações

- Página estática sem backend: os pedidos só ficam no WhatsApp da empresa e no `localStorage` do visitante.
- CSS e JavaScript inline num único ficheiro; sem testes.
- Os contactos da empresa estão no código-fonte, que é público.

## Licença

MIT. Ver `LICENSE`.
