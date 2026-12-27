# 03 — Instalação e Configuração

> Visão geral do processo. Detalhes internos de conta e credenciais não fazem parte desta vitrine.

## Como o sistema vai ao ar

1. O código vive em repositório privado, com histórico completo de versões.
2. Cada publicação passa por montagem automática e conferência antes de entrar no ar.
3. A aplicação roda na nuvem (Cloudflare Workers) ligada ao banco online (Cloudflare D1).
4. As tabelas do banco são criadas de forma idempotente: publicar de novo não apaga nem duplica dados.
5. A chave do provedor de pagamento fica guardada fora do código, no ambiente de publicação — nunca no repositório.
6. Depois de publicar, uma conferência de saúde confirma aplicação, banco e pagamento respondendo.

## Configurações do produto

- **Preço:** base R$ 15,00 + R$ 2,50/km, mínimo R$ 35,00.
- **Mapa:** busca de endereço e rota com serviços abertos de mapa.
- **Pagamento:** Pix e cartão pelo Mercado Pago Checkout Pro, com confirmação automática; pagamento direto como alternativa.
- **Aplicativo:** instalável como PWA; estrutura pronta para gerar APK com Capacitor apontando para o mesmo sistema online.

## Ambientes

- **Demonstração:** telas com dados fictícios, claramente identificadas, para apresentação sem conta.
- **Produção:** sistema real, com contas e corridas de verdade, usado no piloto fechado antes da abertura ao público.

## Cuidados de configuração

- Nenhuma senha ou chave dentro do código ou da documentação pública.
- Publicação sempre a partir do repositório privado, nunca editando direto no ar.
- Rollback possível voltando a uma versão anterior do histórico.

## Atualização — operação da verificação

A conferência de motoristas é feita pela equipe em área administrativa
protegida; aprovações e reprovações ficam registradas com motivo.

## Instalação 0.4.0 — nada novo para configurar

- Sem variável nova: a migração do banco (schema v3) roda sozinha na
  primeira requisição. `npm test` roda **36 testes**. Conferir no ar:
  `#/piloto`, `#/fiscalizacao` e uma solicitação de 12 km mostrando
  Corrida R$ 36,00 + Taxa R$ 13,50 + Seguro R$ 2,25 = R$ 51,75.

## Instalação 0.5.0 — motorista longe (locomoção)

- Sem variável nova: a migração do banco (schema v4) roda sozinha na
  primeira requisição, preservando corridas antigas. `npm test` roda
  **41 testes**. Conferir no ar: motorista a 6 km do embarque vê
  “Você recebe de locomoção: R$ 15,00”, valida, e o passageiro vê o
  botão “Motorista longe (6,0 km). Deseja ele assim mesmo?” com total
  de R$ 66,75 numa corrida de 12 km.
