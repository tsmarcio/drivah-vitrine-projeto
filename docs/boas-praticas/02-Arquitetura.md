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
