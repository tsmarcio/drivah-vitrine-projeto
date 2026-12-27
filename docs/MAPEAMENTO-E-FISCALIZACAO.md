# DRIVAH — Mapeamento e Fiscalização

> Em evidência: mapa completo do site, infraestrutura, modelo de negócio,
> verificação do motorista, LGPD e pendências declaradas. A mesma
> apresentação está aberta no aplicativo, sem login, em `#/fiscalizacao`,
> com link no menu e no rodapé. A aba **Piloto Fechado (preferencial)**
> fica em `#/piloto`.

## O que é o DRIVAH

Plataforma de motorista particular sob demanda. O cliente, que não pode ou
não quer dirigir (bebeu, está cansado), solicita um motorista verificado,
que vai até ele e **dirige o carro do próprio cliente** até o destino.
Frase oficial: “Seu motorista particular sob demanda. Nós dirigimos o seu
carro.”

## 1. Mapa do site (telas e rotas)

| Rota | O que faz |
|---|---|
| `#/inicio` | Apresentação, Solicitar Motorista, Torne-se um Motorista, Piloto Fechado e links jurídicos/fiscalização |
| `#/piloto` | **Piloto Fechado (preferencial)**: explicação e formulário de interesse de motoristas e clientes, com consentimento LGPD, sem login |
| `#/login` / `#/cadastro` | Conta de cliente ou motorista, aceite registrado de Termos e Privacidade |
| `#/solicitar` | Origem/destino com busca de endereço e mapa, rota/distância, veículo do cliente, agora ou agendado, composição do preço |
| `#/cliente`, `#/cliente/corridas`, `#/cliente/veiculos`, `#/cliente/pagamentos` | Painel, histórico, veículos e pagamentos do cliente |
| `#/motorista` | Painel com online/offline (só após verificação aprovada) |
| `#/motorista/verificacao` | CNH + leitura facial |
| `#/motorista/disponiveis` | Corridas aguardando aceite, com o valor que o motorista recebe |
| `#/motorista/corridas`, `#/motorista/ganhos`, `#/motorista/conta` | Histórico, ganhos (80% da corrida, integral, + locomoção confirmada) e dados da conta |
| `#/corrida` | Acompanhamento com mapa, etapas, código de segurança, ligar/compartilhar/emergência |
| `#/pagamento` | Total e composição, Mercado Pago ou direto confirmado pelo motorista, avaliação |
| `#/suporte` | Chamados de suporte |
| `#/termos`, `#/privacidade`, `#/consentimento-biometrico` | Jurídico/LGPD sem login |
| `#/fiscalizacao` | Esta apresentação em evidência, sem login |
| `#/admin` | Área restrita do dono: aprovação de motoristas e lista de interessados do piloto |

Demonstração local atrás de `?demo=1`, identificada na tela, com a mesma
regra de preço, aba do piloto (salva só no aparelho) e fiscalização.

## 2. Fluxo da corrida, ponta a ponta

Cliente solicita (endereços, distância, veículo) → preço calculado **no
servidor** → motoristas verificados e online veem o pedido → aceite
atômico (só um motorista ganha) → se o motorista estiver longe (mais de
3 km do embarque), ele valida a locomoção e o passageiro confirma
expressamente em botão próprio, ou a corrida reabre sem custo → a caminho
→ chegou → código de
segurança conferido no embarque → dirigindo o carro do cliente → destino
→ pagamento (Mercado Pago confirmado por webhook conferindo aprovação e
valor, ou Pix/dinheiro direto confirmado pelo motorista) → avaliação.
Telefone só aparece entre os participantes após o aceite.

## 3. Preço e modelo de negócio

Valor-base de referência: **R$ 15,00 + R$ 2,50/km, mínimo R$ 35,00**.
Percentuais definidos pelo dono em 27/12/2026, todos sobre a referência:

- **Motorista: 80% do valor da corrida, integral** (Taxas e Seguro por cima do passageiro, sem sair do bolso do motorista).
- **Taxas: 30%**, mostrada ao passageiro somente como “Taxas”.
- **Seguro: 5%**, mostrado separado ao passageiro.
- **Total do passageiro = motorista + Taxas + Seguro** (115% da referência), mais a locomoção quando o motorista está longe e o passageiro confirma.

**Exemplo — 12 km:** referência R$ 45,00 → Corrida (motorista) R$ 36,00 +
Taxas R$ 13,50 + Seguro R$ 2,25 = **Total R$ 51,75**.
**Motorista longe — locomoção:** se o motorista estiver a mais de 3 km do
ponto de embarque, a locomoção é de **R$ 2,50/km até o passageiro, mínimo
de R$ 10,00**, calculada no servidor. O motorista vê a distância e o
valor e **valida ao aceitar**; a corrida só fecha depois que o passageiro
confirma em botão próprio (“🚗 Motorista longe. Deseja ele assim mesmo?”),
vendo Corrida/Taxas/Seguro/Locomoção/Total, sem porcentagens. A locomoção
é **integral para o motorista**, além dos 80% da corrida. Exemplo:
motorista a 6 km → locomoção de R$ 15,00; corrida de 12 km passa de
R$ 51,75 para **R$ 66,75** e o motorista recebe R$ 36,00 + R$ 15,00 =
**R$ 51,00**. Se o passageiro recusar, a corrida reabre para outros
motoristas, esse motorista não recebe a mesma corrida de novo e nada é
cobrado. Distância, valor, validação e confirmação/recusa ficam
registrados para auditoria/fiscalização.


