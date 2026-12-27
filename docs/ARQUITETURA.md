# Arquitetura — DRIVAH (vitrine)

> **Vitrine pública de apresentação. O código original é privado e não está neste repositório.**

## Visão geral

O DRIVAH é um único produto com dois lados: o cliente que precisa de um motorista para dirigir o próprio carro e o motorista independente que aceita a corrida. Aplicação, regras e banco funcionam juntos na nuvem, e os dois celulares conversam com o mesmo sistema em tempo real.

```text
Cliente (celular) ----\
                       >-- Aplicação DRIVAH --> Banco online
Motorista (celular) --/    (contas, veículos,     (corridas, ganhos,
                            corridas, suporte)    suporte, pagamentos)
                                |
                                +--> Mapa, rota e distância
                                |
                                +--> Pagamento Pix/cartão
                                     + confirmação automática
```

## Camadas

- **Interface:** 9 telas em preto e amarelo, pensadas para celular primeiro, sem rolagem horizontal, instalável como aplicativo (PWA) e preparada para APK.
- **Servidor:** concentra as regras — preço calculado no servidor a partir da distância, aceite de corrida único e atômico, etapas só avançam pelo motorista dono da corrida, cancelamento com regra por etapa.
- **Dados:** contas de cliente e motorista, veículos do cliente, corridas com origem/destino/distância/preço/etapas, pagamentos, avaliações e chamados de suporte.
- **Mapa:** mapa real com busca de endereço, rota desenhada, distância e tempo automáticos; se o endereço não for encontrado, o cliente pode ajustar a distância manualmente — o pedido nunca trava.
- **Pagamento:** Pix e cartão por serviço especializado de checkout, com confirmação automática apenas quando o pagamento aprovado é conferido; alternativa de pagamento direto confirmada pelo motorista.
- **Publicação:** repositório privado com histórico completo; cada melhoria publicada é conferida no sistema no ar antes de ser dada como pronta.

## Ferramentas e linguagens

- **🛠️ Ferramentas:** Cloudflare Workers, Cloudflare D1, Leaflet/OpenStreetMap, OSRM, Nominatim, Mercado Pago Checkout Pro, PWA, Capacitor, Git/GitHub, testes automatizados com Node.
- **💻 Linguagens usadas:** JavaScript, HTML, CSS, SQL.

## Princípios

- Preço fechado antes da corrida, calculado no servidor: base R$ 15,00 + R$ 2,50/km, mínimo R$ 35,00.
- Uma corrida, um motorista: o aceite tira o pedido da lista dos outros no mesmo instante.
- Privacidade por desenho: cada usuário vê só as próprias corridas; contato entre cliente e motorista só depois do aceite.
- Segurança visível: código de 4 dígitos ao embarcar, compartilhar corrida e emergência a um toque.
- Honestidade de estado: o que é evolução planejada (documentos, seguro, lojas de aplicativo) é declarado como pendência, não como resultado.

## Atualização 0.4.0 — preço 80/30/5, Piloto Fechado e fiscalização

Preço com composição gravada por corrida (motorista 80% do valor da corrida, integral, Taxas
30% mostradas só como “Taxas” ao passageiro, Seguro 5% separado; total é a
soma dos componentes). Aba **Piloto Fechado (preferencial)** com interesse
sem login e consentimento LGPD. **Mapeamento e Fiscalização** em evidência
no aplicativo e em `MAPEAMENTO-E-FISCALIZACAO.md`, com pendências
declaradas (alíquota municipal a conferir; seguro a contratar). 41 testes.


## Atualização 0.5.0 — motorista longe (locomoção)

Acima de 3 km até o embarque, locomoção de R$ 2,50/km (mínimo R$ 10,00),
integral para o motorista, calculada no servidor. O motorista valida o
valor ao aceitar; a corrida fica aguardando e só fecha com a confirmação
expressa do passageiro em botão próprio. Recusa reabre a corrida sem
custo e exclui esse motorista dela. Exemplo: 6 km = R$ 15,00; total de
12 km = R$ 66,75; motorista recebe R$ 51,00. Ganhos separam corrida e
locomoção. 41 testes.
