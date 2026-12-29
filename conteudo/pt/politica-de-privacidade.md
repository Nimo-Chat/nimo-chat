# Política de Privacidade — Nimo Chat

**Última atualização:** 29 de dezembro de 2026

O Nimo Chat é operado por **Leonardo Mondaine**, pessoa física, estabelecido
na R. Presidente João Goulart, 675, Cascavel, Paraná, Brasil ("nós").

Esta política explica, sem enrolação, o que o aplicativo coleta, por quê, com
quem compartilha e o que você pode exigir de nós.

Seguimos a **Lei Geral de Proteção de Dados** (Lei 13.709/2018 — LGPD). Para
quem usa o app na Europa e no Reino Unido, seguimos também o **GDPR**; para
residentes da Califórnia, a **CCPA/CPRA**.

Ao usar o Nimo Chat você concorda com esta política e com os
[Termos de Uso](termos.html). Se não concordar, não use o aplicativo.

> **Idioma.** Esta política é publicada em onze idiomas. A versão em inglês é
> a de referência para usuários fora do Brasil. **Se você está no Brasil, vale
> este texto em português** — é o seu direito pelo Código de Defesa do
> Consumidor, e não abrimos mão dele.

---

## 1. O que o Nimo Chat **não** coleta

Começamos por aqui porque é o que mais distingue este app:

- **Não pedimos e-mail nem telefone.** Não existe cadastro com e-mail.
- **Não pedimos senha.** Não há senha para vazar.
- **Não pedimos sua idade nem data de nascimento.** Você declara ter 18 anos
  ou mais ao aceitar os termos, e paramos por aí.
- **Não pedimos seu nome real.**
- **Não coletamos sua localização.** Mais que isso: **removemos os metadados
  EXIF de toda foto antes de enviá-la**, o que apaga a coordenada de onde ela
  foi tirada. É um dado que quase todo aplicativo esquece de limpar.
- **Não acessamos sua agenda de contatos.**
- **Nunca vendemos seus dados a anunciantes.** Usamos o Google AdMob para
  mostrar anúncio a quem não é premium — o que isso envolve está
  detalhado na seção 12.

---

## 2. O que coletamos

### 2.1 Identificação da conta
Ao abrir o app pela primeira vez, criamos uma **conta anônima** com um
identificador aleatório gerado pelo Firebase Authentication. Esse
identificador não está ligado a você nem a qualquer serviço externo.

### 2.1.1 Identificador do aparelho (prevenção de abuso)
Para que quem foi banido por abuso grave — principalmente qualquer coisa
envolvendo menores de idade — não volte simplesmente reinstalando o app, o
aplicativo nos envia, a cada abertura, um **identificador do aparelho**: no
Android, o identificador próprio do app fornecido pelo sistema (ANDROID_ID); no
iPhone, um código aleatório que o app guarda no chaveiro (Keychain) do
aparelho. **Nunca guardamos esse valor**: o servidor guarda só um resumo
criptográfico (hash) irreversível dele, ligado às contas usadas naquele
aparelho. Ele é usado **somente** para segurança e prevenção de fraude e abuso
— nunca para publicidade, rastreamento ou criação de perfil — e não é
compartilhado com ninguém. Se uma conta for banida por abuso grave, contas
novas criadas no mesmo aparelho são bloqueadas; as outras contas que já
existiam no aparelho passam por revisão de uma pessoa, sem banimento
automático. Base legal: legítimo interesse e proteção de crianças e
adolescentes (LGPD art. 7º, IX, e art. 14). O hash é apagado junto com a sua
conta, exceto quando a lei nos obriga a guardar o registro de um banimento para
a proteção de menores.

### 2.1.2 Registros de acesso (endereço IP)
O Marco Civil da Internet (Lei 12.965/2014, art. 15) obriga aplicativos como o
Nimo a guardar os **registros de acesso à aplicação**: o endereço IP, a data e
a hora de uso. A cada abertura do app registramos o **endereço IP**, a data, a
hora, o identificador da sua conta, o sistema (Android ou iPhone) e a versão do
app.

Esses registros ficam **em sigilo por 6 meses** e depois são apagados
automaticamente. Não usamos o IP para descobrir sua localização, para
publicidade ou para criar perfil, e ele não aparece para ninguém no app. Só
entregamos esses registros a uma autoridade mediante **ordem judicial** (Marco
Civil, arts. 10 e 22), ou quando forem necessários para nos defender em
processo judicial ou administrativo.

