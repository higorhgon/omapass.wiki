Uma entrada pode ter mais de uma URL: a mesma senha vale, por exemplo, para o sistema em
`localhost`, num IP da rede local e no domínio de produção. A primeira é a URL da entrada; as
outras são as URLs adicionais.

## No formulário

O campo **URLs adicionais** fica logo abaixo da URL, com os endereços separados por espaço:

```
http://localhost:8080 http://192.168.0.10 https://homolog.exemplo.com
```

Apagar um endereço do campo tira ele da entrada. Um endereço igual à URL principal ou repetido é
ignorado, e uma entrada sem URL principal recebe a primeira adicional no lugar dela.

## Nos detalhes

Nos detalhes da entrada (`Tab`), cada URL adicional aparece num campo próprio, depois da URL
principal. Em qualquer um deles, `Enter` copia e `o` abre no navegador (`o` também vale na URL
principal).

## Na busca e no navegador

A busca da lista também olha as URLs adicionais (menos no pass, em que a busca não olha URL
nenhuma), e a [integração com o navegador](Navegador) oferece a entrada em qualquer um dos
endereços.

## Onde cada backend guarda

| Backend | Onde ficam |
|---|---|
| [KeePass](KeePass) | atributos `KP2A_URL`, `KP2A_URL_1`, `KP2A_URL_2`…, os mesmos do KeePassXC (em Editar entrada → Integração com o navegador → URLs adicionais) e do Keepass2Android. A numeração só é refeita quando a lista muda |
| [Bitwarden](Bitwarden) | os URIs do login depois do primeiro; cada um mantém a regra de correspondência que já tinha |
| [1Password](1Password) | as URLs do item que não são a principal; cada uma mantém o rótulo que já tinha |
| [pass](pass) | linhas `url:` a mais, gravadas logo depois da primeira |

No pass, o formulário não mostra as URLs (veja [pass](pass#entradas)), mas as linhas `url:` a mais
são lidas e gravadas de volta como estavam, e a [migração de um `.kdbx`](pass#migrando-um-banco-keepassxc-para-o-pass)
leva as URLs adicionais como linhas `url:`.
