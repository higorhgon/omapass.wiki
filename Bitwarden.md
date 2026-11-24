O omapass fala direto com a API do Bitwarden, com a mesma criptografia dos clientes
oficiais e sem CLI. Funciona com bitwarden.com, com a nuvem europeia (bitwarden.eu) e com
servidores próprios (Vaultwarden ou Bitwarden self-hosted). Dá para ter várias contas ao
mesmo tempo, inclusive em servidores diferentes.

## Adicionando a conta

`Ctrl+A` → **Bitwarden** → servidor, e-mail e senha mestra. O servidor vem preenchido com o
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

A sincronização com o servidor roda logo em seguida, em segundo plano; o rodapé indica enquanto
isso acontece, e alterações esperam terminar. Se a sessão tiver sido encerrada no servidor (pelo
cofre web, ou com a troca da senha mestra), a sincronização avisa, e abrir a conta de novo leva
ao login com o e-mail e o servidor preenchidos.

## Pastas e itens

Uma pasta `Trabalho/Email` é o grupo `Trabalho/Email`. Aparecem itens do tipo login e chave SSH;
cartões, identidades e notas seguras ficam de fora.

Numa chave SSH, copiar a senha copia a chave privada, já pronta (quebras de linha LF e newline
final) para gravar num arquivo. As chaves SSH também podem ir direto para o agente; veja
[Agente SSH](Agente-SSH). Itens com o mesmo nome na mesma pasta ganham o começo do id entre
colchetes (`Email [1a2b3c4d]`) para se distinguirem.

## Editando e excluindo

O formulário mexe em nome, pasta, usuário, senha, OTP, URL, [URLs adicionais](URLs-adicionais) e
notas; campos personalizados, passkeys e anexos do item ficam como estavam. O OTP é o campo TOTP
do login; veja [TOTP](TOTP). Trocar a senha guarda a anterior no histórico de senhas do item, como
os clientes oficiais fazem.

Excluir manda o item para a lixeira do Bitwarden (recuperável pelo cofre web por 30 dias).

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
