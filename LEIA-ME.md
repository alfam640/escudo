# Escudo: guia completo

O **Escudo** é um app Android que ajuda você a ficar longe de conteúdo +18 no celular. Ele foi feito pra ser difícil de burlar nos momentos de impulso, e tudo o que ele guarda fica só no seu celular.

Versão deste guia: **7.1**

---

## 1. O que o Escudo faz

### Bloqueia
- **Sites +18** em qualquer navegador e app, no Wi-Fi e nos dados móveis, usando um filtro de DNS (veja a seção 8).
- **Busca segura** forçada no Google e no Bing.
- **Apps de live e chat de vídeo**, como Bigo Live, Super Live, Poppo, Tango, Chamet, Vava, Voya, Huma, Meli e mais de 100 outros. Também bloqueia apps com "live" ou "chat" no nome.
- **Apps de relacionamento**, como Bumble, Grindr, Hinge e outros.
- **Navegadores com VPN própria** (Firefox, Edge, Vivaldi, Avast, Tenta e Puffin). Eles passam por fora do filtro. Essa opção vem ligada, e desligar pede a senha.
- **Apps feitos pra furar bloqueio**, como Tor, Opera, Aloha e apps de VPN. Esses ficam bloqueados sempre.

### Descobre apps novos sozinho
- **Raio-X:** o Escudo olha as peças que vêm dentro de cada app (motor de vídeo ao vivo, filtro de beleza, animação de presentes). Assim ele pega apps de live mesmo fora da Play Store ou com outro nome. Roda uma vez por app, quando ele é instalado ou atualizado, e não usa internet.
- **Conferência na Play Store:** o Escudo lê a página de cada app instalado. Ele bloqueia o app quando:
  - a categoria é Namoro;
  - a classificação é 18 anos;
  - o nome na loja tem "Live", "Stream" ou "Video Chat";
  - o nome tem "Chat" junto com amigos, encontros, vídeo ou voz;
  - a descrição fala de live, chat com estranhos ou relacionamento.

  App novo é conferido logo depois de instalado. Os outros são conferidos de novo a cada 30 dias.
- Os apps achados ficam em **Configurações → Achados na conferência**. Se algum for bloqueado por engano, dá pra liberar com a senha.

Quando um app bloqueado é aberto, a tela **"App bloqueado"** cobre tudo na hora, explicando o motivo e com as opções **Sair do app** ou **Desinstalar**.

### Nunca bloqueia
- **Redes e mensagens:** TikTok, Instagram, Facebook, Messenger, WhatsApp, Telegram, Discord, X (Twitter) e Reddit.
- **Relacionamento liberado:** Tinder, Badoo e Happn.
- **Dinheiro:** bancos e apps de pagamento, como InfinitePay, PagBank, Mercado Pago, PicPay, Inter, C6, Stone e Cielo.
- **Outros:** apps do gov.br, **jogos**, ChatGPT e Gemini.
- **Compras:** apps de compras (Shopee, Mercado Livre…) ficam de fora da conferência, mesmo que tenham lives de vendas.

### Protege a si mesmo
- Não pode ser desinstalado enquanto estiver ativo.
- Se alguém abrir a lista **"Apps do administrador do dispositivo"** (inclusive pela notificação "Falha na desinstalação"), o Escudo fecha a lista na hora e mostra a tela **"Proteção do Escudo"**.
- Se alguém tocar em **Desativar** o administrador, aparece a tela **"Proteção do Escudo"** e a janela de confirmação do Android é fechada.
- Se alguém mudar o DNS ou ligar uma VPN, aparece um aviso que só some quando tudo volta ao normal.

---

## 2. Como instalar

1. Abra o arquivo **Escudo.apk** que você recebeu.
2. Se o Android pedir, permita **instalar apps desta fonte**.
3. Se o Play Protect avisar, toque em **Mais detalhes → Instalar mesmo assim**.
4. Toque em **Abrir**.

---

## 3. Primeiro acesso (9 passos)

Ao abrir o Escudo pela primeira vez, o Android pergunta se o app pode enviar notificações. Toque em **Permitir**, senão a mensagem diária não chega.

