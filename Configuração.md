`Ctrl+O` abre as configurações dentro do omapass, de qualquer tela. O modal edita o
`config.toml` e aplica na hora o diretório de busca, a ordenação por uso, o auto-lock, a lista
de palavras do gerador e os ícones dos sites, que são as opções que valem sem reiniciar. Tema e idioma continuam só no
arquivo, porque são lidos uma vez na abertura.

Ao gravar, só os valores dessas chaves mudam; comentários, ordem das linhas e chaves que o
omapass não conhece ficam como estavam. O botão **Escolher…** ao lado do diretório (ou `Ctrl+D`)
abre o seletor de pastas do sistema, pelo xdg-desktop-portal; o campo continua aceitando um
caminho digitado. O botão ao lado da lista de palavras (ou `Ctrl+F`) escolhe um arquivo seu. O
arquivo escolhido é copiado para `~/.config/omapass/wordlists/` e o
caminho da cópia é gravado, assim a lista continua valendo se você mover ou apagar o original.
Listas com menos de 1.296 palavras (o mínimo para a frase ter força) são recusadas na hora, com o
número de palavras na mensagem.

## Arquivos

Em `~/.config/omapass/`:

- `config.toml`: caminho de busca, recency, tema ativo, idioma, tempo de auto-lock, lista de palavras do gerador e ícones dos sites
- `themes/*.toml`: sobreposições de cores
- `wordlists/*`: listas de palavras trazidas pelo modal de configurações

> **Vindo do fpass:** se `~/.config/omapass` não existir e `~/.config/fpass`
> existir, o omapass continua usando o diretório antigo: histórico, temas e
> bancos criados pela interface seguem funcionando sem nenhum passo manual.
> Para adotar o nome novo, basta `mv ~/.config/fpass ~/.config/omapass`.

## config.toml

```toml
[general]
path = "~/docs/keepass"
recency = true
theme = "default"
language = "pt-BR"
lock_minutes = 10

[generator]
wordlist = "auto"

[icons]
download = false
duckduckgo = false
```

`path` define onde o omapass procura tanto arquivos `.kdbx` quanto password-stores do pass
(diretórios com `.gpg-id`). O padrão é o diretório home. O `~/.password-store` convencional é
sempre verificado, mesmo que `path` aponte para outro lugar.

`language` controla o idioma da interface, em ordem de prioridade: (1) valor explícito no
config.toml (`"pt-BR"`/`"en"`); (2) com `"auto"` ou sem a chave, o `$LANG`/`$LC_ALL` do sistema;
(3) se nada foi configurado nem detectado, inglês. Só o texto gerado pelo próprio omapass é
traduzido; mensagens de erro que vêm direto do `pass` ou do `gpg` continuam no idioma dessas
ferramentas.

`lock_minutes` define, em minutos, quanto tempo de inatividade até o banco desbloqueado ser
travado (a interface volta para a tela de bancos, pedindo a senha de novo). Sem a chave, o padrão
é 10. `lock_minutes = false` desativa o auto-lock, e o banco fica desbloqueado enquanto o omapass
estiver aberto.

