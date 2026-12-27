# 02 — Arquitetura

## Visão geral

Uma única aplicação na nuvem atende cliente e motorista. As telas rodam no celular, as regras rodam no servidor e os dados ficam em banco online — por isso um pedido feito num aparelho aparece, no mesmo instante, no aparelho do motorista.

```text
Cliente (celular) ----\
                       >-- Aplicação DRIVAH --> Banco online
Motorista (celular) --/    (regras e telas)      (contas, corridas,
                                |                 ganhos, suporte)
                                +--> Mapa, rota e distância
                                +--> Pagamento e confirmação
```

## Decisões importantes

- **Preço no servidor:** a tela mostra a estimativa, mas quem fecha o valor é o servidor, a partir da distância. Ninguém altera o preço pelo aparelho.
- **Aceite atômico:** a corrida muda de estado uma única vez; o segundo motorista que tenta aceitar recebe a resposta de que ela já tem dono.
- **Etapas com dono:** só o motorista da corrida avança as etapas; só o cliente dono cancela, e apenas antes de a corrida andar.
- **Mapa com saída honesta:** busca de endereço, rota e distância automáticas; quando um endereço não é encontrado, a distância pode ser ajustada manualmente e o pedido continua.
- **Pagamento conferido:** a confirmação automática consulta o provedor de pagamento e confere valor e situação antes de marcar a corrida como paga.
- **Leve por desenho:** aplicação web rápida, instalável como PWA e preparada para APK, sem depender de loja para o piloto.

## Dados guardados

Contas (cliente/motorista), veículos do cliente, corridas (origem, destino, distância, preço, etapas, código de segurança), pagamentos, avaliações e chamados de suporte com mensagens.

## Ferramentas e linguagens

- **🛠️ Ferramentas:** Cloudflare Workers, Cloudflare D1, Leaflet/OpenStreetMap, OSRM, Nominatim, Mercado Pago Checkout Pro, PWA, Capacitor, Git/GitHub, testes automatizados com Node.
- **💻 Linguagens usadas:** JavaScript, HTML, CSS, SQL.

## Atualização — verificação e jurídico

Status de verificação do motorista, documentos privados com registro de
acesso, aceites versionados e trilha de auditoria; camada de provedor de
identidade preparada para confirmação oficial futura, com conferência
manual declarada enquanto não houver provedor contratado.

## Arquitetura 0.4.0 — composição, piloto e fiscalização

- Schema versão 3: `rides` ganha colunas de composição do preço
  (migração idempotente; corridas antigas ficam como legado) e nova
  tabela `pilot_signups`. `preco_centavos` continua sendo o total cobrado;
  ganhos somam `valor_motorista_centavos`.
- `js/fiscalizacao.js` é a fonte única da tela `#/fiscalizacao` nos modos
  real e demonstração; `docs/MAPEAMENTO-E-FISCALIZACAO.md` é a versão em
  documento. API pública `POST /api/pilot-signups` e lista admin
  `GET /api/admin/pilot-signups`.

## Arquitetura 0.5.0 — motorista longe (locomoção)

- Schema v4: `rides` ganha colunas de locomoção (distância, valor,
  status, validação e confirmação/recusa) e o status
  `aguardando_locomocao`; migração idempotente reconstrói a tabela em
  bancos antigos preservando corridas e valores.
- Servidor calcula distância (haversine da localização do motorista até
  a origem) e valor; aceite atômico preservado. API nova:
  `POST /api/rides/:id/locomotion-response` (passageiro confirma/recusa).
- A locomoção só soma em `preco_centavos`/`total_centavos` após a
  confirmação; ganhos somam a parte integral do motorista na corrida + locomoção confirmada,
  separados na resposta e na tela.
