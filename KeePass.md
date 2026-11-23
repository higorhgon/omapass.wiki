O omapass lê e grava `.kdbx` sozinho, sem KeePassXC nem outro programa instalado. Funciona com os
formatos 3.1 e 4, com AES-256, ChaCha20 ou Twofish e AES-KDF, Argon2d ou Argon2id. Bancos
protegidos por arquivo-chave ou por chave de hardware (YubiKey) ainda não são suportados, só
senha.

## Onde ele procura

Qualquer arquivo `.kdbx` dentro do diretório de busca (`path` no `config.toml`, padrão: o
diretório home) aparece na lista como `[KeePassXC]`. Veja [Configuração](Configuração).

## Criando um banco

Na tela de bancos, `Ctrl+A` → **KeePassXC** pede o nome do arquivo e a senha mestra. O banco é
criado em `~/.config/omapass/databases/`.

## Gravação

Cada alteração regrava o arquivo por inteiro, de forma atômica (arquivo temporário e troca), na
mesma versão do formato. Se outro programa (o próprio KeePassXC, um cliente de sincronização)
trocar o arquivo, o omapass o lê de novo antes de mexer, em vez de sobrescrever a mudança dele.

## URLs adicionais

As URLs adicionais ficam nos atributos `KP2A_URL`, `KP2A_URL_1`…, os mesmos que o KeePassXC usa;
veja [URLs adicionais](URLs-adicionais).

## OTP e ícones

O OTP fica no atributo `otp`, como o KeePassXC grava. O par antigo do KeePass 2 (`TOTP Seed` e
`TOTP Settings`) também é lido; veja [TOTP](TOTP).

Um ícone escolhido à mão é gravado no próprio `.kdbx` como ícone personalizado, então vai junto com
o arquivo e o KeePassXC também mostra; veja [Ícones](Ícones).

## Outros

Para levar um `.kdbx` para o pass, veja [Migrando um banco KeePassXC para o pass](pass#migrando-um-banco-keepassxc-para-o-pass).

O que fica em memória e quando é descartado está em [Segurança](Segurança#keepass).
