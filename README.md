# Slay the Princess — compilación APK en GitHub Actions

Repositorio **privado** de compilación del port Android de
Slay the Princess. El juego no vive en este repo: solo está la
configuración de compilación. El proyecto reducido viaja como asset
de una Release y el APK compilado se publica como asset de otra.

## Datos del port
- Package ID: `com.pankugames.slaytheprincess`
- Nombre: Slay the Princess, versión 1.0 (numeric_version 1)
- Orientación: sensorLandscape (horizontal)
- Icono: `game/gui/window_icon.png` del propio juego (confirmado)

## Archivos de este repo
- `.github/workflows/android_build.yml` — workflow manual que compila el APK.
- `.android.json` — configuración RAPT (se sobrepone al proyecto al compilar).
- `.gitattributes` / `.gitignore` — binarios vía LFS si algún día hiciera
  falta; el keystore y los secretos quedan excluidos siempre.

## Puesta en marcha (una sola vez)

### 1. Subir el proyecto como asset de la release `proyecto`
1. En este repo: **Releases → Draft a new release**.
2. Tag: escribe `proyecto` y elige **Create new tag: proyecto on publish**.
3. Título: `Proyecto reducido` (o el que quieras).
4. Adjunta el archivo **`Slay-the-Princess-proyecto-android.zip`**
   (1.56 GB, un solo archivo; GitHub admite assets de hasta 2 GB).
   Súbelo desde una conexión estable y espera a que termine de cargar
   antes de publicar.
5. Pulsa **Publish release**.

El workflow descarga ese asset con el token del propio repo, así que
la release debe ser de este mismo repo privado y el tag debe ser
exactamente `proyecto`.

### 2. Crear los secrets de firma
En **Settings → Secrets and variables → Actions → New repository secret**
crea estos tres (los valores te los pasa Muse aparte; nunca los
escribas en el repo ni en un issue):

- `ANDROID_KEYSTORE` — keystore de firma en base64
- `ANDROID_KEYSTORE_PASSWORD` — contraseña del keystore
- `ANDROID_ALIAS_PASSWORD` — contraseña de la clave (alias `android`)

Guarda también una copia del keystore y las contraseñas fuera de
GitHub: sin ellos no se podrá actualizar la app instalada con la
misma firma.

## Compilar el APK
1. Pestaña **Actions → Build android distribution → Run workflow**.
2. Espera a que termine (la primera vez tarda: descarga el zip de
   1.56 GB, instala Ren'Py + Android SDK y empaqueta ~1.6 GB).
3. Al terminar, el APK queda en **Releases**, en una release nueva
   `apk-build-<número>` con el archivo `.apk` listo para descargar
   e instalar en el teléfono.

Si el workflow falla, abre el paso en rojo en Actions y pasa el
mensaje de error a Muse para corregirlo.

## Cómo funciona el workflow
1. Checkout de este repo (solo configuración).
2. JDK 21 (Temurin), que es el que exige RAPT.
3. Descarga `Slay-the-Princess-proyecto-android.zip` desde la
   release `proyecto` con `gh release download` y el `GITHUB_TOKEN`.
4. Descomprime y sobrepone `.android.json` en `android-project/`
   (el zip es anterior a esa configuración).
5. Genera `android-icon_foreground.png`, `android-icon_background.png`
   (432×432) y `android-presplash.jpg` (1920×1080) desde
   `game/gui/window_icon.png` del propio zip, con Pillow.
6. Reconstruye el keystore desde el secret `ANDROID_KEYSTORE`.
7. Instala Ren'Py 8.6.2 + RAPT + Android SDK
   (Ayowel/renpy-setup-action@v3) y compila el APK de
   `android-project`.
8. Publica el APK como asset de una Release nueva
   (`apk-build-<run_number>`), porque los artefactos gratuitos de
   Actions solo guardan 500 MB y el APK pesa ~1.62 GB.

## Notas
- Repo siempre **privado**: es un juego comercial traducido.
- Para compilar una versión nueva del juego, reemplaza el asset de
  la release `proyecto` por el zip nuevo y vuelve a lanzar el workflow.
- Si la acción no acepta `version: '8.6.2'`, quitar ese input
  (instala la última) o poner `8.6`.