1. **Boas-vindas:** 6 telas explicando o app. Dá pra pular.
2. **Seu nome:** aparece na saudação da tela inicial. Também dá pra pular.
3. **Criar senha:** 4 números, digitados duas vezes. O ideal é que **uma pessoa de confiança** crie e guarde essa senha.
4. **Senha esquecida:** escolha o prazo (1 mês, 3 meses, 6 meses ou 1 ano). Veja a seção 6.
5. **Permissões:** ative as 3.
   - **Administrador do aparelho:** toque em Ativar.
   - **Sobrepor a outros apps:** ative o Escudo na lista.
   - **Acesso ao uso:** o Android trava essa permissão em apps instalados fora da Play Store. Siga o passo a passo que aparece na tela:
     1. Toque em **Tentar ativar**. Vai aparecer "Acesso negado": toque em **Fechar**.
     2. Toque em **Abrir informações do app → ⋮ (canto de cima) → Permitir configurações restritas** e confirme.
     3. Toque em **Ativar acesso ao uso** e ative o Escudo.
     > Na Samsung, se os ⋮ não mostrarem a opção, desligue antes o **Bloqueador automático** em *Configurações → Segurança e privacidade*. Depois pode ligar de novo.
6. **Ativar o filtro:** toque em **Ativar filtro**. O endereço já vai copiado. Na tela do Android:
   1. Toque em **DNS privado** (em alguns celulares fica em *Mais configurações de conexão*).
   2. Escolha **Nome do host do provedor**.
   3. Toque no campo, em **Colar** e em **Salvar**.
   4. Volte pro Escudo.
7. **O que bloquear:** Sites +18, Apps de relacionamento, Apps de live e Navegadores com VPN. Tudo vem ligado. Desligue o que não quiser.
8. **Teste:** o Escudo confere se o filtro está funcionando.
9. **Pronto:** abre a tela inicial.

---

## 4. Tela inicial

De cima pra baixo:

- **Saudação** ("Bom dia", "Boa tarde" ou "Boa noite") com o seu nome e a engrenagem ⚙️ das configurações.
- **Anel de dias:** quantos dias você está firme desde que instalou. O anel enche até a próxima medalha.
- **Semana em bolinhas:** os 7 dias da semana (segunda a domingo). Os dias firme ficam verdes, e o dia de hoje fica com contorno.
- **Como você está hoje?:** toque numa das 5 carinhas (😞 😐 🙂 😄 💪). O humor fica salvo. Num dia difícil, o Escudo sugere o SOS.
- **Palavra do dia:** um versículo diferente por dia, em linguagem simples.
- **Desafio de hoje:** uma tarefa simples por dia (caminhar, ligar pra alguém, ler…). Toque em **Feito** quando cumprir.
- **Apps bloqueados hoje / Bloqueios no total:** toque em cada card pra ver **quais apps foram bloqueados**, quantas vezes e em que horários.
- **Vitórias contra a vontade:** quantas vezes você usou o SOS e segurou firme (sem nenhum bloqueio nos 30 minutos seguintes).
- **Seu horário de risco:** o horário em que mais acontecem bloqueios, com um gráfico das 24 horas. Aparece depois de alguns dias de uso.
- **Medalhas:** 🌱 1 dia, 🔥 1 semana, 🥉 1 mês, 🥈 3 meses, 🥇 6 meses e 👑 1 ano. Toque numa medalha pra ver a mensagem dela. Quando você ganha uma nova, aparece uma comemoração.
- **Desativar proteção (pede senha):** no fim da tela. Desliga toda a proteção.
- **SOS · Me ajuda agora:** fica fixo embaixo, sempre à mão. Veja a seção 5.

Se aparecer um cartão laranja **"Proteção incompleta"**, toque em **Arrumar agora**.

A **mensagem de incentivo do dia** (365 mensagens diferentes) chega por notificação às 8h.

---

## 5. Botão SOS

Pros momentos de vontade forte:
1. O **vídeo de apoio** abre na hora no YouTube.
2. Ao voltar pro Escudo, aparece:
   - **Seu motivo:** toque pra escrever por que você decidiu mudar. Ele aparece toda vez.
   - **Respirar 2 minutos:** siga o círculo (inspire 4s, segure 4s, solte 6s).
   - **Ver o vídeo de novo.**

