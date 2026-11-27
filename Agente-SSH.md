O omapass adiciona as chaves SSH dos bancos ao agente OpenSSH da sessão e tira quando o banco
trava. A chave privada não precisa ficar num arquivo em `~/.ssh` e só funciona enquanto o banco
está aberto. No Windows, as opções de SSH não aparecem, e a configuração automática do agente e
da janela de confirmação é só do Linux.

## Quais chaves

- **KeePass**: entradas com a chave como anexo e um anexo `KeeAgent.settings`, o formato que o
  KeePassXC usa. As chaves que você já configurou no KeePassXC aparecem sem migrar nada, e as
  opções gravadas lá (adicionar ao abrir, confirmação, tempo de vida) valem como padrão.
- **Bitwarden**: os itens do tipo chave SSH.
- **pass e 1Password**: não têm suporte.

A chave privada precisa estar sem frase secreta. Ela vai para o `ssh-add` pela entrada padrão,
sem passar por arquivo em disco.

## Cadastrando uma chave

No KeePass e no Bitwarden, `Ctrl+N` deixa escolher entre login e chave SSH (no Bitwarden, também
nota segura, cartão e identidade). Uma chave SSH pede a
chave privada e, opcionalmente, a pública; em branco, a pública é tirada da privada. Se as duas
não forem do mesmo par, o omapass não salva. No KeePass, a chave vira o anexo `id_ssh` com um
`KeeAgent.settings`, que o KeePassXC também lê.

## Preparando o agente

O omapass usa o agente de `SSH_AUTH_SOCK`. Se a variável estiver vazia, ele tenta
`$XDG_RUNTIME_DIR/ssh-agent.socket`. Precisa das ferramentas do OpenSSH (`ssh-add` e
`ssh-keygen`).

Para o omapass e os terminais usarem o mesmo agente em todos os logins, marque em `Ctrl+O`, na
seção SSH, **Configurar e iniciar o ssh-agent na sessão do usuário**, ou rode:

```bash
omapass --install-ssh-agent
```

Isso habilita o `ssh-agent.socket` do OpenSSH (ou cria um serviço `omapass-ssh-agent.service`
quando o sistema não tem essa unidade) e grava `SSH_AUTH_SOCK` em
`~/.config/environment.d/90-omapass-ssh-agent.conf`. No Omarchy (UWSM), também em
`~/.config/uwsm/env.d/20-omapass-ssh-agent`. Saia da sessão e entre de novo para os terminais já
abertos verem a variável. `omapass --uninstall-ssh-agent` desfaz.

Para conferir, rode `ssh-add -l` num terminal. `The agent has no identities.` quer dizer que a
conexão funcionou e o agente ainda está vazio.

<details>
<summary>Fazendo à mão, sem o omapass</summary>

```bash
systemctl --user enable --now ssh-agent.socket
mkdir -p ~/.config/uwsm/env.d
echo 'export SSH_AUTH_SOCK="$XDG_RUNTIME_DIR/ssh-agent.socket"' > ~/.config/uwsm/env.d/60-ssh-agent
```

Depois, saia da sessão gráfica e entre de novo.
</details>

## Usando

No menu de uma chave SSH (`Espaço` ou botão direito), aparece **Adicionar ao agente SSH** ou
**Remover do agente SSH**, conforme a chave esteja ou não no agente. A checagem olha as chaves
públicas carregadas no agente, então duas entradas com a mesma chave (ou uma chave adicionada pelo
terminal) já aparecem como carregadas. Depois de adicionar, `ssh-add -l` mostra a impressão digital,
e `ssh usuario@servidor` usa a chave se a pública estiver autorizada no servidor.

Em **Opções do agente SSH**, no mesmo menu:

- **Adicionar ao desbloquear o banco**
- **Pedir confirmação a cada uso** (`ssh-add -c`)
- **Tempo de vida em segundos** (`ssh-add -t`; 0 usa o padrão do agente)

As opções ficam neste computador, nas configurações do omapass, e não mudam o `.kdbx` nem o item
do Bitwarden. Elas valem na próxima vez que a chave for adicionada: se a chave já estiver no
agente, remova e adicione de novo. Se duas entradas têm a mesma chave, vale a opção da entrada que
a adicionou.

Ao travar o banco ou fechar o omapass, as chaves que ele adicionou saem do agente. Chaves que
outro programa adicionou ficam.

## Confirmação a cada uso

Com a confirmação ligada, o agente abre uma janela a cada uso da chave, pelo programa de
`SSH_ASKPASS`. O próprio omapass pode ser essa janela: marque em `Ctrl+O`, na seção SSH, **Usar o
omapass como janela de confirmação SSH**, ou rode:

```bash
omapass --install-ssh-askpass
```

Isso grava `SSH_ASKPASS` e `SSH_ASKPASS_REQUIRE=prefer` em
`~/.config/environment.d/90-omapass-ssh-askpass.conf` (e em
`~/.config/uwsm/env.d/20-omapass-ssh-askpass` no Omarchy) e avisa o systemd do usuário. Saia da
sessão e entre de novo, ou reinicie o `ssh-agent`. `omapass --uninstall-ssh-askpass` desfaz.

A janela tem **Permitir** e **Recusar** e também atende os outros pedidos do OpenSSH, como a frase
secreta de uma chave em arquivo. O `make install` instala o atalho `omapass-ssh-askpass`, que abre
só essa janela (o mesmo que `omapass --ssh-askpass`).

A janela de confirmação tem a classe `omapass-askpass`, diferente da janela principal (`omapass`),
para não herdar as regras de janela dela. Ela tem tamanho fixo e abre flutuando no Hyprland; para
uma regra só dela, use `class:^(omapass-askpass)$`.

No Arch, o `PKGBUILD` gera um pacote opcional, `omapass-ssh-askpass-git`, que registra o omapass
como `/usr/lib/ssh/ssh-askpass`, o programa que o OpenSSH procura quando `SSH_ASKPASS` não está
definido. Ele substitui o `x11-ssh-askpass`, que continua servindo como alternativa.

## Quando não funciona

- **"Não foi possível acessar o agente SSH"**: `SSH_AUTH_SOCK` não aponta para um agente rodando,
  ou faltam as ferramentas do OpenSSH. Veja [Preparando o agente](#preparando-o-agente).
- **"O OpenSSH não conseguiu ler a chave privada"**: a chave tem frase secreta ou não está num
  formato que o `ssh-add` leia.
- **"A chave já está no agente SSH"**: para aplicar opções novas, remova pelo menu e adicione de
  novo.
- **`agent refused operation` sem janela de confirmação**: rode
  `journalctl --user -u ssh-agent.service -b`. Se aparecer
  `exec(/usr/lib/ssh/ssh-askpass): No such file or directory`, falta o programa de confirmação:
  configure o omapass como askpass (acima) ou instale o `x11-ssh-askpass`.
