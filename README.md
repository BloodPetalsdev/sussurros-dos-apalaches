# Sussurros dos Apalaches — Android

Este repositorio gera um APK Android do jogo HTML usando Android WebView e GitHub Actions.

## Como gerar o APK
1. Envie o jogo HTML para a raiz deste repositorio com o nome **index.html**.
2. Abra a aba **Actions**.
3. Selecione **Gerar APK Android**.
4. Clique em **Run workflow** (ou faça um novo commit em index.html).
5. Quando terminar, abra a execução e baixe o artefato **Sussurros-dos-Apalaches-APK**.

O APK gerado e de depuracao (debug), adequado para instalar e testar. O jogo carrega o Three.js pela CDN, portanto precisa de internet na primeira abertura/uso da biblioteca.