> A vontade é como uma onda: sobe, chega no pico e passa. Em geral, dura poucos minutos.

---

## 6. Senha

- É pedida pra **desligar a proteção**, **desligar uma categoria** (inclusive Navegadores com VPN), **liberar um app achado na conferência**, **diminuir o prazo** e **trocar a senha**.
- **Ligar** qualquer coisa é sempre na hora, sem senha.
- Depois de **3 erros**, é preciso esperar **5 minutos**.

### Esqueci a senha
1. Na tela de senha, toque em **Esqueci a senha → Confirmar**. Precisa de internet.
2. A proteção **continua ligada** e começa a contagem do prazo escolhido.
3. No fim do prazo, o bloqueio é liberado sozinho e você cria uma senha nova.
4. Se lembrar a senha antes, é só digitar que a contagem é cancelada.

O prazo usa a hora da internet, então mudar o relógio do celular não adianta.

> **Só existem dois jeitos de desligar o Escudo:** a senha, ou o fim do prazo do "Esqueci a senha".

---

## 7. Configurações (⚙️)

- **O que bloquear:** liga e desliga as categorias. Desligar pede a senha.
- **Achados na conferência:** lista dos apps que o raio-X e a conferência bloquearam sozinhos, com a opção **Liberar** (pede a senha).
- **Hora de dormir:** crie horários (ex.: "Dormir", 22:00 às 06:00) com os dias e os apps que ficam bloqueados nesse horário, inclusive apps que o Escudo normalmente libera, como Instagram, TikTok e YouTube. No horário, se você abrir o app, o Escudo fecha ele (volta pra tela inicial) e sobe uma caixa de baixo, no estilo do Samsung: "🌙 Dormir — O Instagram está bloqueado até as 06:00. Descansa, amanhã tem mais.", com **Liberar com a senha** (libera até o fim do horário) e **OK**. Criar ou ligar um horário é na hora; desligar, mudar ou apagar um horário ligado pede a senha.
- **Prazo se esquecer a senha:** aumentar é na hora, diminuir pede a senha.
- **Trocar senha:** pede a senha atual.
- **Seu nome.**
- **Sobre o app:** rever as telas de boas-vindas.
- No fim da tela aparece a **versão** instalada (ex.: "Escudo · Versão 7.1").

---

## 8. O filtro de DNS

O Escudo aceita dois filtros. Se você colocar qualquer outro endereço, ou desligar o DNS privado, o aviso aparece.

| Filtro | Endereço | +18 | Anúncios | Comentários do YouTube |
|---|---|---|---|---|
| **CleanBrowsing Adulto** (padrão) | `adult-filter-dns.cleanbrowsing.org` | Bloqueia | Aparecem | Aparecem |
| **AdGuard Família** | `family.adguard-dns.com` | Bloqueia | Somem na maioria dos apps e sites | Ficam ocultos (Modo Restrito) |

Pra trocar, vá em **DNS privado** no Android e cole o outro endereço. O Escudo aceita os dois sem aviso.

> Nenhum DNS consegue tirar os anúncios do YouTube, do Instagram e do Facebook. Pra anúncios ruins no Facebook, toque nos **⋯ do anúncio → Ocultar anúncio** e depois **Denunciar anúncio**.

---

## 9. Como o Escudo se protege

