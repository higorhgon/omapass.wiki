A coluna de nome da lista pode mostrar um ícone à esquerda de cada entrada. Ele vem de dois
lugares: um ícone escolhido à mão para a entrada ou o ícone do site da URL dela. Quando há os dois,
o escolhido à mão vale.

## Ícones dos sites

A escolha de buscar ou não os ícones nos sites é de cada banco. Com um banco aberto, abra as
configurações (`Ctrl+O`) e marque **Baixar os ícones dos sites para** (o nome do banco). A mudança
vale na hora.

- **KeePass**: a escolha fica dentro do `.kdbx`, no custom data (`OMAPASS_SITE_ICONS`), e vai junto
  com o arquivo para outro computador.
- **pass, Bitwarden e 1Password**: fica neste computador, nas configurações do omapass.

Um banco sem escolha própria segue duas regras:

1. Um `.kdbx` que já tem ícones gravados (os favicons que o KeePassXC baixa ficam dentro do
   arquivo) começa com a busca ligada, para as entradas sem ícone ficarem iguais às outras.
2. Fora isso, vale o padrão do `config.toml`, que vem desligado, porque buscar os ícones significa
   consultar cada site que tem uma entrada:

```toml
[icons]
# true liga a busca nos bancos que não têm escolha própria.
download = false
# Se o site não tiver ícone, perguntar ao DuckDuckGo (que fica sabendo do endereço).
duckduckgo = false
```

Com nenhum banco aberto, a mesma opção do modal edita esse padrão.

Os ícones já gravados no banco aparecem sempre, com a busca ligada ou não: ela só decide se os que
faltam são pedidos aos sites.

Para cada site, o omapass tenta, nesta ordem:

1. os ícones que a página inicial indica (`<link rel="icon">`; SVG fica de fora);
2. `/favicon.ico`;
3. o serviço de ícones do DuckDuckGo, só se a opção **Se o site não tiver ícone, buscar no
   DuckDuckGo** estiver marcada.

O primeiro que for uma imagem válida vale. Só a origem da URL da entrada sai do computador
(esquema, host e porta), nunca o caminho, a query ou outro dado da entrada, e os pedidos não levam
cookies. Cada resposta tem limite de 1 MB e 10 segundos.

Os ícones ficam em `~/.cache/omapass/icons`, reduzidos para no máximo 32 px e com nomes em hash,
para a pasta não listar os sites. Um site sem ícone só é consultado de novo depois de 7 dias.

No pass não há ícone de site: a lista não tem a URL das entradas, que exigiria abrir cada uma.

## Escolhendo o ícone à mão

No menu de ações (`Espaço`), **Escolher ícone…** abre o seletor de arquivos (png, jpg, jpeg, ico,
gif, bmp ou webp). A imagem é reduzida para no máximo 32 px e gravada como PNG. **Remover ícone**
apaga o que foi escolhido, e a entrada volta a mostrar o ícone do site, se houver.

Onde o ícone fica depende do backend:

- **KeePass**: dentro do próprio `.kdbx`, como ícone personalizado. Ele vai junto com o arquivo, e
  o KeePassXC também mostra.
- **pass, Bitwarden e 1Password**: esses formatos não têm onde guardar um ícone, então ele fica só
  neste computador, em `~/.local/share/omapass/icons`, uma pasta por banco e um PNG por entrada.
  Os nomes são hashes do banco e do caminho da entrada, para a pasta não revelar o que há no
  cofre. Em outro computador, a entrada aparece sem o ícone.

O ícone acompanha a entrada quando ela é renomeada ou movida, e sai junto quando ela é apagada.
