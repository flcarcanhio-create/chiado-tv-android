# Chiado TV — App Android

App Android gratuito do Chiado TV (https://canal-chiado-dfnx2w.freebuff.site).
Abre o site por dentro, sem mudar o que já funciona.

## Como compilar

1. Instale as dependências:
   ```
   npm install
   ```
2. Gere o projeto nativo Android (uma vez):
   ```
   npx cap add android
   ```
3. Compile o APK:
   ```
   cd android && ./gradlew assembleDebug
   ```
   O APK fica em `android/app/build/outputs/apk/debug/app-debug.apk`.

## Licença

MIT. Use só bibliotecas de código aberto (sem Firebase, Google Analytics ou Play Services).

## F-Droid

Metadados de exemplo em `fdroid/`. Para enviar ao F-Droid, inclua a pasta `android/`
(gerada no passo 2) no repositório e abra um pedido em
https://gitlab.com/fdroid/fdroiddata
