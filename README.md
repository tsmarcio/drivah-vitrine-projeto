# DRIVAH — Vitrine do Projeto: Motorista Particular sob Demanda

> **Vitrine pública de apresentação. O código original é privado e não está neste repositório.**

**DRIVAH - Motorista Particular** — *“Seu motorista particular sob demanda. Nós dirigimos o seu carro.”*

Aplicativo no estilo Uber para **motorista independente**: a pessoa que bebeu solicita um motorista, que vai até ela e dirige **o carro dela** até em casa, com segurança. O cliente e o carro chegam juntos — sem dirigir alcoolizado, sem deixar o carro na rua e sem voltar no dia seguinte para buscar.

**Vitrine de apresentação:** o sistema está em fase de testes e o acesso ainda não está aberto ao público — esta página mostra somente o visual e o conceito. · **Portfólio do autor:** https://tsmarcio.github.io/powerbi-portfolio/

## 👋 Seja bem-vindo(a) ao DRIVAH

Se você está conhecendo o DRIVAH agora — seja como **cliente**, como **motorista parceiro** ou como **recrutador/empresa avaliando o trabalho do autor** —, seja muito bem-vindo(a). Esta página é a base de informação do sistema: aqui você entende, com calma e em detalhe, o que ele é, por que ele existe, como funciona para cada lado e como foi construído. Pegue um café e leia sem pressa; no fim, se quiser fazer parte do piloto ou conversar sobre o projeto, os canais estão no rodapé desta página.

### O problema: bebeu, não dirija — e o carro?

Quem sai de carro e bebe (ou fica exausto, passa mal, toma um remédio que dá sono) enfrenta um dilema conhecido. Dirigir assim é risco de acidente, multa e perda da carteira. Pedir um carro de aplicativo resolve a volta da pessoa, mas cria outro problema: **o carro fica na rua**, exposto, e no dia seguinte é preciso voltar para buscar — muitas vezes pagando outra corrida e perdendo tempo. Deixar o carro com um conhecido nem sempre é opção.

Faltava a opção simples e segura: **um motorista sóbrio, habilitado e verificado vai até você e dirige o seu carro, com você dentro, até a sua casa.** Você acorda no dia seguinte em segurança — e o carro já está na garagem. Esse é o DRIVAH: o motorista amigo que salva das enrascadas.

### Como funciona para o passageiro, passo a passo

1. **Cadastro validado:** você cria a conta e confirma o e-mail com um código enviado pelo sistema (o mesmo código serve para recuperar a senha, se esquecer).
2. **Seu carro cadastrado:** modelo, placa e cor ficam salvos, para o motorista saber qual carro vai dirigir.
3. **Pedido com mapa:** na tela de solicitar, você informa onde está e para onde vai, com busca de endereço; o mapa desenha a rota e calcula a distância antes de confirmar. Dá para pedir para agora ou agendar.
4. **Motorista de confiança ou o mais próximo:** você pode chamar qualquer motorista verificado disponível — ou chamar direto o **seu motorista preferencial**, pelo código dele ou da sua lista de motoristas salvos (veja abaixo).
5. **Encontro seguro:** o motorista chega, vocês conferem o **código de segurança** da corrida, e o telefone só aparece um para o outro depois do aceite.
6. **Volta para casa:** ele dirige o seu carro, você acompanha as etapas no aplicativo e pode compartilhar a corrida.
7. **Pagamento pelo aplicativo:** Pix ou cartão pelo Mercado Pago, ou acerto direto confirmado pelo motorista. Tudo fica registrado no histórico, com avaliação no fim.

### Como funciona para o motorista parceiro, passo a passo

1. **Cadastro e verificação:** além da conta, o motorista envia os dados e a foto da **CNH** e faz a **leitura facial pela câmera** (celular ou webcam), com consentimento registrado nos termos da LGPD.
2. **Aprovação:** a conferência é feita pela administração; só motorista **aprovado e com CNH válida** fica disponível e aceita corridas — o bloqueio é no servidor, não só na tela.
3. **Disponível quando quiser:** pelo painel, ele liga o interruptor de disponibilidade e passa a ver as corridas oferecidas, com distância e destino antes de aceitar. O aceite é único: quem aceita primeiro fica com a corrida.
4. **Corrida guiada:** etapas claras — a caminho, chegou, dirigindo o carro do cliente, chegou ao destino.
5. **Ganhos registrados:** cada corrida concluída entra no painel de ganhos e no histórico, sem depender de anotação solta.
6. **Clientes próprios:** cada motorista tem um **código pessoal** para divulgar aos seus clientes e ser chamado direto, construindo a própria carteira dentro do sistema.

