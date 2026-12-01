# Lupa — búsqueda total estilo iPhone (Spotlight) para Android

Una sola barra para buscar en todo el teléfono, con el look oscuro y translúcido de Spotlight:

- **Apps** instaladas (mejor resultado arriba, mantén presionado para ver la info de la app)
- **Contactos**, con botones para llamar o enviar mensaje
- **Fotos y videos** por nombre, álbum o año (`2024`, `capturas`, `whatsapp`, `fotos`…)
- **Archivos**: PDF, Word, Excel, audios, descargas (mantén presionado para compartir)
- **Eventos del calendario**
- **Ajustes** del sistema (escribe `wifi`, `brillo`, `batería`, `huella`…)
- **Calculadora** en línea (`12*3+5`, `200*15%`, `2^10`) — toca el resultado para copiarlo
- **Buscar en la web**, Play Store, Maps y YouTube
- **Sugerencias de Siri** con tus apps más usadas, y búsquedas recientes
- Dictado por voz con el micrófono

Formas de abrirla:
- Ícono de la lupa
- **Widget "Buscar"** para la pantalla de inicio (como el del iPhone)
- **Botón en ajustes rápidos**: desliza desde arriba › editar › arrastra "Lupa"
- **Gesto de asistente**: Ajustes › Apps predeterminadas › Asistente digital › Lupa (luego mantén presionado el botón de inicio o desliza desde la esquina inferior)
- **Seleccionando texto** en cualquier app › "Buscar con Lupa"

Requiere Android 11 o superior.

---

## Cómo obtener el APK

### Opción A — GitHub (compila en la nube, sin instalar nada)

1. Crea un repositorio nuevo en GitHub (puede ser privado).
2. Sube esta carpeta. Desde un PC con git:
   ```bash
   cd Lupa
   git init -b main
   git add .
   git commit -m "Lupa"
   git remote add origin https://github.com/TU_USUARIO/lupa.git
   git push -u origin main
   ```
3. GitHub compila solo (pestaña **Actions**, ~4 minutos).
4. En el celular abre el repo › **Releases** › descarga `Lupa.apk` e instálalo.

Cada vez que hagas `push`, se genera una versión nueva que se instala encima de la anterior.

### Opción B — Android Studio

1. Abre la carpeta `Lupa` en Android Studio y espera la sincronización de Gradle.
2. Menú **Build › Build App Bundle(s) / APK(s) › Build APK(s)**.
3. El APK queda en `app/build/outputs/apk/debug/app-debug.apk`.
   (O conecta el celular con depuración USB y dale ▶ Run.)

---

## Primera vez

1. Al instalar, si Play Protect avisa, toca **Instalar de todas formas** (es normal en apps fuera de la Play Store).
2. Abre Lupa: arriba aparece la tarjeta **Búsqueda total**. Toca **Permitir** en cada fila:
   - Contactos, Fotos/videos/audio y Calendario → ventana normal de permisos.
   - **Todos los archivos** → activa el interruptor (necesario para PDF, Word, Excel…).
   - **Sugerencias inteligentes** → busca Lupa en "Acceso a uso" y actívalo.
3. Si Android dice que es un "ajuste restringido": Ajustes › Apps › Lupa › menú ⋮ › **Permitir ajustes restringidos**, y vuelve a intentarlo.

Nada sale del teléfono: Lupa no usa internet salvo cuando tocas "Buscar en la web".

---

## Notas técnicas

- Java puro con vistas del framework (sin dependencias externas), `minSdk 30`, `targetSdk 35`.
- La llave de firma `app/lupa.keystore` (contraseña `android`) es de uso personal; sirve para que las actualizaciones se instalen encima sin desinstalar.
- Código principal en `app/src/main/java/com/pablo/lupa/`:
  - `MainActivity` — interfaz estilo Spotlight
  - `SearchEngine` — búsquedas (apps, contactos, MediaStore, calendario, ajustes)
  - `Calculator` — calculadora en línea
  - `SearchTileService` / `SearchWidget` — accesos rápidos
