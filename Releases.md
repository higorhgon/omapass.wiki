Para publicar, o workflow **Release** (em Actions → Release → Run workflow) gera o
AppImage, os pacotes do Windows e o DMG do macOS Intel em paralelo. Quando os três
builds passam, o workflow gera o `SHA256SUMS`, assina com a chave Ed25519 do secret
`OMAPASS_UPDATE_SIGNING_KEY` (em `SHA256SUMS.sig`) e anexa tudo à release. Sem esse secret, o
workflow falha: o atualizador recusa uma release sem a assinatura (veja
[Instalação](Instalação#atualizações)).

Por padrão, ele usa a tag `v<versão do main.cpp>`, criada no commit compilado.
Se a release já existir, o workflow substitui os arquivos.

Os detalhes de cada pacote estão em [Instalação](Instalação): [AppImage](Instalação#appimage), [Windows](Instalação#windows-x64) e [macOS](Instalação#macos-intel).