### As 9 telas do sistema

O visual, em preto e amarelo, segue a imagem-modelo do projeto e foi pensado primeiro para o celular, com menu compacto sem rolagem e nomes inteiros nos botões: **1. Inicial** (o conceito e as entradas), **2. Login**, **3. Cadastro**, **4. Solicitar Motorista** (mapa, rota e confirmação), **5. Painel do Cliente**, **6. Painel do Motorista**, **7. Corrida em Andamento**, **8. Pagamento** e **9. Suporte**. Além delas, existem as telas de verificação do motorista, Termos de Uso, Privacidade e consentimento biométrico. Todas estão exibidas logo abaixo, na seção de telas.

### Segurança: quem dirige o seu carro é quem diz ser

Entregar a chave do próprio carro exige confiança comprovável, por isso a segurança é parte central do produto: **CNH conferida** (número, categoria e validade, com foto do documento), **leitura facial com prova de vida** para confirmar que é a própria pessoa ao vivo, **consentimento biométrico expresso** registrado conforme a LGPD para dado sensível, documentos guardados de forma privada com trilha de auditoria das aprovações e **bloqueio automático** de quem não está aprovado ou está com a CNH vencida. Com honestidade: hoje a conferência é manual e declarada, feita pela administração; a camada do sistema já está preparada para um provedor oficial de identidade quando a operação abrir ao público.

### Motorista preferencial e piloto fechado

O DRIVAH nasce em **piloto fechado**: uma operação inicial controlada, com poucos motoristas de confiança, para validar tudo com calma antes de abrir ao público. Dentro dele, o **motorista preferencial** é o coração da confiança: o passageiro informa o **código do motorista** que já conhece, ou salva o motorista depois de uma corrida boa e chama direto na próxima vez. O chamado vai primeiro só para ele; se ele recusar, estiver indisponível ou não responder, o pedido abre para os demais motoristas verificados, sem custo extra. Se o motorista estiver longe, o sistema avisa e o passageiro confirma se quer aquele motorista assim mesmo — ninguém é surpreendido.

### Para recrutadores e empresas: como foi construído

O DRIVAH é um sistema real, construído de ponta a ponta pelo autor: aplicação web responsiva (PWA, com caminho preparado para APK Android), servidor e banco online na Cloudflare (Workers + D1), mapa real com OpenStreetMap/OSRM e busca de endereço, pagamento Mercado Pago Checkout Pro com segredo guardado só no servidor, código de validação por e-mail (Resend), contas com senha protegida, corridas entre aparelhos com aceite único, verificação de motorista com LGPD e área administrativa de aprovação. O código-fonte é privado; esta vitrine mostra conceito, telas, arquitetura em nível alto e a documentação de boas práticas numerada de 00 a 08. Valores e regras comerciais internas não são publicados — aqui você avalia o produto e a engenharia, sem exposição do negócio.

### Estado atual

O sistema está **em fase de testes/piloto fechado**: funciona de ponta a ponta em ambiente controlado, mas o acesso ainda não está aberto ao público — por isso esta vitrine mostra o visual e o conceito, sem abrir o sistema em produção de cara. Pendências declaradas para a abertura ampla (seguro da operação, provedor oficial de identidade, fechamento jurídico) estão registradas na documentação, sem maquiagem.

### Quer fazer parte ou conversar?

- **Passageiro ou motorista interessado no piloto:** deixe seu interesse pelos canais do autor no portfólio — https://tsmarcio.github.io/powerbi-portfolio/
- **Recrutador ou empresa:** o portfólio reúne este e outros sistemas do autor, com documentação completa de cada um.

Obrigado pela visita — e lembre: bebeu, não dirija. Chame quem dirige o seu carro por você. 🚗💛

## 🛠️ Ferramentas

