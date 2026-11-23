Com um banco aberto, `Ctrl+G` (ou **Gerar senha** no menu de ações) abre o gerador. Ele tem
dois modos, em abas no topo do modal (`←` e `→` trocam de aba):

- **Senha**: tamanho, maiúsculas, minúsculas, números, símbolos, evitar caracteres parecidos
  (`l/1/I`, `O/0`), excluir caracteres específicos e um conjunto personalizado, que substitui
  as classes.
- **Frase**: número de palavras e separador. A lista segue o idioma da interface: em
  português usa a lista pt-BR do omapass, e em inglês a lista EFF, ambas
  com 7.776 palavras (12,9 bits de entropia por palavra).

A senha é gerada de novo a cada ajuste, e `Ctrl+R` sorteia outra sem mudar nada. `Enter` copia
para a área de transferência, com a mesma limpeza automática de 10 segundos das entradas. Dentro
do formulário de entrada, `Ctrl+G` sobre o campo Senha abre o mesmo gerador e `Enter` preenche o
campo em vez de copiar. As escolhas ficam guardadas para a próxima vez.

O gerador é sempre o do próprio omapass, mesmo em bancos do pass ou do Bitwarden: ele responde
na hora, e o `pass generate` não gera sem criar uma entrada. Caracteres e palavras saem da fonte
de números aleatórios do sistema, sorteados sem viés.

## Listas de palavras

As listas são instaladas pelo `make install` em `$(PREFIX)/share/omapass/wordlists`; rodando
direto de `build/`, elas são lidas do repositório (`wordlists/`; a lista em inglês é a EFF Large
Wordlist, CC BY 3.0 US). Sem lista alguma, o modo frase não aparece.

Para escolher outra lista, use `wordlist` no `config.toml`:

```toml
[generator]
# "auto" (padrão) segue o idioma da interface; "pt-BR" ou "en" escolhem uma
# das listas que acompanham o omapass; qualquer outra coisa é um caminho.
wordlist = "auto"
```

Uma lista própria é um arquivo de texto com uma palavra por linha (o formato numerado
`11111 palavra` do diceware também é aceito). Apontar para um arquivo que não existe deixa o
modo frase indisponível, em vez de cair silenciosamente na lista padrão.

Também dá para escolher a lista pelo modal de configurações (`Ctrl+O`, depois `Ctrl+F`); veja
[Configuração](Configuração).

## A lista pt-BR

Foi montada a partir do corpus [fserb/pt-br](https://github.com/fserb/pt-br)
(MIT, Fernando Serboncini) pelo script `tools/build-wordlist-pt-br.py`, que documenta os
critérios: 7.776 palavras de 4 a 9 letras, sem acento, as mais comuns primeiro, sem nomes de
lugares nem palavras ofensivas, e nenhuma palavra sendo prefixo de outra.
