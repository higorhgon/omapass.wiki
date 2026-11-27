## Requisitos

- Qt 6: `qt6-base`, `qt6-declarative`
- `xdg-desktop-portal` e um backend de portal (para o modo claro/escuro e o tamanho de texto do desktop)
- Linux, em Wayland ou X11. A cópia de senhas usa o clipboard do próprio Qt, sem depender de programa externo.
- `wl-clipboard` (`wl-copy`) é opcional e só é usado em sessões Wayland, onde melhora a limpeza automática do clipboard. A limpeza acontece 10 segundos depois da cópia, quando o foco já está na janela em que você colou, e o `wl-copy --clear` solta a seleção pelo `wlr-data-control`, que não exige foco. Sem ele, a limpeza depende do compositor aceitar a escrita do Qt nesse momento. Em X11 não é usado.
- Para o [desbloqueio por PIN](Desbloqueio-por-PIN) (opcional, em qualquer banco): `secret-tool`, do `libsecret`, e um chaveiro do sistema destravado. O Omarchy já traz os dois. Sem isso, a opção de PIN não aparece.
- Botan 3 (`botan` no Arch/Omarchy) ou Botan 2.19+ (`libbotan-2-dev` no Ubuntu 24.04 LTS, que ainda não tem o 3), usado na criptografia dos bancos KeePass e das contas Bitwarden
- ZLIB (`zlib` / `zlib1g-dev`), para a compressão dos bancos `.kdbx`