Cloudflare Workers · Cloudflare D1 · Leaflet/OpenStreetMap · OSRM (rotas) · Nominatim (busca de endereço) · Mercado Pago Checkout Pro · PWA · Capacitor (caminho para APK) · Git/GitHub · testes automatizados com Node

## 💻 Linguagens usadas

JavaScript · HTML · CSS · SQL

## Telas principais

Visual preto e amarelo fiel à imagem-modelo do projeto: arte do carro
amarelo e do motorista na tela inicial, painéis com avatar e itens grandes,
mapa claro na corrida e Pagamento/Suporte em fundo claro.

<img src="imagens/00-montagem-9-telas.svg" width="720" alt="Montagem com as 9 telas do DRIVAH">

| Tela inicial | Tela de login | Tela de cadastro |
|---|---|---|
| <img src="imagens/01-tela-inicial.svg" width="260" alt="Tela inicial do DRIVAH"> | <img src="imagens/02-tela-de-login.svg" width="260" alt="Tela de login do DRIVAH"> | <img src="imagens/03-tela-de-cadastro.svg" width="260" alt="Tela de cadastro do DRIVAH"> |

| Solicitar motorista | Painel do cliente | Painel do motorista |
|---|---|---|
| <img src="imagens/04-solicitar-motorista.svg" width="260" alt="Solicitar motorista no DRIVAH"> | <img src="imagens/05-painel-do-cliente.svg" width="260" alt="Painel do cliente do DRIVAH"> | <img src="imagens/06-painel-do-motorista.svg" width="260" alt="Painel do motorista do DRIVAH"> |

| Corrida em andamento | Pagamento | Suporte |
|---|---|---|
| <img src="imagens/07-corrida-em-andamento.svg" width="260" alt="Corrida em andamento no DRIVAH"> | <img src="imagens/08-pagamento.svg" width="260" alt="Tela de pagamento do DRIVAH"> | <img src="imagens/09-suporte.svg" width="260" alt="Tela de suporte do DRIVAH"> |

*Telas de demonstração, com dados fictícios de exemplo.*

## O problema

Quem sai de carro, bebe e precisa voltar para casa tem três saídas ruins: dirigir alcoolizado (risco de acidente, multa e perda da CNH), deixar o carro no local e voltar depois para buscar, ou pagar um carro de aplicativo e ainda resolver o próprio carro no dia seguinte. Falta a opção simples: **alguém sóbrio e habilitado dirige o meu carro, comigo dentro, até a minha casa.**

Do outro lado, motoristas independentes têm habilidade e tempo, mas não têm uma vitrine nem um fluxo organizado para receber esse tipo de corrida com preço claro e pagamento garantido.

## A solução

Uma plataforma que conecta os dois lados em tempo real:

1. **O cliente pede:** informa onde está, para onde vai e qual é o carro. O mapa calcula a rota, a distância e o preço antes de confirmar.
2. **O motorista aceita:** motoristas online perto do cliente veem o pedido; o primeiro que aceita fica com a corrida — dois motoristas nunca pegam a mesma.
3. **A corrida acontece:** o motorista vai até o cliente, confere o código de segurança, dirige o carro do cliente e acompanha as etapas no aplicativo.
4. **O pagamento fecha:** Pix ou cartão pelo Mercado Pago, com confirmação automática — ou Pix/dinheiro direto, confirmado pelo motorista. O ganho entra no painel dele.

## Funcionalidades

### Para o cliente

- Cadastro e login, com os **veículos próprios** cadastrados (modelo, placa e cor).
- Solicitação com **busca de endereço, mapa real, rota, distância e preço automáticos** — preço calculado no servidor a partir da distância, com total composto por Corrida, Taxas e Seguro; motorista longe tem locomoção validada por ele e confirmada pelo passageiro. Corrida para agora ou agendada.
- **Código de segurança** de 4 dígitos para conferir o motorista ao embarcar.
- Acompanhamento da corrida por etapas, **compartilhar corrida**, botão de emergência e contato com o motorista.
- Histórico de corridas, avaliação do motorista e suporte dentro do aplicativo.

### Para o motorista independente

- Cadastro com dados da **CNH** e **verificação obrigatória**: foto da CNH +
  **leitura facial pela câmera** (celular ou webcam), com aprovação da equipe.
  Só motorista verificado e com CNH válida fica online e aceita corridas.
