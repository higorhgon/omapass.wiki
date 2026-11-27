Um password-store aparece na lista como `[pass]` quando foi criado pelo omapass, quando você o
escolheu com **Selecionar diretório pass existente…** ou quando a busca automática, que vem
desligada, acha um diretório com `.gpg-id` no diretório de busca. Com a busca ligada, o
`~/.password-store` convencional é sempre verificado. Dá para ter vários password-stores em locais
diferentes; veja [Bancos](Bancos).

Ao abrir, o omapass pede a passphrase GPG, guarda só durante a sessão e decifra as entradas com
ela. Os requisitos estão em [Instalação](Instalação#o-que-cada-backend-precisa).

## Criando um password-store pela interface

Na tela de bancos, `Ctrl+N` → **pass** pede o diretório de destino (com autocomplete dos nomes de
pasta existentes) e uma chave GPG dentre as já presentes no seu chaveiro. O omapass não gera
chaves GPG; o passo 1 abaixo mostra como criar uma.

Os grupos são os diretórios do password-store. Um grupo novo se cria pelo **+** do
[menu lateral](Menu-lateral), e uma entrada sem grupo fica na raiz do password-store.

## Configurando o pass

Se preferir configurar por fora da interface (ou ainda não tiver uma chave GPG):

**1. Gere uma chave GPG**, caso ainda não tenha uma:

```bash
gpg --full-generate-key
```

Siga os prompts (tipo e tamanho da chave, validade, nome, e-mail e senha). Para conferir as chaves disponíveis depois:

```bash
gpg --list-secret-keys --keyid-format long
```

**2. Inicialize um password-store** com essa chave:

```bash
pass init <SEU-GPG-KEY-ID>
```

Isso cria o store em `~/.password-store`. Para criar em outro lugar, defina `PASSWORD_STORE_DIR` antes de rodar o comando:

```bash
PASSWORD_STORE_DIR=/caminho/personalizado pass init <SEU-GPG-KEY-ID>
```

**3. Permita que o gpg-agent aceite a senha via loopback**, para o omapass poder decifrar entradas com a passphrase que já pediu uma vez:

```bash
echo "allow-loopback-pinentry" >> ~/.gnupg/gpg-agent.conf
gpg-connect-agent reloadagent /bye
```

## Entradas

No pass, o formulário de adicionar/editar do omapass tem só Título, Senha e OTP, porque o formato
do pass é bem menos estruturado que o do KeePassXC. Campos como usuário/URL/notas de uma entrada
existente são preservados ao editá-la, mesmo sem aparecer no formulário.

Uma entrada pode ter mais de uma linha `url:`: a primeira é a URL dela e as outras são
[URLs adicionais](URLs-adicionais), gravadas logo depois da primeira.

O OTP é a linha `otpauth://` do [pass-otp](https://github.com/tadfisher/pass-otp): o omapass lê a
primeira que encontrar e grava depois da linha `url:`. Veja [TOTP](TOTP).

Ícones escolhidos à mão ficam só neste computador, porque o pass não tem onde guardá-los; veja
[Ícones](Ícones).

Na lista, a busca olha só tipo, nome e grupo: login e URL exigiriam abrir cada entrada.

Mensagens de erro que vêm direto do `pass` ou do `gpg` aparecem no idioma dessas ferramentas, não
no do omapass.

## Migrando um banco KeePassXC para o pass

```bash
omapass --kdbx2pass banco.kdbx KEYID1 [KEYID2...]
```

Roda no terminal, sem abrir janela. Inicializa (ou reaponta) o password-store
padrão para os `KEYID`s informados e importa cada entrada do `.kdbx`, pedindo a
senha mestra uma única vez. Username/URL/Notas viram metadados nas linhas
seguintes à senha, no formato convencional do pass. As URLs adicionais viram linhas `url:` a
mais, e o OTP vira a linha `otpauth://` do pass-otp. Nada é gravado em disco em texto puro durante
o processo.