A [busca automática de bancos](Bancos), quando ligada, usa o [`fd`](https://github.com/sharkdp/fd)
se estiver instalado (bem mais rápido num diretório home inteiro) e, sem ele, uma varredura própria.

### O que cada backend precisa

**KeePass/KeePassXC**: nada além do omapass. Ele lê e grava `.kdbx` sozinho; veja [KeePass](KeePass) para os formatos suportados.

**pass**:

- [`pass`](https://www.passwordstore.org/) instalado
- `gpg`/`gpg-agent`, com pelo menos uma chave secreta já criada (veja [Configurando o pass](pass#configurando-o-pass))
- `gpg-agent` configurado para aceitar a senha via loopback (`allow-loopback-pinentry`). O omapass decifra as entradas passando a passphrase pelo stdin do `gpg`, sem abrir um pinentry a cada acesso

**Bitwarden**: nada além do omapass. Ele fala direto com a API do servidor pelo
módulo de rede do Qt (que já vem no `qt6-base`); o `bitwarden-cli` não é mais necessário.

**1Password**:

- [`1password-cli`](https://developer.1password.com/docs/cli/) (o comando `op`) no PATH. No Arch/Omarchy: `sudo pacman -S 1password-cli`. Sem ele, a opção 1Password não aparece no menu de novo banco.
- Uma conta em que você possa usar a senha mestra e a Secret Key (as contas que entram só por SSO não têm senha mestra, e o `op` não as adiciona desse jeito).
- `script`, do `util-linux` (presente em qualquer instalação). O `op` só pergunta o código de verificação em duas etapas quando está falando com um terminal, então o omapass empresta um a ele. Sem o `script`, contas sem duas etapas continuam abrindo normalmente.

**Agente SSH** (opcional): as ferramentas do OpenSSH (`ssh-agent`, `ssh-add` e `ssh-keygen`). No
Arch, o `PKGBUILD` também gera o pacote opcional `omapass-ssh-askpass-git`, que registra o omapass
como janela de confirmação do OpenSSH. Veja [Agente SSH](Agente-SSH).

### Conferindo o que foi encontrado

`omapass --doctor` lista o que foi encontrado no sistema e para que serve cada coisa. É o
primeiro lugar a olhar quando um backend não aparece.

## Compilando

```bash
git clone https://github.com/higorhgon/omapass.git
cd omapass
make
```

O binário fica em `build/omapass`. Os testes rodam com `make test`.

Para instalar no sistema (padrão `PREFIX=/usr/local`):

```bash
sudo make install
```

ou para instalar em `~/.local`:

```bash
make install PREFIX="$HOME/.local"
```

### No Ubuntu

O omapass compila no Ubuntu 24.04 LTS com:

```bash
sudo apt install build-essential cmake pkg-config qmake6 qt6-base-dev \
  qt6-declarative-dev qt6-tools-dev qml6-module-qtquick \
  qml6-module-qtquick-controls qml6-module-qtquick-templates \
  qml6-module-qtquick-window qml6-module-qtquick-dialogs qml6-module-qtquick-layouts \
  qml6-module-qtquick-shapes \
  qml6-module-qtqml-workerscript qml6-module-qttest \
  libgl-dev libbotan-2-dev zlib1g-dev libminizip-dev libpcsclite-dev \
  libusb-1.0-0-dev libreadline-dev libxkbcommon-dev
```

Daí em diante é igual ao Arch: `./bin/build` e `sudo make install`. Testado num container
`ubuntu:24.04` (Qt 6.4.2, Botan 2.19.3), com os testes passando. O CI compila nas duas
distribuições a cada mudança.

## AppImage

`make appimage` gera um arquivo único em `dist/omapass-<versão>-x86_64.AppImage`, com Qt,
os módulos QML e as listas de palavras dentro:

```bash
make appimage          # compila num container Ubuntu 24.04 (docker ou podman)
bin/appimage --native  # compila nesta máquina, para experimentar
```

O build roda dentro de um container Ubuntu LTS de propósito: um AppImage só roda onde a
glibc for pelo menos tão nova quanto a da máquina que o gerou, então um feito no Arch só
rodaria em sistemas igualmente recentes. `bin/appimage --native` serve para testar
localmente, e avisa disso.

Os CLIs dos backends não vão dentro: `op`, `gpg` e `pass` continuam sendo os do
sistema, porque são eles que guardam as suas contas e chaves. `./omapass-*.AppImage --doctor`
mostra o que foi encontrado na máquina em que ele estiver rodando.

## Windows (x64)

O mesmo código compila para Windows com o MinGW do MSYS2 (UCRT64): Qt 6, Botan 3 e zlib. O
workflow `windows.yml` faz isso a cada PR e gera dois arquivos:

- `omapass-<versão>-windows-x64-setup.exe`: o instalador. Pergunta a pasta (por padrão
  `Arquivos de Programas\omapass`; dá para instalar só para o seu usuário, sem administrador) e
  oferece os atalhos no menu Iniciar e na área de trabalho, cada um podendo ser desmarcado.
  Tem desinstalador e abre em português quando o Windows está em português.
- `omapass-<versão>-windows-x64.zip`: a versão portátil. É só descompactar e abrir
  `omapass.exe`, sem instalar nada.

Os dois trazem o executável, as DLLs do Qt/Botan/runtime, os módulos QML e as listas de palavras.
Não existe um `.exe` único com tudo dentro, como o AppImage. Isso exigiria um Qt compilado
estaticamente, e a alternativa (um executável que se extrai numa pasta temporária ao abrir)
demora mais para iniciar e costuma ser barrada por antivírus. Por isso o instalador.

Para compilar à mão, num shell UCRT64 do MSYS2 com
`mingw-w64-ucrt-x86_64-{gcc,make,pkgconf,qt6-base,qt6-declarative,qt6-tools,libbotan,zlib}`:

```bash
mkdir build && cd build
qmake6 ../omapass.pro
mingw32-make release
```

No Windows funcionam os bancos KeePass (`.kdbx`) e as contas Bitwarden, que o omapass trata
sozinho. O que depende de programas do Linux fica de fora: o `pass` e o `gpg`
(se estiverem no PATH, funcionam), o PIN (`secret-tool`), a trava de sessão do desktop, a
integração com o navegador e o agente SSH. O
claro/escuro e o idioma vêm do Windows (o `config.toml` ainda manda); a escala do texto do
desktop não é lida. A configuração fica em
`%USERPROFILE%\.config\omapass`.

## macOS (Intel)

Baixe `omapass-<versão>-macos-x64.dmg` na [release](https://github.com/higorhgon/omapass/releases), abra a imagem e arraste
**Omapass.app** para **Aplicativos**. O pacote inclui Qt, Botan e as listas de
palavras. O app recebe assinatura ad hoc e é distribuído sem notarização da Apple.

## Empacotando para o Arch

`packaging/PKGBUILD` monta dois pacotes a partir do HEAD do repositório
(`makepkg -si` dentro dele): `omapass-git` e o opcional `omapass-ssh-askpass-git`.
Quando houver versões marcadas, ele vira um `omapass` comum com tarball e `pkgver` fixo.

## Atualizações

No AppImage (Linux), no Windows e no macOS, o omapass procura versões novas nas releases do GitHub
logo depois de abrir. Quando encontra uma, mostra uma barra discreta no topo da janela com o botão
**Atualizar agora**. Você também pode checar a qualquer hora em `Ctrl+O`, na seção **Atualizações**.

Antes de instalar, o omapass baixa o arquivo `SHA256SUMS` da release e a assinatura dele
(`SHA256SUMS.sig`), confere a assinatura com a chave embutida no omapass e só então confere o hash
do pacote. Se a release não tiver os dois arquivos, ele avisa e manda baixar pela página de
releases. Se a assinatura ou o hash não bater, ele apaga o arquivo baixado e cancela. Veja
[Segurança](Segurança#atualizações).

O que acontece em cada sistema ao clicar em **Atualizar agora**:

- **Linux (AppImage)**: baixa o novo `.AppImage` na mesma pasta, troca pelo arquivo atual, abre a
  versão nova e fecha a antiga. Se a pasta for somente leitura, ele avisa que não tem permissão.
- **Windows**: baixa o instalador `-setup.exe` na pasta temporária, abre o instalador e fecha o
  omapass para os arquivos poderem ser substituídos.
- **macOS**: baixa o `.dmg` em `Downloads` e abre a imagem no Finder para você arrastar o
  **Omapass.app** para **Aplicativos**.

No Arch Linux e em outras instalações via pacote da distribuição, o atualizador fica oculto e não
faz consultas na rede, porque quem cuida das atualizações é o gerenciador de pacotes.
