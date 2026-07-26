# Sitio de verificación de certificados AVANTRA

Este paquete contiene la página pública que valida certificados AVANTRA
contra el Registro Maestro (Google Sheets), pensada para vivir en:

    https://somosavantra.com/verificacion

## Estructura

```
avantra-verificacion-site/
├── index.html              → redirige automáticamente a /verificacion/
├── verificacion/
│   └── index.html          → la página de verificación real
└── CNAME                   → apunta el dominio somosavantra.com a GitHub Pages
```

## Cómo publicarlo en GitHub Pages (5 minutos)

1. Crea un repositorio nuevo en GitHub (público), por ejemplo `avantra-web`.
2. Sube el contenido de esta carpeta a la raíz del repositorio
   (arrastrando los archivos desde github.com/tu-usuario/avantra-web → "Add file" → "Upload files").
3. Ve a **Settings → Pages** del repositorio.
4. En "Build and deployment", selecciona la rama `main` (o `master`) y carpeta `/ (root)`.
5. En "Custom domain", escribe `somosavantra.com` y guarda
   (esto ya viene preconfigurado en el archivo `CNAME`, pero GitHub pide confirmarlo ahí también).
6. En el proveedor donde compraste el dominio `somosavantra.com`, agrega estos registros DNS:

   Para el dominio raíz (somosavantra.com), 4 registros A apuntando a:
   ```
   185.199.108.153
   185.199.109.153
   185.199.110.153
   185.199.111.153
   ```

   Si prefieres usar `www.somosavantra.com`, en su lugar agrega un registro CNAME:
   ```
   www → tu-usuario.github.io
   ```

7. Espera la propagación DNS (minutos a un par de horas) y activa "Enforce HTTPS" en la misma
   pantalla de Settings → Pages una vez el certificado esté disponible.

Cuando esto esté activo, la URL `https://somosavantra.com/verificacion?codigo=AVT-XXX`
funcionará exactamente como está configurada en el QR de los certificados —
sin el problema de CORS que existe al abrir el archivo con doble clic (protocolo `file://`).

## Registro Maestro

La página lee en vivo este Google Sheet (ya compartido como "Cualquiera con el enlace: Lector"):
https://docs.google.com/spreadsheets/d/1MEgHV9O9VPFSmkCQrFUSyvHbgJx-hGZ8AZn4o-aS77c/edit

No se requiere backend adicional: todo el sistema de verificación corre en el navegador del visitante.