**Preservação a pedido de autoridade.** A polícia, uma autoridade
administrativa ou o Ministério Público podem pedir que registros de acesso
específicos sejam guardados por mais tempo (Marco Civil, art. 15, §2º). Nesse
caso, preservamos apenas os registros indicados no pedido, pelo prazo nele
previsto, **sem entregá-los** — a entrega continua dependendo de ordem
judicial. Cada preservação fica registrada: quem pediu, quando, o quê e por
quanto tempo.

### 2.2 Dados de perfil, informados por você
| Dado | Obrigatório | Quem vê |
|---|---|---|
| Apelido | sim | qualquer pessoa com quem você conversar |
| Gênero (masculino/feminino) | sim | usado no pareamento; visível na conversa |
| Interesses | não | quem conversa com você e quem vê "Pessoas para conhecer" (no iPhone) |
| Frase de apresentação (bio) | não | quem conversa com você e quem vê "Pessoas para conhecer" (no iPhone) |
| Foto de perfil | não | **somente pessoas que aceitaram sua amizade** |

A foto de perfil merece destaque: o servidor **não entrega** sua foto para
estranhos. Ela só passa a ser visível depois que as duas pessoas aceitam a
amizade. Antes disso, todos veem um avatar desenhado pelo aplicativo.

### 2.3 Conteúdo que você cria
Mensagens de texto, fotos, vídeos, áudios, figurinhas, publicações no feed,
Status de 24 horas e recados no mural. Guardamos esse conteúdo para entregá-lo
à outra pessoa e para você reencontrá-lo depois.

**Fotos e vídeos de visualização única** são tratados de forma diferente: o
arquivo é **apagado do nosso servidor assim que é aberto**, e apagado
automaticamente em 24 horas se nunca for aberto.

**Transcrição de áudio.** Se você tocar em "Transcrever" numa mensagem de voz,
aquele áudio é enviado ao Google Cloud (Vertex AI, modelo Gemini) só para
gerar o texto. O texto fica salvo junto da mensagem e some quando ela é
apagada. Pelos termos do Google Cloud, esse conteúdo não é usado para treinar
os modelos do Google. Áudios de visualização única nunca são transcritos.

