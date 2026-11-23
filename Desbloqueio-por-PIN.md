Vale para qualquer banco, com um PIN por banco: um para o `.kdbx` do trabalho, outro para
a conta Bitwarden, outro para o 1Password. Precisa do `secret-tool` e de um chaveiro do sistema
destravado (veja [Instalação](Instalação#requisitos)); sem eles, a opção não aparece.

## Ativando

Com o banco aberto, `Ctrl+I` ou o ícone de chave na barra do topo ativa o desbloqueio por PIN.
Com ele já ativo, os dois pedem confirmação antes de desativar. Ao ativar, o omapass
pede a senha do banco uma vez (a senha mestra, ou a passphrase GPG no caso do pass) e um PIN de
pelo menos 4 caracteres. A partir daí, a tela de desbloqueio daquele banco pede o PIN; `Tab` volta
para a senha a qualquer momento.

A senha é conferida antes de ser guardada, sem abrir o banco de novo (abrir custaria uma sessão
nova no Bitwarden e no 1Password). A única exceção é o 1Password, que não tem como conferir
localmente: ali uma senha errada só aparece no primeiro desbloqueio por PIN, que então remove
o PIN e pede a senha.

## Escolhendo o PIN

Por padrão o PIN é só de dígitos: letras e símbolos nem entram no campo. A opção **Permitir
letras e símbolos** no mesmo modal libera o alfabeto; desmarcada de novo, o que não for dígito sai
do campo. Isso muda muito o que ele protege, porque o PIN é a única coisa entre o
dado guardado e quem o ler. Com 6 caracteres:

| alfabeto | combinações |
|---|---|
| só dígitos | 1.000.000 |
| dígitos e letras minúsculas | ~2,2 bilhões |
| com maiúsculas e símbolos | ~690 bilhões |

O aviso abaixo do campo aparece enquanto o PIN der menos de um milhão de combinações (o que
seis dígitos dão), contando o alfabeto que ele realmente usa. Então `1234` avisa, `abcd`
(456.976) também, e `k7$w` não.

## Quando o PIN é removido

O PIN vale entre sessões e depois de reiniciar a máquina. Ele é removido quando você desativa
com `Ctrl+I`, erra 5 vezes seguidas, sai da conta (`Ctrl+X`), ou quando a senha guardada deixa
de abrir o banco, por exemplo depois de trocar a senha mestra, quando o omapass pede a nova.

Quem já usava o PIN só do Bitwarden não precisa refazer nada: o PIN guardado é movido para a
chave nova na primeira vez que o banco é aberto.

## O que o limite de tentativas protege

O limite de 5 erros vale só pela interface do omapass. Quem consegue ler o chaveiro (um
programa rodando na sua sessão, com o chaveiro destravado) leva o dado cifrado e testa PINs
offline, sem contador nenhum, e o próprio contador fica no `omapass.conf`, que o seu usuário
edita. O que segura esse ataque são as 600.000 iterações de PBKDF2, uns 90 ms por tentativa:
seis dígitos caem em cerca de um dia num único núcleo, e bem mais rápido numa GPU. Por isso o
aviso de PIN fraco é um piso, não uma garantia; para algo mais forte, use letras e símbolos.

Como a senha é guardada está em [Segurança](Segurança#desbloqueio-por-pin).
