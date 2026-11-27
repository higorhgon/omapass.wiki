O omapass fala direto com a API do Bitwarden, com a mesma criptografia dos clientes
oficiais e sem CLI. Funciona com bitwarden.com, com a nuvem europeia (bitwarden.eu) e com
servidores próprios (Vaultwarden ou Bitwarden self-hosted). Dá para ter várias contas ao
mesmo tempo, inclusive em servidores diferentes.

## Adicionando a conta

`Ctrl+N` → **Bitwarden** → servidor, e-mail e senha mestra. O servidor vem preenchido com o
último usado (`bitwarden.com` da primeira vez); para um Vaultwarden, troque pelo endereço dele
(`https://vault.exemplo.com`, ou só `vault.exemplo.com`, que o `https://` é suposto).

Se a conta usa verificação em duas etapas, o omapass pede o código em seguida. Com vários
métodos cadastrados, ele pergunta antes qual usar: aplicativo autenticador, e-mail ou YubiKey
OTP. Duo e passkeys não são suportados. Num dispositivo novo, o Bitwarden manda um código por
e-mail, que é pedido do mesmo jeito. Um código errado pode ser digitado de novo, sem repetir a
senha.

## Abrindo

A conta aparece na lista com o e-mail (e o servidor, quando não é o bitwarden.com); abrir pede
só a senha mestra. O omapass decifra a cópia local que ele mesmo guarda, sem tocar na rede,
então a lista aparece em uma fração de segundo e funciona sem internet.

## Sincronização

A sincronização com o servidor roda logo depois de abrir, em segundo plano; o rodapé indica enquanto
isso acontece, e alterações esperam terminar. Depois, o omapass fica conectado ao servidor e recebe
na hora o que muda por outro cliente (o app do celular, o cofre web, outra máquina), sem precisar
abrir de novo. `Ctrl+R` sincroniza na mão.

Se a sessão tiver sido encerrada no servidor (pelo cofre web, ou com a troca da senha mestra), a
sincronização avisa, e abrir a conta de novo leva ao login com o e-mail e o servidor preenchidos.

## Itens

Aparecem logins, chaves SSH, notas seguras, cartões e identidades; a coluna Tipo diz qual é cada
um. Logins com código de verificação em duas etapas ganham a marca **OTP** ao lado do nome (veja
[TOTP](TOTP)).

Uma pasta `Trabalho/Email` é o grupo `Trabalho/Email`. Numa conta que faz parte de uma
organização, a coluna Grupo dá lugar a **Coleções**, com as coleções de cada item; numa conta
pessoal, a coluna continua sendo Grupo. Pastas, coleções, a lixeira e os Sends também estão no
[menu lateral](Menu-lateral) (`Ctrl+S`).

Numa chave SSH, copiar a senha copia a chave privada, já pronta (quebras de linha LF e newline
final) para gravar num arquivo. As chaves SSH também podem ir direto para o agente; veja
[Agente SSH](Agente-SSH). Itens com o mesmo nome na mesma pasta ganham o começo do id entre
colchetes (`Email [1a2b3c4d]`) para se distinguirem.

Nos detalhes (`Tab`), cada tipo mostra os próprios campos: o número, a validade e o código de um
cartão; nome, documentos, contato e endereço de uma identidade; o texto de uma nota.

## Adicionando e editando

`Ctrl+N` deixa escolher o tipo: senha (login), SSH, nota segura, cartão ou identidade. O formulário
mostra os campos de cada tipo:

- **login**: nome, pasta, usuário, senha, OTP, URL, [URLs adicionais](URLs-adicionais) e notas;
- **nota segura**: nome, pasta e o texto;
- **cartão**: nome do titular, bandeira, número, mês e ano de validade e código de segurança;
- **identidade**: tratamento, nome, sobrenome, empresa, e-mail, telefone, endereço, CPF/SSN,
  passaporte e CNH.

Em todos, **Campos personalizados** lista os campos extras do item, que dá para editar, apagar ou
acrescentar (**+ Adicionar campo**), marcando **Oculto** para os que guardam segredo. O OTP é o
campo TOTP do login; veja [TOTP](TOTP). Trocar a senha guarda a anterior no histórico de senhas do
item, como os clientes oficiais fazem. Passkeys e anexos ficam como estavam.

A pasta tem que existir; uma nova se cria pelo **+** do [menu lateral](Menu-lateral). Em branco, o
item fica sem pasta. Numa conta com organização, o formulário mostra as coleções para marcar. Um
item novo com coleções marcadas é criado na organização delas, e só dá para marcar coleções de uma
mesma organização.

Num item de organização em que você não tem permissão para ver a senha, a senha não pode ser
copiada, e os campos ocultos aparecem como **Oculto (sem permissão)**.

## Lixeira

Excluir manda o item para a lixeira do Bitwarden, que o apaga de vez depois de 30 dias. A lixeira
aparece no [menu lateral](Menu-lateral):
lá, o menu de ações de um item tem **Restaurar da lixeira** e **Excluir permanentemente**, que pede
confirmação e não pode ser desfeito.

## Bitwarden Send

`Ctrl+Shift+S` (ou o ícone de envio no topo) cria um Send: um texto ou um arquivo que vai para outra
pessoa por um link. Escolha **Texto** ou **Arquivo** e dê um nome. Ao criar, o link vai para a área de
transferência. As opções:

- **Ocultar texto por padrão ao abrir o link**, para um texto;
- **Excluir automaticamente em** 1 hora, 1 dia, 7 dias (o padrão) ou 30 dias;
- **Máximo de acessos**, **Senha de proteção** e **Notas privadas** (visíveis só para você),
  todos opcionais;
- **Ocultar meu e-mail dos destinatários**.

Os Sends da conta ficam em **Sends**, no [menu lateral](Menu-lateral). O menu de ações de um deles
tem **Copiar link do Send** e a exclusão, que pede confirmação e faz o link parar de funcionar.

## Saindo da conta

`Ctrl+X` sobre a conta na tela de bancos apaga a cópia local (e, com ela, o acesso ao servidor),
tira a conta da lista e apaga o PIN guardado, se houver.

## Servidor próprio com certificado interno

O login nunca vai em `http://`. Se o certificado do servidor não vem de uma autoridade pública
(um certificado autoassinado ou de uma CA interna), o login avisa que ele não é confiável. Há
dois jeitos de resolver:

- Instalar a CA no chaveiro do sistema. No Arch/Omarchy, `sudo trust anchor --store ca.crt`; no
  Ubuntu, copie para `/usr/local/share/ca-certificates/` e rode `sudo update-ca-certificates`.
- Apontar o omapass para ela com `OMAPASS_CA_CERTS` no ambiente em que ele é aberto. No Hyprland,
  por exemplo, em `~/.config/hypr/hyprland.conf`:

  ```
  env = OMAPASS_CA_CERTS,/caminho/para/ca.crt
  ```

## Vindo de uma versão que usava o `bw`

A conta continua na lista, mas pede login uma vez, porque o omapass não lê mais os dados do
`bw`. O PIN de uma conta do bitwarden.com continua valendo.

Como a senha mestra, a cópia local e os tokens são tratados está em [Segurança](Segurança#bitwarden).
