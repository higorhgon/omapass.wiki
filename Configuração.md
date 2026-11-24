`Ctrl+O` abre as configurações, de qualquer tela. O modal tem as seções Geral, Bloqueio, Ícones,
Navegador, SSH, Gerador de senhas e, no AppImage, Windows e macOS, Atualizações. O omapass aplica
as mudanças sem precisar reiniciar. Tema e idioma ficam só no `config.toml`, porque são lidos uma
vez, na abertura.

Ao gravar, só os valores dessas opções mudam no arquivo; comentários, ordem das linhas e chaves
que o omapass não conhece ficam como estavam.

O botão **Escolher…** ao lado do diretório (ou `Ctrl+D`) abre o seletor de pastas do sistema,
pelo xdg-desktop-portal; o campo continua aceitando um caminho digitado. O botão ao lado da lista
de palavras (ou `Ctrl+F`) escolhe um arquivo seu. O arquivo é copiado para
`~/.config/omapass/wordlists/` e o caminho da cópia é gravado, assim a lista continua valendo se
você mover ou apagar o original. Listas com menos de 1.296 palavras (o mínimo para a frase ter
força) são recusadas na hora, com o número de palavras na mensagem.

As seções Ícones, Navegador e SSH estão explicadas em [Ícones](Ícones), [Navegador](Navegador) e
[Agente SSH](Agente-SSH).

## Arquivos

Em `~/.config/omapass/`:

- `config.toml`: as opções que você edita (veja abaixo)
- `omapass.conf`: o que o omapass guarda sozinho, como os bancos escolhidos pela interface, as
  opções de cada chave SSH, a escolha de ícones dos bancos que não são KeePass e o contador de
  tentativas do PIN
- `history` e `.history_key`: o histórico de uso que ordena a lista (veja [Segurança](Segurança#histórico-de-uso))
- `themes/*.toml`: sobreposições de cores
- `wordlists/*`: listas de palavras trazidas pelo modal de configurações

> **Vindo do fpass:** se `~/.config/omapass` não existir e `~/.config/fpass`
> existir, o omapass continua usando o diretório antigo: histórico, temas e
> bancos criados pela interface seguem funcionando sem nenhum passo manual.
> Para adotar o nome novo, basta `mv ~/.config/fpass ~/.config/omapass`.

## config.toml

```toml
[general]
auto_search = false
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

`auto_search` liga a busca automática de bancos ao abrir o omapass. Vem desligada; sem ela, a lista
mostra só os bancos criados ou escolhidos pela interface e as contas. Veja [Bancos](Bancos).

`path` define onde a busca automática procura tanto arquivos `.kdbx` quanto password-stores do
pass (diretórios com `.gpg-id`). O padrão é o diretório home. Com a busca ligada, o
`~/.password-store` convencional é sempre verificado, mesmo que `path` aponte para outro lugar.

`language` controla o idioma da interface, em ordem de prioridade: (1) valor explícito no
config.toml (`"pt-BR"`/`"en"`); (2) com `"auto"` ou sem a chave, o `$LANG`/`$LC_ALL` do sistema;
(3) se nada foi configurado nem detectado, inglês. Só o texto gerado pelo próprio omapass é
traduzido; mensagens de erro que vêm direto do `pass` ou do `gpg` continuam no idioma dessas
ferramentas.

`recency` ordena a lista pelo uso (frequência e recência), a partir do histórico local.

`lock_minutes` define, em minutos, quanto tempo de inatividade até os bancos desbloqueados serem
travados (a interface volta para a tela de bancos, pedindo a senha de novo). Sem a chave, o padrão
é 10. `lock_minutes = false` desativa o auto-lock, e os bancos ficam desbloqueados enquanto o
omapass estiver aberto.

`wordlist` escolhe a lista de palavras do gerador; veja [Gerador de senhas](Gerador-de-senhas#listas-de-palavras).

`[icons]` é o padrão dos bancos que não têm escolha própria: `download` busca os ícones dos sites e
`duckduckgo` pergunta ao DuckDuckGo pelos sites sem ícone. Os dois vêm desligados. Cada banco pode
ter a própria escolha; veja [Ícones](Ícones).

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

## SSH

A seção SSH do modal liga o `ssh-agent` da sessão e o omapass como janela de confirmação
(`SSH_ASKPASS`). O passo a passo, os arquivos que cada opção grava e o que fazer quando algo não
funciona estão em [Agente SSH](Agente-SSH).

## Atualizações

Nos pacotes independentes (AppImage, Windows e macOS), a seção **Atualizações** mostra a versão
atual, permite checar se saiu versão nova e inicia a atualização. No Arch Linux, essa seção não
aparece. Veja [Atualizações](Instalação#atualizações).
