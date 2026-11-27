# Play Poly (iOS) — antes Aprendo Jugando

Archivos para que Codemagic compile y suba la app a App Store Connect desde este repositorio. No reemplazan `juegos.html`, `PASOS_APP_STORE.md`, `PRIVACIDAD.md` ni `AprendoJugando-ios.zip` que ya están en la raíz del repo (o en el paquete de la app).

La app 1.0 ya está en la tienda como Aprendo Jugando (Apple ID `6835252502`). Esta carpeta es la actualización **1.1**: el nombre visible pasa a **Play Poly**. El bundle id no se cambia.

**No arranques el workflow ni lo envíes a revisión sin confirmación.**

## Qué hay que añadir a la raíz del repo `poly1994/play`

- `ios/` — proyecto Xcode (SwiftUI + WKWebView). El HTML del juego va en `ios/AprendoJugando/AprendoJugando/juegos.html`. La voz grabada va en `ios/AprendoJugando/AprendoJugando/audio/` (unos 110 MB).
- `codemagic.yaml` — workflow `ios-release`.
- este `README.md` (opcional).

`project.yml` es la fuente de verdad. En cada build, Codemagic instala XcodeGen y regenera `AprendoJugando.xcodeproj`.

Importante: en GitHub, la carpeta `ios/` de `main` todavía es la de la 1.0 (juegos.html viejo, sin `audio/` ni el permiso del micrófono). Hay que reemplazarla con esta copia antes de compilar la 1.1. El `index.html` de GitHub Pages ya es la versión web actualizada.

## Configurar Codemagic (una vez; ya se hizo para la 1.0)

1. Conecta el repo `poly1994/play` en [Codemagic](https://codemagic.io).
2. En Team integrations > Developer Portal, añade la clave API de App Store Connect con el nombre exacto **Codemagic** (así está referenciada en `codemagic.yaml`). La clave que se usó es la Y45447BJV2.
3. Arranca el workflow `ios-release`. Firma en modo App Store para el bundle id `com.oscarrapalo.aprendojugando` y sube el IPA a App Store Connect, **sin** enviarlo a TestFlight ni a revisión (`submit_to_testflight: false`, `submit_to_app_store: false`).

Bundle id: `com.oscarrapalo.aprendojugando`  
Apple ID de la app: `6835252502`  
Nombre en el dispositivo: `Play Poly` (`CFBundleDisplayName`)  
Versión: `1.1` (el número de build de partida es 2; `agvtool` lo pone en el último de la App Store + 1).

## Voz grabada (audio/)

`ios/AprendoJugando/AprendoJugando/audio/` lleva la voz natural de Poly (archivos `<idioma>.js` + `<idioma>-N.bin`). En `project.yml` va como **carpeta** (`type: folder`), así queda en `audio/` dentro de la app; `ContentView.swift` activa `allowFileAccessFromFileURLs` para que la página lea esos archivos. `NSMicrophoneUsageDescription` es para «Repetir conmigo» (la grabación no sale del teléfono).
