# DonePlay

Tocador de música local com equalizador multibanda e tema "espelho de água"
(vidro translúcido, tons aqua/azul, ondulação animada sincronizada com o áudio).

O app já está pronto como projeto web (`www/index.html`, HTML+CSS+JS puro,
sem dependências externas além de fontes do Google Fonts). Falta apenas
empacotá-lo com **Capacitor** para gerar o `.apk` — isso exige Node.js e
Android Studio / Android SDK instalados, o que não está disponível neste
ambiente. Este README traz o passo a passo exato para quem for terminar
a build (outra IA com acesso a terminal, ou um desenvolvedor).

## O que já está pronto
- `www/index.html` — o app completo (biblioteca local, player, equalizador de
  7 bandas com presets, analisador de espectro, tema visual definido).
- `package.json` — dependências do Capacitor já listadas.
- `capacitor.config.json` — appId, nome e cor de fundo já configurados.
- `icons/icon.svg` — ícone-fonte do app (gota d'água/vidro, 1024×1024) para
  gerar todos os tamanhos de ícone automaticamente.

## Opção 100% gratuita: gerar o APK sem instalar nada (GitHub Actions)

Este projeto já vem com `.github/workflows/build-apk.yml`, que compila o
APK automaticamente na nuvem do GitHub — sem precisar de Android Studio,
Node ou SDK no seu computador. É grátis (GitHub Actions tem cota gratuita
generosa todo mês, e para repositórios públicos é ilimitado).

1. Crie uma conta gratuita em https://github.com (se ainda não tiver).
2. Crie um repositório novo (pode ser público) e envie todos os arquivos
   desta pasta para ele — pelo site mesmo, arrastando os arquivos em
   "Add file > Upload files", sem precisar de linha de comando.
3. Vá na aba **Actions** do repositório. O workflow "Build DonePlay APK"
   roda sozinho assim que os arquivos são enviados (leva uns 3–6 minutos).
4. Quando terminar (ícone verde ✅), clique na execução mais recente e
   baixe o arquivo `doneplay-apk` na seção **Artifacts** no final da página.
   Dentro dele está o `app-debug.apk`, pronto para instalar no celular.

Isso substitui totalmente os passos manuais abaixo — use-os só se preferir
compilar localmente ou gerar uma versão assinada para a Play Store.

## Passo a passo para gerar o APK localmente (alternativa)

```bash
# 1. Instalar dependências
npm install

# 2. Adicionar a plataforma Android (cria a pasta /android)
npx cap add android

# 3. Gerar os ícones e splash screen em todos os tamanhos a partir do SVG
npx @capacitor/assets generate --iconBackgroundColor "#04141C" \
  --iconBackgroundColorDark "#04141C" \
  --splashBackgroundColor "#04141C" \
  --splashBackgroundColorDark "#04141C"

# 4. Copiar o app web e sincronizar plugins nativos (Filesystem, Preferences)
npx cap sync android

# 5a. Build via linha de comando (gera APK debug, direto)
cd android && ./gradlew assembleDebug
# APK final em: android/app/build/outputs/apk/debug/app-debug.apk

# 5b. OU abrir no Android Studio para build assinado (release)
npx cap open android
# No Android Studio: Build > Generate Signed Bundle / APK
```

## Permissões (verificar em `android/app/src/main/AndroidManifest.xml`)

O app usa `<input type="file" accept="audio/*">` para o usuário escolher
músicas do aparelho. Em Android 13+ isso normalmente abre o seletor nativo
sem precisar de permissão declarada, mas em versões mais antigas pode ser
necessário adicionar:

```xml
<uses-permission android:name="android.permission.READ_MEDIA_AUDIO" />
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" android:maxSdkVersion="32" />
```

## Biblioteca persistente (já implementado)

O app usa `@capacitor/filesystem` e `@capacitor/preferences` para guardar a
biblioteca de verdade: cada música escolhida é copiada para a pasta privada
do próprio app (`Directory.DATA`, equivalente a `context.getFilesDir()` no
Android) e a lista de faixas é salva com `Preferences`. Isso significa que:

- Fechar e reabrir o app **mantém** a biblioteca — não precisa selecionar os
  arquivos de novo.
- Como é armazenamento privado do app, **nenhuma permissão especial** é
  pedida ao usuário (nem `READ_MEDIA_AUDIO`, nem `READ_EXTERNAL_STORAGE`).
- Cada faixa tem um botão de remover (ícone de lixeira), que apaga o arquivo
  copiado e atualiza a lista salva.
- Rodando fora do app nativo (ex.: abrindo o `index.html` direto num
  navegador comum, como no preview), o app detecta isso automaticamente e
  volta a funcionar em modo sessão (sem persistência) — é só uma
  degradação graciosa, não um erro.

## Identidade
- Nome: **DonePlay**
- App ID: `com.doneplay.app`
- Paleta: fundo azul-petróleo profundo (#04141C → #0A2836), painéis em vidro
  translúcido (`backdrop-filter: blur`), acento aqua (#6FE3D6) e azul-gelo
  (#7FC9FF), evocando um espelho d'água.
