# 08 — Operação e Suporte

## Rotina de operação

1. **Conferir a saúde do sistema:** aplicação, banco e pagamento respondendo antes de qualquer divulgação ou piloto.
2. **Acompanhar corridas do dia:** pedidos aguardando motorista por muito tempo indicam falta de motoristas online na região.
3. **Conferir pagamentos:** corridas concluídas e ainda não pagas pedem contato com o cliente; pagamento direto aguardando confirmação pede contato com o motorista.
4. **Responder o suporte:** chamados em aberto dentro do aplicativo, com status visível para quem abriu.
5. **Repassar aos motoristas:** enquanto o repasse é organizado manualmente, registrar cada corrida paga e o valor devido a cada motorista.

## Suporte ao usuário

- Canal dentro do aplicativo, nos painéis do cliente e do motorista.
- Chamado com assunto, mensagem, status e histórico da conversa.
- Emergência durante a corrida é tratada pelos números oficiais (190/192/193), com botão direto na tela da corrida.

## Incidentes comuns e conduta

- **Motorista não aparece:** cliente cancela antes do embarque e pede de novo; operador verifica motoristas online na área.
- **Endereço não encontrado no mapa:** cliente ajusta a distância manualmente e o pedido segue; operador registra o endereço para melhoria.
- **Pagamento não confirmado:** conferir a situação no provedor antes de qualquer baixa manual; nunca marcar pago sem prova.
- **Divergência de valor:** o preço fechado é o calculado no servidor a partir da distância registrada na corrida.

## Antes de abrir ao público

- Piloto fechado concluído com motoristas de confiança.
- Verificação de CNH e documentos de cada motorista.
- Seguro da operação contratado e regra de responsabilidade escrita.
- Termos de uso, política de privacidade e regra de cancelamento publicados.
- Repasse aos motoristas com prazo e comprovante definidos.

## Atualização — rotina de conferência

A equipe confere cada motorista (CNH legível e válida, rosto igual ao da
CNH), aprova ou reprova com motivo, e acompanha vencimentos de CNH.

## Operação 0.4.0 — piloto, repasse e fiscalização

- Acompanhar interessados do Piloto Fechado no admin e chamar primeiro a
  lista preferencial, começando por motoristas de confiança verificados.
- Repasse ao motorista: parte integral dele registrada por corrida (ganhos no
  painel); operação/repasse manual até automatizar. Taxas e Seguro ficam
  registrados por corrida para fechamento e fiscalização.
- Antes de operar comercialmente: conferir a alíquota municipal vigente
  da Prefeitura do RJ e autorizações aplicáveis, contratar o seguro da
  operação e completar os dados jurídicos no futuro, como declarado em
  Mapeamento e Fiscalização.

## Operação 0.5.0 — motorista longe (locomoção)

- Repasse ao motorista: parte integral da corrida + locomoção confirmada, integrais
  e separados no painel de ganhos para fechamento.
- Disputa de locomoção: conferir no registro da corrida a distância, o
  valor validado pelo motorista e a confirmação expressa do passageiro;
  sem confirmação, nada foi cobrado.
