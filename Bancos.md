## Quais bancos aparecem na lista

A tela de bancos mostra:

- os `.kdbx` criados pelo omapass, em `~/.config/omapass/databases/`;
- os `.kdbx` e os diretórios do pass que você escolheu (veja abaixo);
- as contas [Bitwarden](Bitwarden) e [1Password](1Password) adicionadas;
- com a busca automática ligada, os `.kdbx` e password-stores achados no diretório de busca.

A busca automática vem desligada. Para ligar, marque em `Ctrl+O` **Buscar bancos (.kdbx e pass)
automaticamente ao abrir**, use `auto_search = true` no `config.toml` (veja
[Configuração](Configuração)) ou, se a lista estiver vazia, clique em **Ativar busca automática de
bancos**. Ligada, ela procura `.kdbx` e diretórios com `.gpg-id` dentro de `path` (padrão: o
diretório home) e olha sempre o `~/.password-store`, mesmo que `path` aponte para outro lugar.
Com o [`fd`](https://github.com/sharkdp/fd) instalado, a busca fica bem mais rápida.

## Escolhendo um banco que já existe

Na tela de bancos, `Ctrl+N` abre o menu de novo banco, com os tipos em ordem alfabética. As
janelas de criação têm um botão para usar um banco que já existe, pelo seletor de arquivos do
sistema:

- em **KeePassXC**, **Selecionar arquivo .kdbx existente…**, o primeiro botão da janela;
- em **pass**, **Selecionar diretório pass existente…**.

O banco escolhido fica registrado nas configurações do omapass e continua na lista nas próximas
vezes, com ou sem busca automática.

## Tirando um banco da lista

`Ctrl+X` sobre um `.kdbx` na tela de bancos pede confirmação e o tira da lista. O arquivo no disco
não é apagado. Ele também deixa de aparecer pela busca automática; para trazê-lo de volta, escolha
o arquivo de novo com **Selecionar arquivo .kdbx existente…**. Um banco aberto não pode ser tirado
da lista.

Sobre uma conta Bitwarden ou 1Password, `Ctrl+X` sai da conta (veja [Bitwarden](Bitwarden#saindo-da-conta)
e [1Password](1Password#saindo-de-uma-conta)).

O omapass também se registra como programa para arquivos `.kdbx`. Abrir um `.kdbx` pelo
gerenciador de arquivos, ou rodar `omapass arquivo.kdbx`, vai direto para o desbloqueio dele.

## Vários bancos abertos

Dá para deixar mais de um banco desbloqueado ao mesmo tempo. Com um banco aberto, clique no nome
dele no cabeçalho para ver os outros abertos e escolher para qual ir, ou use `Ctrl+Tab`.
`Ctrl+1` a `Ctrl+9` vão direto para o primeiro, o segundo… banco aberto, também da tela de bancos.
**Abrir outro banco…**, no mesmo lugar, volta para a lista para desbloquear mais um.

O travamento funciona assim:

- `Esc`, `q` e o cadeado do cabeçalho travam só o banco que está na tela.
- O auto-lock por inatividade e o bloqueio da tela do sistema travam todos.

Com a [integração com o navegador](Navegador), a extensão procura logins em todos os bancos
abertos que você conectou a ela. Ao atualizar uma senha, ela grava no banco de onde a entrada
veio. Um login novo vai para o banco que está na tela, se ele estiver conectado.