- Interruptor **online/offline** com localização.
- **Corridas disponíveis** ordenadas da mais perto para a mais longe, com valor, distância e carro do cliente antes de aceitar.
- **Aceite único:** a corrida sai da lista dos outros no instante em que é aceita.
- Etapas guiadas: a caminho, chegou ao local, dirigindo o carro do cliente, chegou ao destino.
- **Ganhos** de hoje, da semana e do mês, histórico e suporte — **a maior parte do valor da corrida, integral** — Taxas e Seguro são pagos pelo passageiro por cima e não saem do bolso do motorista; locomoção confirmada também é integral, separada nos ganhos.

### Pagamento

- **Pix e cartão** pelo Mercado Pago Checkout Pro, com confirmação automática do pagamento aprovado.
- Alternativa **Pix/dinheiro direto** com o motorista, que confirma o recebimento no aplicativo.

São **9 telas** em preto e amarelo, pensadas para celular: Inicial, Login, Cadastro, Solicitar Motorista, Painel do Cliente, Painel do Motorista, Corrida em Andamento, Pagamento e Suporte — mais as telas de **verificação do motorista**, **Termos de Uso**, **Privacidade (LGPD)** e **consentimento biométrico**.

## Segurança, LGPD e verificação do motorista

Quem entra no carro do cliente precisa ser quem diz ser. Por isso o DRIVAH amarra a operação na segurança e na lei:

- **CNH confirmada:** número, categoria e validade conferidos, com foto da CNH. CNH vencida bloqueia ficar online e aceitar corridas; vencimento próximo gera alerta.
- **Leitura facial:** selfie guiada pela câmera do celular ou **webcam do notebook**, com enquadramento do rosto e prova de vida (olhar para a câmera e virar levemente o rosto), comparada com a foto da CNH na conferência.
- **Bloqueio no servidor:** motorista pendente, em análise ou reprovado não fica online, não vê e não aceita corridas. A conferência é feita em área administrativa restrita à conta do dono (com chave alternativa), e aprovação/reprovação (com motivo) ficam registradas em auditoria.
- **E-mail validado:** cadastro de passageiro e motorista só libera com código enviado ao e-mail, e a recuperação de senha usa o mesmo código, com validade curta e limites de tentativa.
- **LGPD de verdade:** Termos de Uso, Política de Privacidade e Termo de Consentimento Biométrico publicados no sistema, sem login; aceite obrigatório no cadastro e registrado com versão e data; consentimento específico para a foto do rosto (dado sensível, art. 11 da LGPD), revogável com apagamento das fotos.
- **Fotos privadas:** CNH e rosto sem endereço público, acesso só do motorista e da equipe autorizada, com registro de acesso. Telefone e localização entre cliente e motorista só depois do aceite da corrida.
- **Honestidade:** hoje a conferência é manual pela equipe; consulta oficial automática da CNH e match facial certificado dependem de provedor especializado contratado — a estrutura já está preparada para ligar. Seguro da operação é tratado nos Termos sem inventar cobertura.

Detalhes: [Verificação do motorista](docs/VERIFICACAO-MOTORISTA.md) · [Jurídico e LGPD](docs/JURIDICO-E-LGPD.md)

## ⭐ Piloto Fechado (preferencial) e 🔎 Fiscalização em evidência

- **Piloto Fechado / motorista preferencial:** combinação do motorista cadastrado e verificado com o cliente que chama pelo **código do motorista** ou pelos **motoristas salvos**. Cada motorista tem um código próprio, curto e fixo, para passar aos clientes; o cliente salva pelo código ou ao fim de uma corrida e chama de novo em “Meus Motoristas”. A chamada aparece primeiro só para esse motorista; se ele recusar, estiver offline ou não responder em 5 minutos, abre para todos, sem custo extra. Telefone só depois do aceite. A aba `#/piloto` explica os dois lados e recebe interesse com consentimento LGPD.
- **Mapeamento e Fiscalização:** página pública em evidência (`#/fiscalizacao`) e documento completo com mapa do site, infraestrutura web/PWA/APK, modelo de negócio, verificação, LGPD e pendências declaradas — sem inventar licença, apólice ou confirmação oficial. Detalhes em [Mapeamento e Fiscalização](docs/MAPEAMENTO-E-FISCALIZACAO.md).

