O omapass conversa com o 1Password pelo `op`, e a lista de bancos é montada a partir do
que `op account list` mostra, sem cópia à parte. Todas as contas do `op` aparecem, e uma
conta adicionada (ou removida) pelo terminal aparece (ou some) sozinha. Os requisitos estão em
[Instalação](Instalação#o-que-cada-backend-precisa).

## Adicionando uma conta

`Ctrl+N` → **1Password** → endereço (vem preenchido com `my.1password.com`, o padrão do
1Password), e-mail, Secret Key, senha mestra e, se quiser, um apelido. A opção só aparece com o
`op` instalado.

Se a conta usa verificação em duas etapas, o omapass pede o código em seguida, tanto ao adicionar
a conta quanto ao abri-la depois, já que o 1Password pede o código a cada nova sessão.

O apelido é o `--shorthand` do `op` e é como a conta aparece na lista. Deixando em branco, o
omapass usa a parte do e-mail antes do @ (com um número no fim, se já houver outra conta com esse
nome). Isso porque o `op`, sozinho, nomearia a conta a partir do endereço (`my`), o que não diz de
quem ela é. Contas adicionadas pelo terminal sem apelido aparecem pelo e-mail.

## Abrindo

Abrir faz `op signin` e lista cofres e itens. A sessão do `op` expira depois de 30 minutos sem
uso; quando isso acontece, o omapass avisa e volta a pedir a senha mestra. Ele não guarda a senha
depois de abrir.

Cada comando do `op` é rápido (é um binário Go, com um daemon que guarda os itens cifrados em
memória), mas cada um fala com o servidor. Por isso a listagem é carregada ao abrir e as senhas
são buscadas na primeira vez que aparecem, ficando em memória enquanto o cofre está aberto. Tudo
isso roda em segundo plano, sem travar a janela.

## Cofres e etiquetas

Cofres viram grupos e as etiquetas aninham abaixo deles: um item no cofre `Pessoal` com a
etiqueta `Trabalho/Email` aparece em `Pessoal/Trabalho/Email`.

Um item com várias etiquetas aparece pela primeira em ordem alfabética; mover a entrada troca só
essa etiqueta, e as outras ficam como estavam. Renomear ou apagar um grupo de primeiro nível mexe
no cofre (`op vault edit`/`op vault delete`); nos demais níveis, mexe nas etiquetas dos itens
daquele cofre.

No formulário, todo item precisa de um cofre, então o primeiro já vem escolhido no campo de grupo.
O omapass não cria cofres: o **+** do [menu lateral](Menu-lateral) não serve no 1Password.

## Itens

Só logins e senhas aparecem. Cartões, identidades, notas seguras e chaves SSH ficam de fora,
porque o formulário do omapass não tem os campos deles e não daria conta de reescrevê-los. Por
isso as chaves SSH do 1Password também não vão para o [agente SSH](Agente-SSH) do omapass (o
1Password tem o próprio). Itens com o mesmo título no mesmo grupo ganham o começo do id entre
colchetes (`Netflix [1a2b3c4d]`).

O formulário mexe em título, etiqueta, usuário, senha, OTP, URL principal,
[URLs adicionais](URLs-adicionais) e notas; seções e campos personalizados ficam como estavam. O
OTP é o primeiro campo do tipo OTP do item, que mantém id, seção e rótulo ao ser trocado; veja
[TOTP](TOTP).

Entradas com passkey são somente-leitura no omapass: o `op` não sabe reescrever uma passkey a
partir de um template, e editar a destruiria. Use o aplicativo do 1Password para essas.

Excluir manda o item para "Excluídos recentemente" (recuperável pelos aplicativos do 1Password por
30 dias).

## Saindo de uma conta

`Ctrl+X` sobre a conta na tela de bancos apaga os dados dela deste computador e, com isso, a tira
da lista. O comando que faz isso depende de haver uma sessão aberta (`op signout --forget` quando
há, `op account forget` quando não), então o omapass tenta os dois e só diz que desconectou depois
de conferir que o `op` parou de listar a conta. As outras contas continuam onde estavam.

Travar o cofre roda `op signout`, o que **também encerra a sessão do `op` no terminal**. Como a
senha mestra, a Secret Key e o token de sessão são passados ao `op` está em
[Segurança](Segurança#1password).
