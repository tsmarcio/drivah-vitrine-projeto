# 05 — Testes e Qualidade

## Testes automatizados

**20 testes** rodam a cada alteração, cobrindo:

- **Preço:** cálculo a partir da distância, corrida curta, arredondamento e distância inválida.
- **Contas:** cadastro de cliente e motorista, login, e-mail repetido e senha errada recusados.
- **Veículos:** cadastro e placa validada.
- **Corrida:** preço fechado no servidor mesmo se a tela tentar mandar outro valor.
- **Disponibilidade:** motorista offline não vê pedidos; online vê, ordenados por proximidade.
- **Aceite único:** o segundo motorista que tenta aceitar a mesma corrida é recusado.
- **Privacidade:** um cliente não enxerga a corrida de outro.
- **Etapas:** só o motorista dono avança; cancelamento respeita a etapa.
- **Pagamento:** confirmação automática só marca pago com pagamento aprovado e valor conferido; pagamento direto depende da confirmação do motorista.
- **Ganhos e avaliação:** entram apenas corridas concluídas e pagas.
- **Suporte:** abertura, resposta e status do chamado.
- **Banco vazio:** o sistema cria suas tabelas sozinho na primeira execução.

## Conferência visual

As 9 telas são conferidas em largura de celular e de computador, olhando os prints: sem corte, sem sobreposição e sem rolagem lateral, botões amarelos padronizados e popups que só fecham no botão de fechar.

## Teste em produção

O fluxo completo foi exercitado no sistema no ar: cadastro real, veículo, motorista online, pedido, aceite, etapas, conclusão, geração de pagamento no provedor e ganho no painel do motorista.

## O que ainda será validado no piloto

Primeira corrida paga de verdade confirmando a liberação automática de ponta a ponta, comportamento do mapa em aparelhos variados e a operação com motoristas reais em horários de pico.

## Atualização — testes de verificação e LGPD

A suíte automatizada (30 testes) cobre bloqueio de motorista não
verificado, consentimento obrigatório, CNH vencida, privacidade dos
documentos, aprovação/reprovação e revogação de consentimento.

## Testes 0.4.0 — 36 testes

- Preço: composição Corrida/Taxas/Seguro/Total conferida no servidor, incluindo corrida curta;
  arredondamento com total igual à soma dos componentes e abertura da
  Taxa fechando no centavo.
- API: composição gravada na corrida, Mercado Pago cobrando o total,
  ganhos somando a parte integral do motorista, piloto gravando sem login com consentimento,
  duplicado sem duplicar, admin listando interessados e fiscalização/
  piloto acessíveis nas rotas dos dois aplicativos.

## Testes 0.5.0 — motorista longe (locomoção)

- Regra: motorista perto não gera locomoção; motorista longe gera locomoção calculada pela distância.
- API: perto aceita direto; longe sem validação recebe 409; validando,
  fica aguardando o passageiro com total ainda sem locomoção; recusa
  reabre e exclui o motorista; confirmação soma ao total, o Mercado Pago
  cobra o total com locomoção e os ganhos separam corrida e locomoção.
- Migração v4 testada em banco antigo: corridas preservadas e novo
  status aceito. Total: **41 testes**.
