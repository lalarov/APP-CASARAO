
# Casarão App - Projeto (Expo / React Native)

Este projeto foi preparado para que você gere um **APK instalável** (sem Play Store) usando **Expo EAS** ou via **GitHub Actions** (automático).

## O que tem aqui
- Splash Screen com o logo do Casarão
- Login Cliente / Administradora (acessos demo abaixo)
- Home Cliente (cards: Máquinas, Bingo, Janta, Acumulados, Eventos)
- Painel Administrativo (editar programação, enviar avisos)
- `eas.json` pronto para gerar APK (perfil **preview**)
- GitHub Actions workflow `.github/workflows/build-apk.yml` para gerar APK automaticamente

## Credenciais de teste
- Cliente: **cliente / 962929**
- Administradora: **laiza / 97739346**

## Como gerar o APK (opção rápida - local)
1. Instale Node.js (LTS), Git, e ferramentas:
   ```bash
   npm install -g expo-cli eas-cli
   ```
2. No diretório do projeto:
   ```bash
   npm install
   npx expo login        # crie/login na sua conta Expo
   npx eas build -p android --profile preview --non-interactive
   ```
3. O EAS irá criar o build na nuvem. Quando pronto, você verá um link no terminal ou em https://expo.dev/accounts/<seu-usuario>/projects/casarao-app/builds

## Como gerar o APK via GitHub (sem instalar nada local)
1. Crie um repositório no GitHub e faça push do conteúdo deste projeto.
2. Crie um token na sua conta Expo: https://expo.dev/accounts/<sua-conta>/settings/access-tokens -> Create Token
3. No repositório GitHub vá em Settings -> Secrets and variables -> Actions -> New repository secret
   - Name: `EXPO_TOKEN`
   - Value: cole o token criado
4. Vá em Actions -> escolha o workflow "Build Android APK via EAS" -> Run workflow
5. Ao terminar, baixe o artefato `casarao-android-apk` com o arquivo `.apk`

## Como instalar o APK no Android
- Permita instalação de fontes desconhecidas nas configurações do Android (Configurações -> Apps -> Instalar apps desconhecidos).
- Baixe o `.apk` no celular e abra para instalar.
- Alternativa via PC (ADB): `adb install caminho/arquivo.apk`

## Ajustes e personalizações
- Para editar textos, imagens e programação, altere os arquivos dentro da pasta `screens/`.
- Para trocar o logo, substitua os arquivos em `assets/` (logo_1.png, etc.)

---
Se quiser eu posso te acompanhar passo-a-passo (com prints) enquanto você:
- fizer o push para o GitHub e configurar o `EXPO_TOKEN`, ou
- rodar o `npx eas build` no seu PC local.
