name: Gerar APK
on:
  push:
  workflow_dispatch:
permissions:
  contents: write
jobs:
  apk:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17
      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: 8.9
      - run: |
          unzip -o mesa-android.zip -d projeto
          cd projeto
          bash preparar.sh
          gradle assembleDebug --no-daemon
      # publica o APK com link de download direto
      - run: |
          cp projeto/app/build/outputs/apk/debug/app-debug.apk MesaHolografica.apk
          gh release create "v$GITHUB_RUN_NUMBER" MesaHolografica.apk --title "Mesa Holografica v$GITHUB_RUN_NUMBER" --notes "Baixe o APK abaixo."
        env:
          GH_TOKEN: ${{ github.token }}
