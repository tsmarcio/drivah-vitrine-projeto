# Funcionalidades — DRIVAH (vitrine)

> **Vitrine pública de apresentação. O código original é privado e não está neste repositório.**

*“Seu motorista particular sob demanda. Nós dirigimos o seu carro.”*

## As 9 telas

1. **Inicial** — apresentação, Solicitar Motorista, Torne-se um Motorista, Segurança/Confiabilidade/Praticidade.
2. **Login** — e-mail e senha, recuperação e caminho para cadastro.
3. **Cadastro** — nome, e-mail, telefone e senha; motorista informa também os dados da CNH.
4. **Solicitar Motorista** — origem, destino, veículo, distância, estimativa aberta, agora ou agendar, observações.
5. **Painel do Cliente** — solicitar, minhas corridas, meus veículos, pagamentos e suporte.
6. **Painel do Motorista** — online/offline, corridas disponíveis, minhas corridas, minha conta, ganhos e suporte.
7. **Corrida em Andamento** — mapa com rota, motorista, veículo, código de segurança e etapas.
8. **Pagamento** — valor da corrida, cartão, Pix ou dinheiro, recibo e avaliação.
9. **Suporte** — novo chamado, lista com status e conversa do chamado.

## Cliente

- Cadastra os próprios veículos e escolhe qual será dirigido.
- Busca endereços com sugestões, vê a rota no mapa e o preço antes de confirmar.
- Acompanha o motorista por etapas e confere o código de segurança ao embarcar.
- Compartilha a corrida, usa o botão de emergência e fala com o motorista.
- Paga por Pix/cartão com confirmação automática, ou direto ao motorista.
- Avalia a corrida e consulta o histórico quando quiser.

## Motorista independente

- Fica online quando quer trabalhar; a localização aproxima os pedidos certos.
- Vê as corridas disponíveis da mais perto para a mais longe, com valor e carro do cliente.
- Aceita com um toque — a corrida some para os outros motoristas.
- Segue as etapas guiadas até entregar o cliente e o carro no destino.
- Acompanha ganhos de hoje, da semana e do mês, sem planilha.

## Regras que protegem os dois lados

- **Preço no servidor:** calculado a partir da distância, com composição Corrida/Taxas/Seguro/Total; o motorista recebe a maior parte, integral, sem desconto das Taxas e do Seguro.
- **Aceite único:** dois motoristas não conseguem pegar a mesma corrida.
- **Cancelamento por etapa:** o cliente cancela antes de a corrida começar a andar; se o motorista desistir antes, o pedido volta para a lista.
- **Contato protegido:** telefone só é mostrado entre cliente e motorista depois do aceite.
- **Pagamento conferido:** corrida só é marcada como paga após confirmação do pagamento aprovado, ou confirmação do motorista no pagamento direto.

## Estado e evolução

Sistema real no ar, testado em produção. Próximo passo: piloto fechado com motoristas de confiança. Evoluções planejadas: verificação de documentos, seguro da operação, repasse organizado aos motoristas, aplicativo nas lojas e termos completos.

## Atualização 0.4.0 — preço com composição, Piloto Fechado e fiscalização

Preço com composição gravada por corrida (motorista com a maior parte do valor da corrida, integral; Taxas mostradas só como “Taxas” ao passageiro e Seguro separado; total é a
soma dos componentes). Aba **Piloto Fechado (preferencial)** com interesse
sem login e consentimento LGPD. **Mapeamento e Fiscalização** em evidência
no aplicativo e em `MAPEAMENTO-E-FISCALIZACAO.md`, com pendências
declaradas (alíquota municipal a conferir; seguro a contratar). 41 testes.


## Atualização 0.5.0 — motorista longe (locomoção)

Quando o motorista está longe do embarque, a locomoção é calculada no servidor a partir da distância,
integral para o motorista, calculada no servidor. O motorista valida o
valor ao aceitar; a corrida fica aguardando e só fecha com a confirmação
expressa do passageiro em botão próprio. Recusa reabre a corrida sem
custo e exclui esse motorista dela. Ganhos separam corrida e
locomoção. 41 testes.


## Atualização — motorista preferencial do Piloto Fechado

Motorista cadastrado e verificado tem código próprio para passar aos
clientes. O cliente chama pelo código ou por um motorista salvo (salvo pelo
código ou ao fim de uma corrida). A chamada aparece primeiro só para esse
motorista; recusa, offline ou espera longa abrem para todos, sem custo
extra. Contato só depois do aceite.
