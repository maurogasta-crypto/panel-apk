# El panel (APK)

La app de Android de el panel de los proyectos: un WebView que abre `https://maurogasta-crypto.github.io/datos/`, hecha con la plantilla de https://github.com/maurogasta-crypto/casaverde-apk.

- **Se actualiza sola**: abre la página publicada; sólo hace falta una APK nueva cuando cambia la parte de Android, y la app avisa cuando hay una.
- Lo propio de la app está en `app.properties`.
- **La firma** vive sólo en los secretos del repo (`FIRMA_JKS`, `FIRMA_STORE_PASS`, `FIRMA_KEY_PASS`; alias `panel`). No hay llave en el código: sin los secretos, no se publica nada.
- Se instala bajando `Panel.apk` del release `ultimo`: https://github.com/maurogasta-crypto/panel-apk/releases/download/ultimo/Panel.apk
- **Entrar una sola vez** (`Entrada.java`, 24-dic-2026): si Timón está en el teléfono, al abrir se le pide la sesión de esta app (se comprueban las dos firmas; la contraseña no viaja) y, si falta algo —confirmar el mail, que aprueben el pedido—, se muestra el aviso. Sin Timón, abre como siempre. `PROTOCOLO-APK.md` de `datos-taller`.
