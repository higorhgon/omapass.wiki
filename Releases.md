Para publicar, o workflow **Release** (em Actions → Release → Run workflow) gera o
AppImage, os pacotes do Windows e o DMG do macOS Intel em paralelo. Quando os três
builds passam, o workflow anexa os arquivos e o `SHA256SUMS` à release.

Por padrão, ele usa a tag `v<versão do main.cpp>`, criada no commit compilado.
Se a release já existir, o workflow substitui os arquivos.

Os detalhes de cada pacote estão em [Instalação](Instalação): [AppImage](Instalação#appimage), [Windows](Instalação#windows-x64) e [macOS](Instalação#macos-intel).
