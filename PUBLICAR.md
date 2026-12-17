# Cómo se publica el plan de un paciente

Cada paciente tiene una carpeta `p/<slug>/` con tres archivos:

- `index.html`: copia exacta de `p/_plantilla/index.html` (pantalla de clave).
- `manifest.webmanifest`: copia exacta de `p/_plantilla/manifest.webmanifest`.
- `data.json`: los datos del paciente **cifrados** (AES-GCM, clave = últimos 4 del DNI). Es el campo `data` del documento `publicar/<id>` de la base del panel, copiado **exacto, sin espacios ni saltos agregados**.

`app.html` es el programa del panel del paciente (sin datos). Si cambia la plantilla del panel, hay que volver a subirlo.

Control: el SHA-256 (hex) del contenido de `data.json` tiene que ser igual al campo `sha` del documento. Si no coincide, no se sube.

Nunca se suben datos sin cifrar. Los mensajes de commit no llevan nombres de pacientes.
