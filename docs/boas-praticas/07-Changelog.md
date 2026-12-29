# 07 — Changelog

## v0.2.0 — Sistema real no ar (27/12/2026)

- Banco online ligado: contas de cliente e motorista, veículos, corridas, ganhos e suporte persistentes.
- Corrida entre aparelhos diferentes, com aceite único e etapas guiadas.
- Mapa real com busca de endereço, rota, distância e preço automáticos.
- Pagamento Pix/cartão pelo Mercado Pago com confirmação automática, mais alternativa de pagamento direto confirmada pelo motorista.
- 20 testes automatizados e fluxo completo conferido em produção.
- Documentação de boas práticas completa (9 documentos).

## v0.1.0 — Primeira versão web (27/12/2026)

- As 9 telas em preto e amarelo a partir do desenho do produto: Inicial, Login, Cadastro, Solicitar Motorista, Painel do Cliente, Painel do Motorista, Corrida em Andamento, Pagamento e Suporte.
- Fluxo completo em demonstração local, claramente identificado na tela.
- Preço calculado no servidor a partir da distância.
- Estrutura instalável (PWA) e preparada para APK.

## Origem do projeto

O conceito nasceu como “motorista particular sob demanda”: em vez de o cliente ir até um carro, o motorista vai até o cliente e dirige o carro dele. O nome oficial é **DRIVAH - Motorista Particular** e a frase do produto é *“Seu motorista particular sob demanda. Nós dirigimos o seu carro.”*

## Próximas versões planejadas

Piloto fechado, verificação de documentos dos motoristas, seguro da operação, repasse organizado, notificações, recuperação de senha, termos completos e aplicativo nas lojas.

## Atualização — verificação, LGPD e jurídico

Verificação do motorista com CNH + leitura facial e bloqueio no
servidor; documentos jurídicos publicados e aceites registrados;
auditoria de decisões; testes ampliados para 30.

## 0.4.0 — 27/12/2026

- **Preço com composição:** motorista com a maior parte, integral; Taxas
  e Seguro por cima do passageiro, com abertura interna restrita à
  administração/fiscalização. Composição gravada por corrida; pagamento
  cobra o total; ganhos somam a parte integral do motorista.
- **Aba Piloto Fechado (preferencial)** com formulário de interesse,
  consentimento LGPD, anti-spam e lista no admin.
- **Mapeamento e Fiscalização** em evidência: tela pública e documento
  com mapa do site, infraestrutura web/PWA/APK, negócio, verificação,
  LGPD e pendências declaradas.
- **Testes:** 36 automatizados verdes; build do Worker gerando.

## 0.5.0 — motorista longe (locomoção)

- Fluxo “motorista longe”: locomoção calculada pela distância até o embarque, integral ao motorista, validada por ele
  no aceite e confirmada expressamente pelo passageiro em botão próprio.
- Recusa/desistência reabre a corrida sem custo e exclui esse motorista
  dela; ganhos e pagamento incluem a locomoção confirmada.
- Schema v4 com migração automática; 41 testes automatizados.


## Motorista preferencial do Piloto Fechado

- Código próprio e fixo por motorista, motoristas salvos pelo cliente e
  chamada direcionada com abertura para todos sem custo extra quando o
  motorista escolhido recusa, está offline ou demora a responder.
- Imagens das telas em nomes versionados e arquivos do aplicativo
  versionados, para o aparelho sempre carregar a versão nova.

- Validação de cadastro por código de e-mail para passageiro e motorista
  e recuperação de senha com o mesmo código, com validade curta e limites.
- Menu lateral compacto em grade, sem rolagem, e imagens das telas em
  maior resolução com nomes versionados.
