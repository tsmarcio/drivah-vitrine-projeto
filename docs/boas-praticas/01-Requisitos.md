# 01 — Requisitos

## Problema

A pessoa sai de carro, bebe e precisa voltar. Dirigir alcoolizada coloca a vida dela e dos outros em risco, além de multa e perda da CNH. Deixar o carro no local cria outro problema no dia seguinte. O DRIVAH resolve com um motorista sóbrio e habilitado dirigindo o carro do cliente, com o cliente dentro.

## Usuários

- **Cliente:** dono do carro que solicita o motorista.
- **Motorista independente:** profissional habilitado que aceita corridas quando está online.
- **Operador da plataforma:** acompanha corridas, pagamentos e suporte.

## Requisitos do cliente

1. Cadastrar conta e entrar com e-mail e senha.
2. Cadastrar os próprios veículos (modelo, placa, cor) e escolher qual será dirigido.
3. Informar origem e destino com busca de endereço e mapa.
4. Ver rota, distância, tempo e preço antes de confirmar.
5. Pedir para agora ou agendar.
6. Acompanhar as etapas e conferir o código de segurança ao embarcar.
7. Compartilhar a corrida, contatar o motorista e usar emergência.
8. Pagar por Pix/cartão ou direto ao motorista; avaliar e ver histórico.
9. Abrir chamado de suporte dentro do aplicativo.

## Requisitos do motorista

1. Cadastrar conta com dados da CNH.
2. Ficar online/offline e compartilhar a localização apenas enquanto online.
3. Ver corridas disponíveis ordenadas por proximidade, com valor, distância e veículo.
4. Aceitar ou recusar; aceite único, sem disputa pela mesma corrida.
5. Avançar as etapas da própria corrida até a entrega no destino.
6. Confirmar recebimento em pagamento direto.
7. Ver ganhos de hoje, semana e mês e o histórico.
8. Abrir chamado de suporte.

## Regras de negócio

- **Preço:** calculado no servidor a partir da distância, com composição Corrida/Taxas/Seguro/Total.
- **Aceite único:** o primeiro motorista que aceita fica com a corrida.
- **Etapas:** solicitada, aceita, chegou ao local, dirigindo o carro do cliente, concluída, paga; cancelada quando aplicável.
- **Cancelamento:** cliente cancela antes de a corrida andar; desistência do motorista antes do embarque devolve o pedido à lista.
- **Contato:** telefone entre as partes só depois do aceite.
- **Pagamento:** só é dado como pago após confirmação do pagamento aprovado ou confirmação do motorista no pagamento direto.

## Fora do escopo atual (evolução planejada)

Verificação documental completa dos motoristas, seguro da operação, repasse automático, notificações push, recuperação de senha por e-mail, painel administrativo completo, termos jurídicos finais e publicação nas lojas de aplicativo.

## Atualização — verificação do motorista

Só motorista com CNH válida e verificação aprovada (foto da CNH + leitura
facial guiada, com consentimento biométrico específico) fica online e
aceita corridas, com bloqueio no servidor.

## Requisitos 0.4.0 — preço, piloto e fiscalização

- Composição do preço calculada no servidor e gravada por corrida:
  referência, parte integral do motorista, Taxas, Seguro e total
  como soma exata dos componentes em centavos. Passageiro vê Corrida,
  Taxas, Seguro e Total; motorista vê o seu valor integral.
- Piloto Fechado preferencial: interesse sem login (nome, e-mail,
  telefone, tipo motorista/cliente, bairro/cidade, mensagem), consentimento
  LGPD obrigatório, anti-spam e lista restrita ao admin.
- Página pública de Mapeamento e Fiscalização com mapa do site,
  infraestrutura, negócio e pendências honestas.

## Requisitos 0.5.0 — motorista longe (locomoção)

- Distância motorista→embarque calculada no servidor; quando o motorista está longe, locomoção calculada a partir dessa distância, integral ao motorista.
- Aceite longe exige validação expressa do motorista (distância e valor
  exibidos antes) e confirmação expressa do passageiro em botão próprio,
  com Corrida/Taxas/Seguro/Locomoção/Total.
- Sem confirmação, nenhum valor de locomoção entra no total; recusa ou
  desistência reabre a corrida e exclui esse motorista dela.
- Registro auditável: distância, valor, quem validou, quando, e
  confirmação/recusa do passageiro.
