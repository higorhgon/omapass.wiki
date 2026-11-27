Com um banco aberto, `Ctrl+S` mostra ou oculta o menu lateral, à esquerda da lista. Ele vem fechado.
Com ele aberto, `h` ou `←` na lista levam o teclado para ele; as teclas estão em
[Atalhos](Atalhos#no-menu-lateral).

## O que aparece

- **Todos os itens**: a lista inteira, como sem o menu.
- **GRUPOS**: a árvore de grupos do banco, com quantas entradas cada um tem. Um grupo com subgrupos
  abre e fecha. Escolher um grupo mostra só as entradas dele.

No [Bitwarden](Bitwarden), aparecem também:

- **Lixeira**: os itens excluídos, que dá para restaurar ou excluir de vez (veja
  [Bitwarden](Bitwarden#lixeira));
- **Sends**: os [Bitwarden Sends](Bitwarden#bitwarden-send) da conta;
- **COLEÇÕES**: as coleções das organizações de que a conta faz parte, em árvore, como os grupos.

## Criando um grupo

O botão **+** no pé do menu abre **Novo grupo**. O nome pode ter `/` para criar um subgrupo
(`Trabalho/Infra`). Funciona no [KeePass](KeePass), no [pass](pass), onde o grupo é um diretório,
e no [Bitwarden](Bitwarden), onde ele é uma pasta. No [1Password](1Password), os grupos de primeiro
nível são os cofres, e o omapass não cria cofres.

No Bitwarden, com uma organização, o mesmo botão oferece também **Nova coleção**, que pede a
organização e o nome.

O formulário da entrada só aceita um grupo que já existe. Um nome que não está na lista é recusado
com o aviso de criar o grupo pelo **+**. Deixar o grupo em branco é permitido: a entrada fica na
raiz do banco, fora de qualquer grupo (o campo mostra **Sem grupo (raiz)**). No 1Password, onde
todo item precisa de um cofre, o primeiro já vem escolhido.

## Excluindo um grupo ou uma coleção

Sobre um grupo ou uma coleção do menu, `Ctrl+X`, `Delete` ou o botão direito → **Excluir** pedem
confirmação e excluem. Só dá para excluir o que está vazio: com entradas ou com subgrupos (ou
subcoleções), o omapass diz o que falta tirar antes.

Uma coleção excluída no Bitwarden some para a organização inteira, e isso não pode ser desfeito.
Se houver duas coleções com o mesmo nome, exclua pelo cofre web.