`wordlist` escolhe a lista de palavras do gerador; veja [Gerador de senhas](Gerador-de-senhas#listas-de-palavras).

`[icons]` liga os ícones dos sites na lista (`download`) e, como alternativa para sites sem ícone,
o serviço do DuckDuckGo (`duckduckgo`). Os dois vêm desligados; veja [Ícones](Ícones).

## Cores

Por padrão (`theme = "default"`) as cores vêm do tema ativo do Omarchy, em
`~/.local/state/omarchy/current/theme/colors.toml`, e são reaplicadas na hora
quando você troca de tema, sem reiniciar o omapass. Sem o Omarchy
instalado, o omapass usa Catppuccin Mocha ou Latte conforme a preferência
clara/escura do desktop.

As janelas de vidro do Omarchy também valem: com `omarchy hyprland window
transparency glassy` o fundo da janela fica translúcido (0,75) e o Hyprland
borra o que está atrás; com `transparent`, o padrão, o efeito é bem mais leve
(0,96); com `opaque` tudo fica sólido. Modais e menus seguem sólidos, e a troca
vale na hora.

Um tema próprio sobrepõe só os papéis que declarar; o resto continua
vindo do Omarchy. Em `~/.config/omapass/themes/tema.toml`:

```toml
[theme]
name = "meu-tema"

[colors]
Title = "#00AAAA"
Base = "#CCCCCC"
Guidance = "#666666"
```

e então `theme = "meu-tema"` no `config.toml`. Os papéis disponíveis são
`Title`, `Base`, `Guidance`, `Annotation`, `Important`, `AlertInfo`,
`AlertWarn` e `AlertError`.

## Fonte, cantos e tamanho do texto

A interface usa a fonte do sistema. Senhas, a senha gerada, os códigos TOTP e as teclas da lista
de atalhos usam a família `monospace`, a que o `omarchy font set` grava em
`~/.config/fontconfig/fonts.conf`, para que `l`, `1` e `I` não se confundam:

```bash
omarchy font list
omarchy font set "CaskaydiaMono Nerd Font"
```

Como o Qt resolve o fontconfig na inicialização, a mudança aparece ao reabrir o
omapass, como o Omarchy já avisa que acontece com o Ghostty e o Foot.

Os cantos seguem o arredondamento das janelas do Hyprland (`decoration:rounding`) e mudam junto
com ele, sem reiniciar.

O tamanho do texto segue o do desktop, ao vivo: `omarchy display text size`
ou o `text-scaling-factor` do GNOME.

## Agente SSH no Omarchy

Para o omapass e o comando `ssh` usarem o mesmo agente OpenSSH em todos os logins,
configure o socket uma vez no ambiente da sessão. Estes passos se aplicam ao Omarchy
com UWSM e à unidade de usuário `ssh-agent.socket` do OpenSSH.

1. Habilite o socket para os próximos logins e ative-o na sessão atual:

   ```bash
   systemctl --user enable --now ssh-agent.socket
   ```

2. Crie o diretório com `mkdir -p ~/.config/uwsm/env.d`. No arquivo
   `~/.config/uwsm/env.d/60-ssh-agent`, salve a linha abaixo:

   ```sh
   export SSH_AUTH_SOCK="$XDG_RUNTIME_DIR/ssh-agent.socket"
   ```

3. Saia da sessão gráfica e entre novamente. Em um terminal, execute `ssh-add -l`.
   A mensagem `The agent has no identities.` indica que a conexão funcionou e o agente
   ainda está vazio.

4. No omapass, abra o menu de contexto da chave SSH e adicione-a ao agente.
   Execute `ssh-add -l` novamente para conferir a impressão digital. Se a chave pública
   correspondente estiver autorizada no servidor, conecte-se com `ssh usuario@servidor`.

### Pedir confirmação a cada uso

Para aprovar o uso da chave em uma janela, instale o pacote opcional no Arch Linux ou no Omarchy:

```sh
sudo pacman -S --needed x11-ssh-askpass
```

No menu da entrada, abra **Opções do agente SSH**, marque **Pedir confirmação a cada uso** e salve. Se a chave já estiver no agente, remova-a pelo menu e adicione-a novamente. Na próxima conexão, o agente abrirá uma janela para você autorizar o uso da chave.

O omapass guarda essa opção por entrada. Se duas entradas usam a mesma chave, vale a configuração da entrada que você usou para carregá-la no agente.

Se o SSH mostrar `agent refused operation` e a janela não aparecer, consulte o log com `journalctl --user -u ssh-agent.service -b`. A mensagem `exec(/usr/lib/ssh/ssh-askpass): No such file or directory` indica que falta o programa de confirmação. No Arch, o pacote acima fornece esse arquivo.