## Modelo de negócio

- **Preço por corrida** calculado no servidor a partir da distância: o **motorista recebe a maior parte do valor da corrida, integral** (Taxas e Seguro são pagos pelo passageiro por cima, sem sair do bolso do motorista), mostrados ao passageiro como Corrida + Taxas + Seguro = Total. Os valores internos ficam restritos à administração.
- A abertura interna das Taxas fica registrada somente para administração e fiscalização; as regras aplicáveis devem ser conferidas nas normas vigentes antes da operação comercial, e o seguro da operação ainda será contratado — tudo declarado de forma conceitual na página de fiscalização, sem exposição de valores nesta vitrine.
- A plataforma **conecta motorista independente e cliente** e é remunerada por corrida realizada.
- O motorista não precisa de carro próprio para trabalhar: ele dirige o carro do cliente.
- Público natural: bares, restaurantes, festas, formaturas, shows, eventos e empresas que querem que clientes e funcionários voltem para casa em segurança com o próprio carro.

## Tecnologias

Aplicação web leve e rápida (HTML, CSS e JavaScript), servida por **Cloudflare Workers** com banco **Cloudflare D1** (SQLite). Mapa real com **Leaflet/OpenStreetMap**, rota e distância com **OSRM**, busca de endereço com **Nominatim**. Pagamento com **Mercado Pago Checkout Pro**. Instalável como **PWA** e preparada para virar **APK com Capacitor**. **Testes automatizados** cobrindo preço com composição, locomoção do motorista longe, motorista preferencial por código/salvos, contas, corridas, aceite único, pagamento, suporte, verificação, LGPD, Piloto Fechado e fiscalização.

## Arquitetura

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

O preço é calculado no servidor, nunca na tela. Cada usuário enxerga apenas as próprias corridas, e o telefone de um lado só aparece para o outro depois que a corrida é aceita.

## Estado atual

- **Sistema real no ar**, com banco online, mapa real e pagamento ativado — fluxo completo testado em produção em 27/12/2026: cliente pede, motorista aceita, corrida conclui, pagamento é gerado e o ganho entra no painel.
- **Piloto Fechado com motorista preferencial** (código do motorista e motoristas salvos), para formar o primeiro grupo com motoristas de confiança e clientes conhecidos.
- **Verificação do motorista e amarração LGPD/jurídica implementadas:** CNH + leitura facial com aprovação e bloqueio no servidor, termos/privacidade/consentimento publicados e aceites registrados.
- Evoluções planejadas, declaradas com honestidade: provedor oficial de identidade (confirmação automática), seguro da operação, repasse organizado e aplicativo nas lojas (APK).

## O que eu fiz

**Márcio Teles** — Analista de Sistemas Sênior, 17+ anos de TI. Criei o conceito, defini as regras de preço e do fluxo, construí o sistema completo (telas, banco, mapa, pagamento e suporte), testei em produção e preparei a documentação. Esta vitrine apresenta a ideia e o produto; o código e a operação seguem privados.

## Documentação

- [Arquitetura](docs/ARQUITETURA.md)
- [Funcionalidades](docs/FUNCIONALIDADES.md)
- [Verificação do motorista](docs/VERIFICACAO-MOTORISTA.md)
- [Jurídico e LGPD](docs/JURIDICO-E-LGPD.md)
- [Mapeamento e Fiscalização](docs/MAPEAMENTO-E-FISCALIZACAO.md)
- [Boas práticas — 9 documentos](docs/boas-praticas/00-README.md)

## Autor

**Márcio Teles** · [Portfólio](https://tsmarcio.github.io/powerbi-portfolio/)


## 🚗 Motorista longe (locomoção)

Se o motorista estiver longe do embarque, a locomoção é calculada
no servidor a partir da distância, integral para o
motorista. Ele valida o valor ao aceitar e o passageiro confirma em botão
próprio (“Motorista longe. Deseja ele assim mesmo?”), vendo
Corrida/Taxas/Seguro/Locomoção/Total. Recusou, a corrida
reabre sem custo e esse motorista não recebe a mesma corrida de novo.
A locomoção confirmada soma ao total do passageiro e aos ganhos do motorista, separada da corrida.
