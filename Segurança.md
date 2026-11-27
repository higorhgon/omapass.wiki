## KeePass

O banco é decifrado dentro do omapass, uma vez, ao abrir. Nenhuma senha, usuário ou URL passa por
argumentos de processo nem por outro programa. Enquanto o banco está aberto, as entradas (senhas
incluídas) ficam na memória do omapass e são descartadas ao travar. Cada alteração regrava o
arquivo por inteiro, de forma atômica (arquivo temporário e troca), na mesma versão do formato. Se
outro programa (o próprio KeePassXC, um cliente de sincronização) trocar o arquivo, o omapass o lê
de novo antes de mexer, em vez de sobrescrever a mudança dele. Arquivos-chave e chaves de hardware
(YubiKey) não são suportados.

## Bitwarden

O omapass fala com o servidor só por HTTPS, com a criptografia dos clientes oficiais:
PBKDF2-SHA256 ou Argon2id conforme a conta, HKDF, AES-256-CBC com HMAC-SHA256 verificado antes de
decifrar e RSA-OAEP para chaves de organização, via Botan.

A senha mestra nunca sai da máquina (ao servidor vai só o hash de login, como nos clientes
oficiais) e não fica guardada: serve para derivar as chaves e é descartada.

A cópia local da conta (`~/.local/share/omapass/bitwarden/`, legível só pelo seu usuário) guarda o
cofre cifrado como o servidor o entrega. O refresh token, que permite voltar a falar com o
servidor, vai cifrado com a chave do usuário; sem a senha mestra, o arquivo não abre nada nem
chega ao servidor. O token de acesso, de curta duração, fica só na memória.

Enquanto o cofre está aberto, os itens (senhas incluídas) ficam na memória do omapass e são
descartados ao travar. Alterações são cifradas no omapass antes de sair.