| Se alguém tentar… | O que acontece |
|---|---|
| Desinstalar pelo ícone | O Android diz que não é possível (o Escudo é administrador). |
| Abrir a lista de administradores (pela notificação ou pelas Configurações) | A lista **fecha na hora** e aparece a tela "Proteção do Escudo". |
| Tocar em **Desativar** o administrador | Aparece a tela **"Proteção do Escudo"** e a confirmação é fechada. |
| Desligar o Sobrepor do Escudo | Ao **sair da página** das Configurações, a tela trava e **acende sozinha** mostrando, por cima da tela de bloqueio, **"Religue o Sobrepor do Escudo"**. Ao desbloquear, a tela de ativar abre sozinha (precisa da permissão **Notificações em tela cheia**, que o Escudo pede na tela inicial). Se sair sem religar, tem **1 minuto** nas primeiras 24 horas depois de instalar a 7.1; depois disso fica **25 segundos** pra sempre, antes de travar de novo. |
| Mudar ou desligar o DNS | Aviso **"Filtro desligado"**, que só some quando o filtro volta. |
| Ligar uma VPN | Aviso **"VPN ligada"**, que só some quando ela é desligada. |
| Tocar em "Arrumar agora" e sair das Configurações | O aviso volta na hora. Os 45 segundos de folga só valem dentro das Configurações. |
| Abrir um app de live, relacionamento ou navegador com VPN | Tela **"App bloqueado"** na hora, com o motivo. |
| Instalar um app bloqueado | Aviso com a opção de desinstalar. |
| Reiniciar o celular | O Escudo volta sozinho. |

O Escudo confere tudo **4 vezes por segundo**, e **40 vezes por segundo** nas Configurações.

---

## 10. Limites (o que nenhum app consegue impedir)

- **Reset de fábrica** apaga tudo, inclusive o Escudo.
- **Modo de segurança** desliga os apps baixados até reiniciar.
- **Forçar parada** (em Informações do app) para a vigilância até reiniciar ou abrir o Escudo. Mesmo assim, o **filtro de sites +18 continua funcionando** e o app **não pode ser desinstalado**.
- **Telegram:** o filtro não alcança o conteúdo dentro do app.
- **Anúncios do Facebook e do Instagram** não dá pra tirar pelo DNS.
- Um app de live novo, **fora da Play Store** e com peças que o raio-X ainda não conhece, pode passar. Se isso acontecer, mande o nome pra ele entrar na lista.
- Às vezes um app normal é bloqueado por engano. Dá pra liberar em **Achados na conferência**, com a senha.

---

## 11. Atualizar o Escudo

1. Abra o APK da versão nova.
2. Toque em **Atualizar** e instale **por cima**, sem desinstalar. Tudo continua salvo: senha, dias, medalhas, histórico e configurações.

> Não dá pra instalar uma versão **mais antiga** por cima de uma mais nova. O Android mostra "App não instalado".

---

## 12. Dúvidas comuns

**A internet fica mais lenta?** Não. O filtro só confere o endereço dos sites.

**Os bancos e apps de pagamento funcionam?** Sim, normalmente.

**Aparece um ícone na barra?** Só uma notificação discreta, sem som, no fim da lista. O Android exige ela pro Escudo ficar ativo.

**Gasta muita bateria?** Não. Cada conferência é leve, e o raio-X só roda quando um app é instalado ou atualizado.

**Gasta internet?** Pouco. O raio-X não usa nenhuma. A conferência na Play Store usa mais ou menos o mesmo que abrir a página de um app, e só quando um app é instalado ou a cada 30 dias.

**O Escudo vê minhas mensagens ou o que eu acesso?** Não. Ele não lê a tela nem o conteúdo dos apps, e nada sai do celular. A política de privacidade completa está em **alfam640.github.io/escudo**.

**Tive uma recaída. E agora?** Não quer dizer que deu tudo errado. Faz parte do caminho pra muita gente. O importante é continuar. Procure também apoio: um psicólogo, um grupo como o DASA ou uma pessoa de confiança. 💪

---

## Opcional: ativação automática do filtro

Com uma permissão especial, o Escudo liga o DNS sozinho e **volta ele na hora** se alguém mudar, sem a folga de 45 segundos. É feito uma vez, pelo próprio celular (Android 11 ou mais novo), e **não precisa remover contas**:

1. Ative as **Opções do desenvolvedor** (*Sobre o telefone → toque 7 vezes em "Número da versão"*).
2. Ligue a **Depuração sem fio**.
3. Num app de terminal ADB no próprio celular (ex.: **LADB** ou **Shizuku + aShell**), rode:
   ```
   pm grant com.escudo.app android.permission.WRITE_SECURE_SETTINGS
   ```
4. **Desligue as Opções do desenvolvedor.** A permissão continua valendo, e os apps de banco voltam a funcionar normal.
