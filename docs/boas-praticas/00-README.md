# Boas práticas — DRIVAH - Motorista Particular

> **Vitrine pública de apresentação. O código original é privado e não está neste repositório.**

*“Seu motorista particular sob demanda. Nós dirigimos o seu carro.”*

O DRIVAH conecta quem bebeu e precisa voltar para casa com um motorista independente que vai até a pessoa e dirige o carro dela, com segurança.

## Documentos

| # | Documento | Para quê |
|---|---|---|
| 01 | [Requisitos](01-Requisitos.md) | O que o sistema precisa fazer, para cliente e motorista |
| 02 | [Arquitetura](02-Arquitetura.md) | Como as peças se encaixam |
| 03 | [Instalação e Configuração](03-Instalacao-e-Configuracao.md) | Como o sistema é publicado e configurado, em linhas gerais |
| 04 | [Manual do Usuário](04-Manual-do-Usuario.md) | Como usar, passo a passo simples |
| 05 | [Testes e Qualidade](05-Testes-e-Qualidade.md) | Como cada regra é conferida |
| 06 | [Segurança e Privacidade](06-Seguranca-e-Privacidade.md) | Como contas, corridas e pagamentos são protegidos |
| 07 | [Changelog](07-Changelog.md) | O que mudou em cada versão |
| 08 | [Operação e Suporte](08-Operacao-e-Suporte.md) | Como acompanhar o sistema no dia a dia |

## Estado atual, com honestidade

Sistema real no ar: contas, veículos, corridas entre aparelhos, mapa com rota e distância automáticas, pagamento Pix/cartão com confirmação automática e suporte no banco. Fluxo completo testado em produção.

Próximos passos declarados: piloto fechado com motoristas de confiança, verificação de documentos, seguro da operação, repasse organizado, aplicativo nas lojas e termos completos. Nada disso é apresentado como pronto antes de estar pronto.

## Ferramentas e linguagens

- **🛠️ Ferramentas:** Cloudflare Workers, Cloudflare D1, Leaflet/OpenStreetMap, OSRM, Nominatim, Mercado Pago Checkout Pro, PWA, Capacitor, Git/GitHub, testes automatizados com Node.
- **💻 Linguagens usadas:** JavaScript, HTML, CSS, SQL.

## Atualização — verificação, LGPD e jurídico

- [Verificação do motorista](../VERIFICACAO-MOTORISTA.md)
- [Jurídico e LGPD](../JURIDICO-E-LGPD.md)
