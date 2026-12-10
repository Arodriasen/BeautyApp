# Tocador

Inventario de maquillaje y cosmética para Android: alta por código de barras, caducidad tras abrir (PAO) con avisos, tonos, lista de deseos…

React Native + Expo (SDK 58), TypeScript, arquitectura DDD.

```bash
npm install
npm test             # tests del dominio
npm run typecheck
npx expo run:android # build de desarrollo en el móvil
```

## Usarla con tu propia cuenta

Este repositorio solo tiene el código: no trae ningún dato, clave ni acceso a las cuentas del autor. La app guarda todo
en el propio móvil, así que no hace falta ninguna cuenta para usarla. Para compilar tu propia versión:

1. **Tu identificador de app.** Cambia `android.package` en `app.json` (ahora `com.arodriasen.beautyapp`) por uno tuyo,
   por ejemplo `com.tunombre.tocador`. Así tu app no se confunde con la del autor en el móvil.
2. **Tu clave de firma** (solo si quieres APK de release firmados con clave propia). Créala con
   `pwsh -File scripts/crear-clave-subida.ps1 -Ruta <dónde-guardarla>.jks`: te pide la contraseña y guarda las
   propiedades `TOCADOR_UPLOAD_*` en `%USERPROFILE%\.gradle\gradle.properties`, fuera del repositorio. Sin ellas,
   `npm run apk` firma con la clave de depuración. Guarda una copia del `.jks` y de la contraseña: si los pierdes, no
   podrás actualizar la app instalada sin desinstalarla.
3. **Ingredientes a evitar (opcional).** La comprobación de ingredientes usa [INCI API](https://inciapi.com), que pide
   una clave propia: consíguela allí y pégala en la app, en Ajustes → Ingredientes. El resto de búsquedas por código
   de barras (Open Beauty Facts, UPCitemdb, Makeup API) no necesitan cuenta.

[CHULETA.md](CHULETA.md) tiene más detalle sobre cómo generar el APK.

## Licencia

[PolyForm Noncommercial 1.0.0](LICENSE.md): puedes usar, estudiar, modificar y compartir este código para fines **no
comerciales** (uso personal, estudio, aficiones, o en organizaciones sin ánimo de lucro, educativas o públicas),
manteniendo el aviso de copyright. **No se permite usarlo para ganar dinero** (venderlo, cobrar por él o usarlo en un
producto o servicio comercial). Para un uso comercial, pide permiso al autor.

Lo que viene de la plantilla de Expo sigue bajo su licencia MIT: ver [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