O arquivo de um [Bitwarden Send](Bitwarden#bitwarden-send) é cifrado no omapass antes do envio. Na
nuvem oficial, o servidor devolve um endereço do Azure para onde mandar o arquivo; o omapass só
aceita `https` em `*.blob.core.windows.net`, na porta 443 e sem usuário embutido, para um servidor
não conseguir desviar o envio para outro lugar.

## 1Password

A senha mestra é digitada no próprio prompt do `op` (que roda com um terminal emprestado do
`script`), a Secret Key vai pela variável de ambiente `OP_SECRET_KEY` e o JSON dos itens (que
carrega a senha) pelo stdin do `op item create`/`op item edit`. Nada disso aparece em argv, que o
próprio `op` avisa ser legível por outros processos; o ambiente de um processo, ao contrário da
linha de comando, só é legível pelo próprio usuário.

O token de sessão fica num `Secret` e só chega ao `op` pela variável de ambiente que o próprio
`op` nomeou ao devolvê-lo. A senha mestra não fica guardada depois de abrir: quando a sessão
expira (30 minutos de inatividade), o omapass tranca e pede a senha de novo, em vez de manter a
senha em memória para renovar sozinho.

Enquanto o cofre está aberto, os itens já abertos (senhas incluídas) ficam na memória do omapass
e são descartados ao travar. Travar o cofre roda `op signout`, o que **também encerra a sessão do
`op` no terminal**.

## Desbloqueio por PIN

Nenhum backend aceita PIN (o Bitwarden e o `op` só conhecem a senha mestra, um `.kdbx` é cifrado
com a dele, e o pass quer a passphrase GPG). Então o que fica guardado é a senha do banco, cifrada
com uma chave derivada do PIN (PBKDF2-SHA256, 600.000 iterações, com salt aleatório) no formato
AES-256-CBC + HMAC-SHA256, no chaveiro do sistema (`secret-tool`, atributos
`service=omapass account=pin:<caminho do banco>`, um por banco).

O contador de tentativas erradas fica no `omapass.conf` sob um resumo SHA-256 do caminho, para o
arquivo não listar onde estão seus bancos. O PIN em si não é guardado, nem um hash dele: o PIN
errado falha na verificação do HMAC.

O limite: um PIN de 4 dígitos são 10.000 combinações, e quem conseguir ler o chaveiro pode
testá-las offline. As 600.000 iterações são a única barreira, e o limite de 5 tentativas é da
interface, não da criptografia. Use 6 dígitos ou mais (ou marque letras e símbolos, que multiplica
isso por milhares sem custo) e deixe o PIN desligado em máquina compartilhada. Nem a senha mestra
nem o PIN passam por argumentos de processo. Mais detalhes em
[Desbloqueio por PIN](Desbloqueio-por-PIN).

## Memória

Senhas e passphrases circulam em um tipo `Secret`, que mantém uma cópia própria e sobrescreve a
memória ao ser destruído. A exceção inevitável é o campo de senha do formulário de edição: um
campo editável precisa do texto em claro enquanto está na tela.

## Capturas de tela

No Windows e no macOS, a janela do omapass e a de confirmação do [agente SSH](Agente-SSH) ficam
fora de capturas e gravações de tela: no Windows 10 2004 ou mais novo elas somem da captura (nas
versões anteriores aparecem como um retângulo preto), e no macOS a janela não é compartilhada com
outros programas. No Linux, a janela aparece normalmente nas capturas.

## Abrindo URLs

**Abrir URL** (`Ctrl+Shift+L`, ou `o` nos detalhes) só abre endereços `http` e `https`. Uma entrada
pode vir de um cofre compartilhado ou de um arquivo importado, e entregar `file://`, `smb://` ou o
esquema de outro programa ao sistema abriria o que estivesse lá. Os outros esquemas são recusados
com um aviso.

## Atualizações

O atualizador do AppImage, do Windows e do macOS só instala um pacote cujo hash confere com o
`SHA256SUMS` da release, e só confia no `SHA256SUMS` se a assinatura Ed25519 dele (`SHA256SUMS.sig`)
for válida para a chave pública embutida no omapass. Sem o arquivo de hashes, sem a assinatura, ou
com uma delas errada, a atualização é cancelada. Assim, quem conseguisse trocar os arquivos de uma
release teria que ter também a chave privada, que fica só nos secrets do repositório. Veja
[Instalação](Instalação#atualizações).

## Clipboard

Ao copiar uma senha, o conteúdo é marcado como sensível pelo mime `x-kde-passwordManagerHint`, que
gerenciadores de clipboard como cliphist, Klipper e GPaste respeitam para não gravar no histórico.
O clipboard é limpo automaticamente após 10 segundos, com contagem regressiva visível na
interface. O mime acompanha a senha tanto pelo clipboard do Qt quanto pelo `wl-copy --sensitive`,
conforme o caminho usado. Gerenciadores que ignoram esse mime (não há garantia de que o
`xfce4-clipman` o respeite, por exemplo) ainda podem guardar a senha no histórico até a limpeza.

O código OTP copiado passa pelo mesmo caminho de uma senha: marcado como sensível e limpo depois de
10 segundos. O segredo do OTP fica no controlador e não vai para a interface; os detalhes da
entrada recebem só o código atual e o tempo restante.

## Ícones dos sites

A busca é ligada por banco e vem desligada, a não ser num `.kdbx` que já tem ícones gravados (veja
[Ícones](Ícones)). Ligada, o omapass consulta cada site que tem uma entrada pelo ícone dele. Só a
origem da URL sai do computador (esquema, host e porta), nunca o caminho, a query ou outro dado da
entrada, e os pedidos não levam cookies. Com a opção do DuckDuckGo marcada, o serviço de ícones do
DuckDuckGo fica sabendo dos sites que não têm ícone próprio.

Os ícones baixados (`~/.cache/omapass/icons`) e os escolhidos à mão para entradas de pass,
Bitwarden e 1Password (`~/.local/share/omapass/icons`) têm nomes em hash, para as pastas não
listarem sites nem entradas. Veja [Ícones](Ícones).

## Histórico de uso

`~/.config/omapass/history` guarda só HMACs (com chave aleatória local em `.history_key`, 0600) e
timestamps de uso, nunca o conteúdo das entradas. Mesmo assim, revela a outro usuário local com
acesso ao arquivo quantas entradas existem e o padrão de uso.

## Travamento

- **Bloqueio manual**: `Esc`, `q` ou o cadeado do cabeçalho travam na hora o banco que está na
  tela, pelo mesmo caminho do auto-lock: o `Vault` é descartado da memória. Com
  [outros bancos abertos](Bancos#vários-bancos-abertos), eles continuam abertos. Na lista, as
  mesmas teclas fecham o omapass.
- **Auto-lock por inatividade**: por padrão, 10 minutos sem uso travam todos os bancos
  desbloqueados. Os `Vault`s (senha/passphrase incluída) são descartados da memória e a interface
  volta para a tela de bancos, pedindo para desbloquear de novo. Ajustável (ou desativável) via
  `lock_minutes` no `config.toml` (veja [Configuração](Configuração)).
- **Fecha ao travar a tela do sistema**: quando a sessão do desktop é bloqueada, o omapass fecha
  por completo (não só trava), para não deixar um banco desbloqueado atrás da tela de bloqueio.
  Ele reage ao sinal `Lock` do logind (GNOME, KDE, qualquer setup com `loginctl lock-session`) e,
  no Hyprland/Omarchy, que não passa pelo logind para travar a tela, consulta
  `omarchy-hyprland-session-locked` a cada 2s. Sem nenhum dos dois, esse fechamento não acontece
  (o auto-lock por inatividade continua funcionando).

## Agente SSH

A chave privada vai para o `ssh-add` pela entrada padrão, nunca por arquivo em disco nem por
argumento de processo. Ao travar o banco ou fechar o omapass, as chaves que ele adicionou saem do
agente. Enquanto estão lá, qualquer programa da sua sessão com acesso ao `SSH_AUTH_SOCK` pode usá-las
(sem ver a chave privada); a confirmação a cada uso e o tempo de vida limitam isso.

As opções de cada chave ficam nas configurações do omapass, sob um resumo SHA-256 do banco e da
chave, para o arquivo não listar quais chaves você tem. Veja [Agente SSH](Agente-SSH).

## Navegador

A [integração com o navegador](Navegador) vem desligada. Ligada, a conversa com a extensão é
cifrada com o `crypto_box` do NaCl (X25519 e XSalsa20-Poly1305), pelo módulo do Botan compatível
com o libsodium, o mesmo que o KeePassXC usa. O socket fica no `$XDG_RUNTIME_DIR`, e só o seu
usuário consegue abri-lo.

Um navegador só recebe logins depois de conectado com um nome que você deu, e cada entrada só vai
para um site depois que você libera. O código TOTP só sai para entradas que aquele navegador já
recebeu.

A chave que identifica um navegador conectado não é secreta: o protocolo da extensão só a
apresenta, sem provar mais nada. Num KeePass ela fica dentro do banco cifrado, como no KeePassXC.
Nos outros backends fica em `~/.local/share/omapass/browser/`, num arquivo legível só pelo seu
usuário, mas sem cifra. Um programa rodando como você pode ler essa chave e, com o banco
desbloqueado, pedir como se fosse o navegador os logins já liberados para um site. Os que ainda
não foram liberados continuam pedindo confirmação.