Abertura interna da Taxa, gravada por corrida para administração e
fiscalização: **20% do aplicativo + 10% referentes à Prefeitura do Rio de
Janeiro**, conforme percentual definido pelo dono. **A alíquota municipal
deve ser conferida na norma vigente da Prefeitura do RJ antes da operação
comercial** — este documento não afirma que 10% seja a alíquota oficial
verificada, nem substitui licença/autorização municipal.

**Seguro:** os 5% são componente do preço mostrado ao passageiro. Na data
desta versão, **ainda não há apólice de seguro da operação contratada**; a
contratação é etapa declarada do piloto/operação, como também consta nos
Termos. Nenhuma cobertura é prometida além do que uma apólice futura vier
a estabelecer.

Arredondamento: cada componente é arredondado ao centavo e o total é a
soma exata dos componentes exibidos; dentro da Taxa, Prefeitura =
Taxa − aplicativo, para fechar no centavo. A composição de cada corrida
fica gravada no banco (`valor_base_centavos`, `valor_motorista_centavos`,
`taxa_centavos`, `taxa_aplicativo_centavos`, `taxa_prefeitura_centavos`,
`seguro_centavos`, `total_centavos`, e na locomoção `locomocao_distancia_km`, `locomocao_centavos`, `locomocao_status`, validação e confirmação/recusa). Corridas antigas, sem composição,
são tratadas como legado, sem alterar valores já cobrados. O Mercado Pago
cobra o **total** (com locomoção quando confirmada); os ganhos do motorista somam os **80% da corrida + locomoção integral**, separados no painel.

## 4. Piloto Fechado (preferencial)

Aba em destaque no menu e botão na tela inicial. Sem login, o interessado
informa nome, e-mail, telefone, tipo (motorista/cliente), bairro/cidade e
mensagem opcional, com consentimento LGPD específico para contato sobre o
piloto. Grava em `pilot_signups`, com anti-spam simples (honeypot e limite
por IP/e-mail) e sem duplicar o mesmo e-mail/tipo. A lista é visível só
para o admin logado, no painel `#/admin`.

## 5. Infraestrutura (web, PWA e APK)

- **Web/PWA:** aplicativo web instalável (manifest e service worker),
  visual preto/amarelo, formato de celular e desktop.
- **Servidor:** um único Cloudflare Worker serve o aplicativo e a API
  `/api/*`; banco Cloudflare D1 (binding `DB`) guarda contas, veículos,
  corridas, pagamentos, verificações, consentimentos, suporte, auditoria
  e interessados do piloto. Schema criado/migrado sozinho, de forma
  idempotente (versão 3).
- **Mapa:** Leaflet + OpenStreetMap, busca Nominatim, rota/distância OSRM,
  posição do motorista durante a corrida; alternativa manual sem mapa.
- **Pagamento:** Mercado Pago Checkout Pro (Pix/cartão) com webhook;
  alternativa Pix/dinheiro direto com confirmação do motorista.
- **APK Android/iOS:** estrutura Capacitor preparada (identidade do app,
  ícones, origem de API configurável e CORS para a origem do Capacitor)
  para envolver o mesmo sistema web. **Ainda não há APK publicado nem
  aplicativo nas lojas:** faltam gerar e assinar os pacotes, contas de
  desenvolvedor (Google Play/App Store), revisões das lojas e notificações
  push com o aplicativo fechado.

## 6. Verificação do motorista

Motorista só fica online e aceita corridas com **verificação aprovada**:
número/categoria/validade da CNH, foto da frente da CNH, leitura facial
pela câmera do celular ou webcam (selfie + prova de vida guiada) e
consentimento biométrico específico (LGPD art. 11). Documentos privados,
sem link público, com hash e trilha de auditoria de quem aprovou/reprovou.
CNH vencida bloqueia. Hoje a conferência é **manual e declarada**;
confirmação oficial automática de CNH e comparação facial certificada
dependem de contratar provedor de identidade (camada preparada em
`server/identity-provider.mjs`). Detalhes em
[`VERIFICACAO-MOTORISTA.md`](VERIFICACAO-MOTORISTA.md).

## 7. LGPD e jurídico

Termos de Uso, Política de Privacidade e Consentimento Biométrico no
site, sem login, com aceite registrado (versão e data). A política
descreve dados, finalidades, bases legais (art. 7º e 11), compartilhamento,
retenção, direitos do titular (art. 18) e segurança. O interessado no
piloto consente especificamente o contato sobre o piloto. Por decisão do
dono, os dados jurídicos complementares (identificação completa do
controlador e contato do encarregado) serão completados no futuro;
revisão por advogado é etapa declarada antes da abertura comercial.
Detalhes em [`JURIDICO-E-LGPD.md`](JURIDICO-E-LGPD.md).

## 8. Registros disponíveis para fiscalização

Composição do preço por corrida (incluindo a abertura interna das Taxas e distância/valor/validação/confirmação da locomoção);
histórico e etapas de cada corrida; pagamentos e confirmações;
verificações de motoristas e decisões do admin; consentimentos com
versão/data; trilha de auditoria; chamados de suporte; lista de
interessados do Piloto Fechado. Senhas com hash PBKDF2 e segredos de
integração fora do código.

## 9. Estado atual e pendências declaradas

Sistema web real no ar, com banco, mapa, pagamento, verificação e piloto.
Pendências honestas: piloto fechado com motoristas de confiança e primeira
corrida paga de verdade; seguro da operação a contratar; conferência da
alíquota municipal vigente e das autorizações aplicáveis; dados jurídicos
complementares no futuro; provedor de identidade oficial opcional;
repasse ao motorista hoje operacional/manual a partir dos 80% da corrida e da locomoção confirmada registrados;
recuperação de senha por e-mail; APK/lojas. Nada aqui inventa licença,
autorização, apólice ou confirmação oficial que ainda não exista.
