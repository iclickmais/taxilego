# iOS Release - LegoTaxi (Motorista / Passageiro)

Pipeline para compilar e enviar IPAs sem Mac, usando GitHub Actions (runners macOS gratuitos em repos publicos).

## Workflows

- **Build iOS IPA (Capacitor)** - `ios-build.yml`: compila a app web, gera o projeto iOS (Capacitor), assina e envia para o App Store Connect
- **Upload IPA to App Store Connect** - `upload-ipa.yml`: envia um IPA ja gerado (colocar em `dist/`)

## 1. Bundle IDs

No App Store Connect, cada app tem o seu bundle id (Distribuicao -> Informacoes do app).
Configurar em `ios-build.yml` (env `APP_BUNDLE_ID`) e no `capacitor.config.ts` (`appId`).

## 2. Secrets no GitHub

Settings -> Secrets and variables -> Actions:

| Secret | Como obter |
|---|---|
| `BUILD_CERTIFICATE_BASE64` | Certificado **Apple Distribution** (.p12) em base64 |
| `P12_PASSWORD` | Password do .p12 |
| `PROVISIONING_PROFILE_BASE64` | Perfil **App Store** (.mobileprovision) em base64 |
| `KEYCHAIN_PASSWORD` | Qualquer password temporaria |
| `ASC_KEY_ID` | App Store Connect API -> Chaves -> Key ID |
| `ASC_ISSUER_ID` | Issuer ID (topo da pagina de chaves) |
| `ASC_API_KEY_P8` | Ficheiro .p8 em base64 |

## 3. Criar a API key

appstoreconnect.apple.com -> Utilizadores e acesso -> Integracoes -> App Store Connect API -> Chaves -> +
Funcao: **Gestao de apps**. Guardar o .p8 (so se descarrega uma vez).

## 4. Base64 no Windows (PowerShell)

    [Convert]::ToBase64String([IO.File]::ReadAllBytes("certificado.p12")) > cert.b64
    [Convert]::ToBase64String([IO.File]::ReadAllBytes("perfil.mobileprovision")) > profile.b64
    [Convert]::ToBase64String([IO.File]::ReadAllBytes("AuthKey_XXXX.p8")) > key.b64

## 5. Correr

GitHub -> Actions -> escolher o workflow -> Run workflow.

Depois de processado (15-60 min), o build aparece no App Store Connect.

## Nota

O primeiro run do build pode precisar de ajustes (nome do scheme, pasta de assets, webDir).
Os logs do Actions indicam o que corrigir.
