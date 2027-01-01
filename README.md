# Veyra Studio

Design, vídeo, foto e movimento em um só programa, para Windows e Linux.

## Baixar a versão 1.0
- **Windows 10 e 11 (64 bits):** [VeyraStudio-1.0-Windows-instalador.exe](https://github.com/valdickrodrigues07-prog/veyra/releases/download/v1.0/VeyraStudio-1.0-Windows-instalador.exe)
- **Linux (64 bits):** [VeyraStudio-1.0-Linux.run](https://github.com/valdickrodrigues07-prog/veyra/releases/download/v1.0/VeyraStudio-1.0-Linux.run)

## O que faz
- **Design:** 111 modelos, texto, formas, páginas, cores da marca e variações a partir de planilha.
- **Vídeo:** faixas, cortes, transições, legendas da fala, tirar pausas, estabilizar e limpar a voz.
- **Foto:** ajustes, filtros, recorte e máscaras, sem alterar o original.
- **Movimento:** keyframes, curvas e animações prontas.
- **Código:** programe o vídeo e veja o resultado na tela.
- **Claude (opcional):** edita junto com você, usando o Claude Code e a sua própria conta.
- **Exporta** MP4 até 4K, GIF, PNG, JPG, PDF e WAV.

## Instalar
**Windows:** abra o arquivo. Não pede administrador. O instalador não tem assinatura digital, então o Windows pode mostrar um aviso. Precisa do WebView2, que já vem no Windows 11 e na maioria dos Windows 10.

**Linux:** rode sem sudo. Precisa de internet durante a instalação, para baixar cerca de 300 MB.
```
sh VeyraStudio-1.0-Linux.run
```
Se faltar algo do sistema, o instalador diz o que instalar. Foi testado de forma automática no Ubuntu 24.04; outras distribuições e computadores comuns ainda não foram testados.

Instalar uma versão nova por cima mantém seus projetos e configurações.

## Limites conhecidos
- Vídeo HDR é tratado como cor comum.

## Licença
Veyra Studio: todos os direitos reservados. O que você cria com ele é seu.

O programa inclui o FFmpeg 9.1, um programa separado com licença GPL v3. A licença vai junto, em `ferramentas/LICENCA-FFMPEG.txt`. Código-fonte:
- Windows: [FFmpeg 74e4393595](https://github.com/FFmpeg/FFmpeg/commit/74e4393595), [montagem da Gyan](https://github.com/GyanD/codexffmpeg/releases/tag/9.1) e [bibliotecas](https://www.gyan.dev/ffmpeg/builds/#libraries)
- Linux: [FFmpeg 8012bd6348](https://github.com/FFmpeg/FFmpeg/commit/8012bd6348d71fba31006a7eb94d8d9c3b877be2) e [montagem do BtbN](https://github.com/BtbN/FFmpeg-Builds/releases/tag/autobuild-2026-12-31-12-43)
