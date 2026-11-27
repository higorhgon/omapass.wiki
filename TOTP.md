O omapass gera os códigos de verificação em duas etapas (TOTP, RFC 6238) das entradas que
guardam o segredo, nos quatro backends.

## Copiando o código

Na lista, uma entrada com OTP ganha a marca **OTP** ao lado do nome. Isso vale para o KeePass, o
Bitwarden e o 1Password; no pass, a marca exigiria decifrar cada entrada, então não aparece.

Na lista, `Ctrl+T` (a mesma tecla do KeePassXC) ou **Copiar código OTP** no menu de ações copia o
código atual. Ele passa pelo clipboard como uma senha: marcado como sensível e limpo depois de 10
segundos.

Nos detalhes da entrada (`Tab`), o campo **Código OTP** mostra o código e os segundos que faltam
para ele mudar, com uma barra que fica na cor de aviso nos últimos 5 segundos (um código copiado
nessa hora pode chegar vencido). `Enter` nesse campo copia o código.

Se a entrada não tem OTP, o omapass avisa. Se tem um valor que ele não consegue ler, o campo não
aparece nos detalhes, e copiar diz o motivo.

## Cadastrando ou trocando o segredo

O formulário de adicionar/editar tem o campo **OTP (segredo ou URI otpauth://)**, em todos os
backends, inclusive no pass. Ele aceita:

- o segredo em base32 que o site mostra ao configurar a verificação em duas etapas (espaços,
  hífens e letras minúsculas são ignorados, porque os sites costumam mostrar o segredo em grupos);
- a URI `otpauth://totp/…` que está por trás do QR code;
- `steam://SEGREDO`, a forma que o Bitwarden usa para códigos do Steam Guard (5 caracteres).

Ao salvar:

- Se o campo não foi tocado, o valor volta exatamente como estava, no formato do backend.
- Se foi alterado, o omapass confere o valor e grava como URI `otpauth://`, com o título da entrada
  como nome da conta. Um valor inválido mostra o erro e a entrada não é salva.
- Apagar o campo remove o OTP da entrada.

Só códigos por tempo (TOTP) são suportados; códigos por contador (HOTP) são recusados. Os
algoritmos aceitos são SHA1, SHA256 e SHA512, com o número de dígitos e o período que a URI
indicar (padrão: 6 dígitos a cada 30 segundos).

## Onde cada backend guarda

| Backend | Onde fica |
|---|---|
| [KeePass](KeePass) | atributo `otp`, protegido, como o KeePassXC grava. O omapass também lê o par antigo do KeePass 2 (`TOTP Seed` e `TOTP Settings`); se o OTP não for alterado, o par fica como está, e se for, é trocado pelo atributo `otp` |
| [pass](pass) | a primeira linha `otpauth://` da entrada, no formato do [pass-otp](https://github.com/tadfisher/pass-otp), gravada depois da linha `url:` |
| [Bitwarden](Bitwarden) | campo TOTP do login, gravado como foi digitado (o Bitwarden lê URI, segredo solto e `steam://`) |
| [1Password](1Password) | o primeiro campo do tipo OTP do item, mantendo id, seção e rótulo |

A migração de um `.kdbx` para o pass (`omapass --kdbx2pass`) também leva o OTP.
