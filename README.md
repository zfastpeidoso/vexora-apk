# Vexora Editor (Android, Kotlin + Jetpack Compose + Media3)

## Compilar
1. Abra a pasta no Android Studio (Koala ou mais novo, JDK 17). Aguarde o Gradle Sync.
2. Build > Build APK(s)  (ou `gradle assembleDebug`). APK em app/build/outputs/apk/debug/.
3. Para APK assinado de release: Build > Generate Signed Bundle / APK.

minSdk 29 (Android 10). Icone: imagem "Vx editor" em res/mipmap-*.

## Sem Android Studio (GitHub Actions)
Suba esta pasta inteira (com .github) para um repositorio no GitHub > aba Actions > "Build APK" > Run workflow.
Ao terminar, baixe o APK em Artifacts (VexoraEditor-debug-apk).
