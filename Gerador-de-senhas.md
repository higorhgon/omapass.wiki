`Ctrl+G` ou o ícone de dado no topo abrem o gerador, com ou sem banco aberto: na tela de bancos
dá para gerar uma senha antes de decidir onde guardá-la. Com um banco aberto, ele também está em
**Gerar senha** no menu de ações. São dois modos, em abas no topo do modal (`←` e `→` trocam de
aba): **Senha** e **Frase de palavras**.

A senha é gerada de novo a cada ajuste, e `Ctrl+R` ou o dado ao lado dela sorteiam outra sem
mudar nada. As escolhas ficam guardadas para a próxima vez, e são as mesmas com ou sem banco
aberto. A [integração com o navegador](Navegador) usa essas mesmas escolhas quando a extensão
pede uma senha.

## Copiando

**Copiar** (ou `Enter`, ou `Ctrl+C`) copia a senha para a área de transferência, com a mesma
limpeza automática de 10 segundos das entradas, e o gerador continua aberto, com um aviso de que
copiou. O `Ctrl+C` funciona de qualquer ponto do gerador, inclusive com o cursor num campo; só com
texto selecionado num campo ele copia esse texto, como em qualquer lugar. Assim, se o
site pedir a senha de novo depois que a área de transferência foi limpa, ela ainda está ali para
copiar outra vez. **Fechar** (ou `Esc`) fecha o gerador, e aí a senha se perde.

Dentro do formulário de uma entrada, `Ctrl+G` sobre o campo Senha abre o mesmo gerador. Ali o botão
é **Usar**: `Enter` preenche o campo e fecha o gerador, sem copiar. `Ctrl+C` continua copiando, sem
preencher nem fechar.

## Senha

- **Tamanho**: de 4 a 128 caracteres.
- **Caracteres**: minúsculas (a-z), maiúsculas (A-Z), números (0-9) e ASCII estendido (os
  caracteres do Latin-1 de `¡` a `ÿ`, como `À`, `é`, `ß` e `©`; vem desmarcado).
- **Símbolos**, nos seis grupos do KeePassXC, cada um mostrado pelos próprios caracteres:
  `` # $ % & @ ^ ` ~ ``, `. , : ;`, `" '`, `\ / | _ -`, `< > * + ! ? =` e `{ [ ( ) ] }`. Juntos, são
  todos os símbolos de um teclado americano.
- **Evitar caracteres parecidos**: tira `i I l 1 | L o 0 O`.
- **Usar pelo menos um caractere de cada grupo marcado**: vem marcado. Desmarcado, todos os
  caracteres são sorteados do conjunto inteiro, e um grupo pode não aparecer.
- **Escolher também de**: caracteres somados aos grupos marcados, como mais um grupo.
- **Excluir caracteres**: tira esses caracteres de todos os grupos.
- **Conjunto personalizado**: se preenchido, a senha sai só desses caracteres, e os grupos acima
  são ignorados.

Se nada estiver marcado nem preenchido, o gerador usa as minúsculas.

## Força

Abaixo da senha, uma barra e uma linha como "Qualidade: boa · 20 caracteres · 94 bits de
entropia". As faixas são as do KeePassXC: abaixo de 40 bits, ruim; abaixo de 75, fraca; abaixo
de 100, boa; daí para cima, excelente. A barra fica cheia a partir de 128 bits.

A entropia é calculada a partir de como a senha foi gerada: tamanho × log2 do total de caracteres
possíveis na senha, ou número de palavras × log2 do tamanho da lista na frase. O KeePassXC estima a
força olhando a senha pronta, então os números dos dois podem não bater.

## Frase de palavras

Número de palavras (de 3 a 16) e separador. A lista segue o idioma da interface: em português usa
a lista pt-BR do omapass, e em inglês a lista EFF, ambas com 7.776 palavras (12,9 bits de entropia
por palavra).

## Como as senhas são sorteadas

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
