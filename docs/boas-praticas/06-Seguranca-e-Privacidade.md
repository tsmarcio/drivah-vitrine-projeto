# 06 — Segurança e Privacidade

## Contas

- Senha guardada de forma protegida e irreversível, com proteção individual por usuário — nunca em texto puro.
- Sessão com validade e revogação no banco; sair da conta encerra o acesso naquele aparelho.
- Tentativas repetidas de login com senha errada são limitadas.
- Validação de entrada no servidor: e-mail, telefone, placa e limites de cada campo.

## Corridas e privacidade

- Cada usuário enxerga apenas as próprias corridas, veículos e chamados.
- Telefone entre cliente e motorista só aparece depois que a corrida é aceita.
- Localização do motorista é usada para ordenar pedidos enquanto ele está online.
- Código de segurança de 4 dígitos confere a identidade ao embarcar.
- Compartilhar corrida e botão de emergência fazem parte do fluxo, não são enfeite.

## Pagamento

- Pix e cartão passam pelo provedor de pagamento; o DRIVAH não guarda dados de cartão.
- Corrida só é marcada como paga após conferência do pagamento aprovado e do valor.
- A chave do provedor fica fora do código, no ambiente de publicação.
- Pagamento direto exige confirmação do motorista no aplicativo — ninguém marca pago sozinho.

## Dados e transparência

- Coleta mínima: o necessário para a corrida acontecer e ser paga.
- Telas de demonstração usam apenas dados fictícios, identificados como exemplo.
- Esta vitrine não contém código, credenciais nem dados de usuários.
- Evolução planejada: termos de uso e política de privacidade completos, verificação documental dos motoristas e seguro da operação antes da abertura ao público.

## Atualização — LGPD e biometria

Foto do rosto é dado sensível: consentimento específico (art. 11 da
LGPD), finalidade única de verificação, fotos privadas sem endereço
público, acesso registrado e revogação com apagamento. Termos,
privacidade e consentimento publicados no sistema, com aceites
registrados por versão.

## Segurança e LGPD 0.4.0 — piloto e transparência

- Dados do Piloto Fechado só com consentimento específico para contato
  sobre o piloto, anti-spam, sem duplicar inscrição e lista visível só
  para o admin autenticado.
- Transparência em evidência (`#/fiscalizacao`): composição do preço,
  abertura interna das Taxas restrita à administração, estado do seguro sem apólice inventada e
  alíquota municipal declarada como a conferir na norma vigente.

## Segurança 0.5.0 — motorista longe (locomoção)

- Distância e valor da locomoção são calculados no servidor; o aparelho
  não manda preço. Telefone dos participantes só aparece depois que o
  passageiro confirma a locomoção.
- Cobrança só com aceite expresso do passageiro, registrado com
  distância, valor, validação do motorista e confirmação/recusa na
  trilha de auditoria — evidência para fiscalização e disputas.
