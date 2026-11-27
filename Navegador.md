O omapass atende a extensão KeePassXC-Browser no lugar do KeePassXC. A extensão preenche
login, senha e código TOTP nos sites e oferece salvar os logins novos, com qualquer um dos quatro
backends. Funciona no Firefox, LibreWolf, Zen, Chrome, Chromium, Brave, Vivaldi e Edge. Por
enquanto, só no Linux.

A opção vem desligada.

## Ligando

1. Em `Ctrl+O`, marque **Integração com o navegador** e salve. A linha de status diz para quais
   navegadores a integração foi configurada.
2. Instale a extensão KeePassXC-Browser no navegador.
3. Reinicie o navegador. O Firefox e os derivados (o Zen, o LibreWolf) só enxergam a mudança ao
   abrir de novo; antes disso, clicar em **Conectar** não faz nada.
4. Com um banco desbloqueado no omapass, clique em **Conectar** na extensão. O omapass pede um nome
   para a conexão (`firefox-notebook`, por exemplo). Esc recusa.

Com o omapass fechado, a extensão mostra que não está conectada, e as consultas que ela faz sozinha
(ao abrir o navegador, ao carregar uma página) não abrem o omapass. Quando você pede para
desbloquear, clicando no ícone da extensão num campo de login, o omapass é aberto. Com o banco
travado, a extensão avisa que ele não está aberto, e pedir para desbloquear traz a janela do
omapass para a frente no Hyprland.

## Preenchendo

Na primeira vez que um site pede logins, o omapass lista as entradas que servem para ele e você
marca quais podem ser entregues. `Espaço` marca e desmarca, `Tab` passa para a próxima, `Enter`
libera as marcadas e `Esc` nega todas. Com **Lembrar para este site** marcado (o padrão), a
resposta vale para as próximas vezes, tanto o sim quanto o não.

Uma entrada serve para um site quando a URL dela, ou uma das [URLs adicionais](URLs-adicionais),
tem o mesmo host ou um domínio pai dele:
`example.com` serve para `login.example.com`, mas não o contrário. Se a URL da entrada tem porta,
a porta também precisa bater.

No [pass](pass), que não lista as URLs sem decifrar cada entrada, vale o nome: `Web/github.com`
serve para o GitHub. É a mesma convenção do browserpass e do passff.

O código TOTP vai junto com o login, quando a entrada tem um (veja [TOTP](TOTP)).

## Salvando

Quando você entra num site com um login que o omapass não tem, a extensão oferece salvar. O login
novo vai para o grupo escolhido na extensão ou, sem escolha, para `KeePassXC-Browser Passwords`,
o mesmo grupo que o KeePassXC usa. O título é o endereço do site; um segundo login para o mesmo
site ganha um número (`github.com (2)`). O site que salvou o login já fica liberado para ele.

Trocar a senha de uma entrada que já existe pede confirmação no omapass. O resto da entrada (URL,
notas, OTP) fica como estava.

## Onde fica cada coisa

| | KeePass (KDBX 4) | pass, Bitwarden, 1Password e KDBX 3.1 |
|---|---|---|
| Conexões | no próprio `.kdbx`, como `KPXC_BROWSER_<nome>` | em `~/.local/share/omapass/browser/`, um arquivo por cofre, legível só pelo seu usuário |
| O que foi liberado ou negado por site | no próprio `.kdbx`, em cada entrada (`KeePassXC-Browser Settings`) | no mesmo arquivo |

No KeePass são os mesmos lugares do KeePassXC: um navegador conectado ao banco pelo KeePassXC
continua conectado quando o banco abre no omapass, e vice-versa.

Ao ligar a opção, o omapass escreve um arquivo por navegador dizendo qual programa ele deve abrir
para a extensão (`~/.mozilla/native-messaging-hosts/` e
`~/.config/<navegador>/NativeMessagingHosts/`). Se o arquivo já aponta para outro programa, como o
KeePassXC, o omapass pergunta antes de trocar. Desligar a opção apaga só os arquivos do omapass.
O KeePassXC e o omapass não atendem o navegador ao mesmo tempo: o que abrir primeiro fica com ele.

## O que não tem

Passkeys, auto-type e a lista de todas as entradas para a extensão. A extensão recebe uma resposta
de "ação não suportada" para elas.

## Quando não funciona

- **Clicar em Conectar não faz nada:** reinicie o navegador depois de ligar a opção.
- **A pergunta não aparece:** olhe a janela do omapass. Só o pedido de desbloqueio traz a janela
  para a frente; as outras perguntas (liberar um login, confirmar uma senha nova) podem estar
  esperando atrás de outra janela.
- **"Outro programa já está atendendo o navegador":** o KeePassXC está aberto com a integração
  dele ligada. Feche-o e ligue a opção de novo.

Os detalhes de segurança estão em [Segurança](Segurança#navegador).