**Tradução de mensagens.** Se você tocar em "Traduzir" embaixo de uma mensagem
no chat ou numa discussão em grupo, o texto dessa mensagem é enviado ao Google Cloud
(Vertex AI, modelo Gemini) só para gerar a tradução. A tradução fica salva junto da
mensagem, para que outros participantes que usam o mesmo idioma também a vejam, e
some quando a mensagem é apagada. Pelos termos do Google Cloud, esse conteúdo não é
usado para treinar os modelos do Google. Frases curtas e comuns (até 40
caracteres, sem números, links, @ ou #, como "oi, tudo bem?") também ficam num
cache de traduções por até 30 dias, **sem ligação com você nem com a conversa**,
para que a mesma frase não precise ser traduzida de novo.

**Sua permissão vem primeiro.** A transcrição e a tradução usam a IA do Google
(Gemini), um serviço de IA de terceiros. Antes da primeira vez que você usa uma
delas, o app mostra um aviso explicando que o áudio ou o texto da mensagem será
enviado ao Google e pede a sua permissão explícita. Nada é enviado sem você
permitir, e você pode simplesmente não usar esses recursos — o resto do app
funciona normalmente.

### 2.4 Dados de funcionamento
- **Presença:** o horário do seu último acesso, para mostrarmos quantas
  pessoas estão online. Essa informação é agregada — ninguém consegue
  consultar quem especificamente está online.
- **Fila de pareamento:** enquanto você procura alguém, seu identificador,
  gênero e interesses ficam numa fila temporária, apagada assim que o
  pareamento acontece ou você desiste.
- **Curtidas:** quem usa o Nimo no iPhone pode ver seu apelido, avatar, bio
  e interesses em "Pessoas para conhecer" e curtir seu perfil. A curtida chega
  para você como um convite de conversa; ela só começa se você responder.
- **Convites:** seu código de convite, quem convidou você e quantos amigos
  entraram com o seu código. No Android, quando alguém instala o Nimo pelo
  link de convite, o app lê o código pela API Install Referrer do Google Play
  (só o código; nenhum outro dado do link). Serve para dar o bônus de 3 dias
  a quem convidou e a quem chegou.
- **Caixinha do Nimo:** a frase e a cor que você escolheu e as mensagens que
  chegam pelo seu link. Quem responde usa o navegador e não precisa de conta: a
  página pede só a mensagem. Dela guardamos o texto, um código irreversível do
  navegador e da conexão (para limitar envios e permitir o bloqueio) e o registro
  de acesso da seção 2.1.2. O dono da caixinha não vê quem mandou, e a página não
  mostra o seu apelido nem a sua foto. Antes da entrega, o texto passa por um
  filtro automático, com o Google Gemini, contra ameaças, ofensas e conteúdo
  ilegal.
- **Token de notificação:** um código do Firebase Cloud Messaging para
  conseguirmos avisar você de mensagens novas. Você pode desligar as
  notificações a qualquer momento nas configurações.
- **Amizades, bloqueios e denúncias.**
- **Hash do código de recuperação:** quando você gera um código de
  recuperação, guardamos apenas uma impressão digital dele — nunca o código
  em si. Nem nós conseguimos descobrir qual é o seu código.

### 2.5 Chamadas de voz
Este ponto é importante: **o áudio das chamadas não passa pelos nossos
servidores e não é gravado.** A conversa vai diretamente de um aparelho para
o outro (tecnologia WebRTC).

Guardamos apenas os dados necessários para a ligação acontecer e para você
ver o histórico: quem ligou para quem, quando, se foi atendida e quanto
durou. Os dados técnicos de conexão são apagados assim que a chamada termina.

Em algumas redes a conexão direta não é possível, e o áudio precisa passar
por um servidor intermediário (TURN). Esse servidor **apenas repassa** os
pacotes: não grava, não armazena e não consegue ler o conteúdo. Usamos o
servidor TURN da **Cloudflare** (e, em versões antigas do app ou se ele falhar,
o da **Metered**). Para entregar os pacotes, ele recebe o endereço IP dos
aparelhos e, no caso da Cloudflare, um código gerado a partir da sua conta que
não revela quem você é, usado só para medir o uso e evitar abuso. A senha de
acesso a esse servidor é temporária e vale para uma ligação.

### 2.6 Diagnóstico
Quando o aplicativo trava, o Firebase Crashlytics registra o erro, o modelo
do aparelho e a versão do sistema. Serve exclusivamente para corrigirmos
falhas.

---

## 3. Por que tratamos seus dados (bases legais)

| Finalidade | Base legal (LGPD) |
|---|---|
| Criar sua conta e entregar suas mensagens | execução de contrato (art. 7º, V) |
| Parear você com outra pessoa | execução de contrato |
| Impedir abuso, spam e assédio | legítimo interesse (art. 7º, IX) |
| Guardar registros de acesso (IP, data e hora) | cumprimento de obrigação legal (art. 7º, II — Marco Civil da Internet, art. 15) |
| Defender nossos direitos em processo judicial ou administrativo | exercício regular de direitos (art. 7º, VI) |
| Analisar falhas do aplicativo | legítimo interesse |
| Enviar notificações | consentimento (art. 7º, I) — revogável |
| Atender ordem judicial | cumprimento de obrigação legal (art. 7º, II) |

---

## 4. Com quem compartilhamos

Não vendemos, não alugamos e não trocamos seus dados. O compartilhamento se
limita a fornecedores que executam o serviço por nós:

| Fornecedor | Para quê | Onde processa |
|---|---|---|
| **Google Firebase** (Google LLC) | autenticação, banco de dados, arquivos, notificações e relatórios de falha | Estados Unidos e outros |
| **Apple App Store / Google Play** | distribuição e, quando houver, pagamento de assinaturas | conforme cada loja |
| **RevenueCat** | validar recibos de assinatura, quando as assinaturas estiverem ativas | Estados Unidos |
| **Google AdMob** (Google LLC) | mostrar anúncio a quem não é premium | Estados Unidos e outros |
| **Google Cloud – Vertex AI** (Google LLC) | transcrever um áudio ou traduzir uma mensagem de texto, só quando alguém toca em "Transcrever" ou "Traduzir" | Estados Unidos e outros |
| **Cloudflare** (Cloudflare, Inc.) | repassar o áudio das chamadas quando a conexão direta falha (servidor TURN); recebe o endereço IP e um código que não identifica você | rede global, incluindo Estados Unidos |
| **Metered** (metered.ca) | servidor TURN de reserva, usado por versões antigas do app ou se a Cloudflare falhar | rede global |

Todos são obrigados contratualmente a usar os dados apenas para nos prestar o
serviço.

**Divulgação por obrigação legal:** podemos revelar dados diante de ordem
judicial ou requisição de autoridade competente. Analisamos cada pedido,
recusamos os que forem genéricos ou desproporcionais, e entregamos o mínimo
necessário.

**Transferência de negócio:** em caso de fusão, aquisição ou venda, seus
dados podem ser transferidos ao sucessor, que ficará obrigado a esta mesma
política.

---

## 5. Transferência internacional

Nossos fornecedores mantêm servidores fora do Brasil, principalmente nos
Estados Unidos. A transferência acontece com base no art. 33 da LGPD e, para
dados vindos da Europa, em Cláusulas Contratuais Padrão aprovadas pela
Comissão Europeia. Os dados trafegam sempre criptografados.

---

## 6. Por quanto tempo guardamos

| Dado | Prazo |
|---|---|
| Perfil e conversas | enquanto a conta existir |
| Foto/vídeo de visualização única | até ser aberta, ou 24 horas |
| Fotos, vídeos e áudios das conversas | 30 dias, ou antes, se as duas pessoas apagarem a conversa |
| Status | 24 horas |
| Recado no mural | 24 horas |
| Fila de pareamento | minutos |
| Curtidas e convites | enquanto a conta existir |
| Mensagens da Caixinha do Nimo | 90 dias, ou antes, se você apagar; as barradas por ameaça ou crime, 6 meses |
| Dados técnicos da chamada | apagados ao fim da chamada |
| Cache de traduções de frases curtas (sem ligação com você ou com a conversa) | 30 dias |
| Denúncias | até 2 anos, para reincidência e defesa |
| Registros de acesso (IP, data e hora) | 6 meses (Marco Civil da Internet, art. 15); mais tempo só se uma autoridade pedir a preservação (seção 2.1.2) |
| Outros registros exigidos por lei | conforme o prazo legal |

---

## 7. Como excluir sua conta

Em **Perfil → Conta → Excluir minha conta**. Não pedimos justificativa e não
há período de espera: a exclusão começa no mesmo instante.

O que acontece: seu perfil e sua foto são apagados imediatamente; o banco de
dados do seu aparelho é zerado; e um processo automático remove, em seguida,
suas mensagens, publicações, status e arquivos dos nossos servidores.

**Duas coisas honestas sobre isso:**

1. Mensagens que você enviou para outra pessoa podem permanecer na conversa
   dela, como acontece em qualquer aplicativo de mensagens.
2. Se alguém tirou print ou salvou algo que você enviou, isso está fora do
   nosso alcance.

Excluir a conta **não cancela assinaturas**. O cancelamento é feito na App
Store ou no Google Play.

**O que fica guardado depois da exclusão, por obrigação legal:** os registros
de acesso (IP, data e hora) até completarem 6 meses, ou pelo prazo de um
pedido de preservação feito por autoridade (seção 2.1.2). Eles ficam em
sigilo, fora do alcance do app, e só são usados para cumprir a lei ou defender
direitos em processo.

---

## 8. Seus direitos

Pela LGPD (art. 18), você pode a qualquer momento: confirmar se tratamos seus
dados; acessá-los; corrigir dados incompletos ou desatualizados; pedir
anonimização, bloqueio ou eliminação; pedir a portabilidade; saber com quem
compartilhamos; revogar consentimento; e se opor a um tratamento.

Na Europa e no Reino Unido, o GDPR garante os mesmos direitos, mais o de
apresentar reclamação à autoridade do seu país. Na Califórnia, a CCPA/CPRA
garante saber, excluir, corrigir e não ser discriminado por exercer esses
direitos — e registramos que **não vendemos e não compartilhamos dados
pessoais** no sentido dado por essa lei.

**Como exercer:** escreva para suporte@chatnimo.com. Respondemos em até 15 dias
(LGPD) ou 30 dias (GDPR). Para proteger sua conta, podemos pedir que você
prove o controle dela — por exemplo, informando o código de recuperação ou
enviando o pedido de dentro do aplicativo. Não cobramos por isso.

Você também pode reclamar diretamente à **ANPD** (gov.br/anpd).

---

## 9. Idade mínima

O Nimo Chat é destinado a **maiores de 18 anos**. Não permitimos contas de
menores de idade, e a declaração é feita no aceite dos termos.

**Não tratamos dados de crianças e adolescentes.** Se uma denúncia ou a nossa
moderação indicar que a conta é de menor de idade, ela é suspensa.

Após a análise e confirmação de que a conta pertence a uma pessoa menor de 18
anos, o acesso será encerrado e a conta e seus conteúdos serão excluídos,
ressalvados os registros cuja conservação seja necessária para o cumprimento
de obrigações legais ou para a preservação de evidências em procedimentos
cabíveis. A exclusão será realizada pela equipe responsável, seguindo os
procedimentos internos de segurança e proteção de dados.

Se você é responsável por um adolescente e quer que a conta
dele seja removida, escreva para abuso@chatnimo.com — agimos no mesmo dia,
sem exigir justificativa e sem pedir documento.

Denúncias de perfis que aparentam ser de menores recebem prioridade máxima e
entram em fluxo de suspensão imediata.

> **Por que 18 e não 16.** O aplicativo junta conversa aleatória com
> desconhecidos, filtro por gênero, foto, vídeo, chamada de voz e anonimato.
> Cada peça isolada é defensável; somadas, criam um ambiente em que a
> presença de adolescentes multiplica o risco. E o consentimento de um
> responsável não resolveria isso de verdade: num aplicativo anônimo,
> **nenhum dos dois lados tem como saber a idade real do outro**.

---

## 10. Segurança

Usamos criptografia em trânsito (HTTPS/TLS) em toda comunicação, criptografia
em repouso nos servidores do Firebase, e regras de acesso que limitam, no
próprio servidor, o que cada pessoa consegue ler.

Vale explicar uma decisão de arquitetura: **sua lista de amigos não é legível
por ninguém além de você** — nem pelos seus próprios amigos. O feed funciona
ao contrário do óbvio: em vez de perguntar "quem são os amigos dessa pessoa",
cada publicação pergunta "essa pessoa me tem como amigo". O resultado é que
não existe forma de mapear quem conhece quem.

**Sobre o que não podemos prometer:** nenhum sistema é inviolável. Não
oferecemos criptografia de ponta a ponta nas mensagens de texto — elas são
criptografadas em trânsito e em repouso, mas tecnicamente poderíamos acessá-las
para cumprir ordem judicial. Preferimos dizer isso a vender uma segurança que
não entregamos. As **chamadas de voz**, essas sim, não passam por nós.

Em caso de incidente de segurança, comunicaremos os afetados e a ANPD nos
prazos legais.

---

## 11. Conteúdo de outras pessoas

O Nimo Chat conecta desconhecidos. Não lemos suas conversas: as mensagens
de texto das conversas privadas não passam por filtro automático nem por
revisão — só são analisadas se alguém da conversa fizer uma denúncia.
(Recados do Mural, publicações do Feed, Status e discussões em grupo, que
outras pessoas veem, passam por um filtro automático de palavras.) Fotos enviadas passam por uma verificação automática adicional, sem
revisão humana, que busca apenas sinais de nudez explícita ou violência
gráfica em confiança máxima — quando identificado, o conteúdo é apagado
automaticamente e a conta vai para revisão. Você é responsável pelo que
escreve e envia.

Existem ferramentas de denúncia e bloqueio em toda conversa. **Analisamos
toda denúncia em até 24 horas** e removemos quem violar as regras. Casos
graves — suspeita de menor de idade, nudez não consentida, violência —
resultam em suspensão automática e imediata.

---

## 12. Publicidade

O plano gratuito do Nimo Chat mostra anúncio em tela cheia (intersticial)
em dois momentos específicos: ao apertar "Buscar" e ao sair de uma
conversa. Nunca aparece durante o chat em si. Quem assina o plano pago não
vê nenhum anúncio.

Os anúncios são fornecidos pelo Google AdMob. Para isso, o AdMob pode
coletar e processar, através do seu dispositivo: um identificador de
publicidade (que você pode resetar ou limitar nas configurações do seu
aparelho), endereço IP aproximado, informações técnicas do dispositivo e
— apenas com o seu consentimento explícito, quando sua região exige
(União Europeia, Reino Unido) — dados para personalizar o anúncio
mostrado. Fora dessas regiões, seguimos o padrão do Google, que também
pode pedir consentimento conforme a legislação local aplicável.

Você pode gerenciar suas preferências de anúncio a qualquer momento nas
configurações de privacidade do seu sistema (iOS: Ajustes > Privacidade >
Rastreamento; Android: Configurações > Google > Anúncios).

O tratamento desses dados pelo Google segue a [política de privacidade do
Google](https://policies.google.com/privacy) e a [política de publicidade
do AdMob](https://support.google.com/admob/answer/6128543).

Seus dados **nunca** são vendidos a anunciantes ou corretores de dados — o
AdMob os processa como prestador de serviço, sob a mesma base contratual
da seção 4.

---

## 13. Alterações

Podemos atualizar esta política. Mudanças relevantes serão avisadas dentro do
aplicativo com pelo menos 15 dias de antecedência. A data no topo indica a
última revisão.

---

## 14. Contato

**Leonardo Mondaine**
R. Presidente João Goulart, 675 — Cascavel, Paraná, Brasil

| Assunto | E-mail |
|---|---|
| Dúvidas, dados pessoais e conta | suporte@chatnimo.com |
| Denúncias e segurança | abuso@chatnimo.com |

Encarregado de dados (DPO): Leonardo Mondaine — suporte@chatnimo.com

Respondemos em poucos dias úteis.
