# VARland 2.13.0

Free desktop app for reviewing football offside positions. Analyse video locally, step through frames and compare a play with a 3D reconstruction. The app starts in English. Choose **Menu → Language** to switch languages.

Aplicação gratuita para analisar posições de fora de jogo no computador. O vídeo fica no teu dispositivo. Para mudar do inglês para português, escolhe **Menu → Language → Português**.

## Downloads

| System · Sistema | ZIP | Contents · Conteúdo |
|---|---|---|
| Windows 10 / 11 | [VARland-Windows.zip](https://raw.githubusercontent.com/Fradiqueland/varland/main/downloads/VARland-Windows.zip) | Installer · Instalador x64, ARM64 e x86 |
| Windows Portable | [VARland-Windows-Portable.zip](https://raw.githubusercontent.com/Fradiqueland/varland/main/downloads/VARland-Windows-Portable.zip) | No installation · Sem instalação |
| Mac Universal | [VARland-Mac-Universal.zip](https://raw.githubusercontent.com/Fradiqueland/varland/main/downloads/VARland-Mac-Universal.zip) | Apple Silicon + Intel, macOS 11+ |
| Linux | [VARland-Linux.zip](https://raw.githubusercontent.com/Fradiqueland/varland/main/downloads/VARland-Linux.zip) | Debian / Ubuntu (.deb) + .tar.gz |
| Universal | [VARland-Universal.zip](https://raw.githubusercontent.com/Fradiqueland/varland/main/downloads/VARland-Universal.zip) | Windows + macOS + Linux |
| PDF × 10 | [VARland-Tutorial.zip](https://raw.githubusercontent.com/Fradiqueland/varland/main/downloads/VARland-Tutorial.zip) | English · Português · Español · Français · हिन्दी · العربية · 中文 · বাংলা · Русский · Bahasa Indonesia |

[SHA-256](https://raw.githubusercontent.com/Fradiqueland/varland/main/downloads/SHA256SUMS.txt) · [Latest downloads / Últimos pacotes](https://github.com/Fradiqueland/varland#downloads)

## Getting started

1. Download one ZIP for your computer and extract it completely. The tutorial is a separate ZIP with ten illustrated PDF guides.
2. On Windows x64, run the x64 installer. Use Setup for ARM64 and 32-bit Windows. The installer is in Portuguese. On Mac, move VARland.app into Applications. On Linux, install the Debian package or extract the tar archive and run `./VARland`.
3. Open **Automatic → Open video** and choose a clip of up to one minute. Check the suggested contact frame and review the 3D view if available. Use **Simple** for manual marking.
4. Save your work before updating. The app checks GitHub and npm at startup. Disable this in **Menu → Automatic checks**. Video analysis works offline. The internal update replaces the app in the current browser profile. Clearing browser data restores the installed version. Download a new ZIP to update launchers or change computers.

The app uses an up-to-date local browser. Video support depends on the system and codecs. The executables have no publisher signature and the Mac app is not notarized. If a launcher is blocked, keep security protections on and open the extracted local `VARland.html` from the portable, Mac, Linux or Universal package. This independent experimental tool is not a certified officiating system.

## Primeiros passos

1. Descarrega um ZIP para o teu sistema e extrai todos os ficheiros. O tutorial é um ZIP separado com dez guias ilustrados.
2. No Windows x64 usa o instalador x64. Para ARM64 ou 32 bits usa Setup. No Mac move VARland.app para Aplicações. No Linux instala o pacote Debian ou extrai o arquivo tar e executa `./VARland`.
3. Escolhe **Automático → Abrir vídeo** e seleciona um excerto de até um minuto. Confirma o toque na bola e revê a vista 3D quando disponível. Usa **Simples** para marcar manualmente.
4. Guarda o trabalho antes de atualizar. Ao abrir, o programa consulta o GitHub e o npm. Podes desligar **Menu → Verificação automática**. Os vídeos são analisados localmente e a análise funciona sem internet. As bibliotecas são atualizadas com uma versão compatível da aplicação. A atualização interna fica no perfil do navegador. Limpar os dados do navegador repõe a versão instalada. Descarrega o ZIP mais recente para atualizar os lançadores ou mudar de computador.

O VARland usa um navegador local atualizado. A reprodução e a exportação dependem do sistema e dos codecs. Os executáveis não têm assinatura digital de editor. A aplicação para Mac não foi autenticada pela Apple. Se o sistema bloquear a abertura, mantém as proteções ativas e abre o ficheiro local `VARland.html` extraído do pacote portátil, Mac, Linux ou Universal.

Uma posição de fora de jogo só constitui infração nas situações previstas na [Lei 11](https://www.theifab.com/laws/latest/offside/). Imagens tapadas, ângulos insuficientes ou dúvidas sobre o contacto podem tornar a medição inconclusiva. O VARland é uma ferramenta experimental independente, sem certificação da FIFA ou da UEFA.

[Antonio Fradique](https://AntonioFradique.net)
