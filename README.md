# Plan Cima — Sitio Web

Sitio institucional de Plan Cima, agencia de marketing y negocios digitales.
Sitio estático (HTML + CSS + JS vanilla), sin frameworks ni build tools.

## Estructura

```
/
├── index.html          → Home
├── servicios.html       → Servicios y consultorías
├── consultorias.html    → Listado y detalle de consultorías
├── contacto.html         → Formulario de contacto
├── css/styles.css        → Estilos globales
├── js/main.js             → Menú mobile
└── assets/images/        → Imágenes (vacío por ahora, logo es texto)
```

## Ver el sitio en local

No hace falta build. Alcanza con abrir cualquier `.html` en el navegador,
o para tener recarga automática al editar:

```bash
npx live-server .
```

## Pendientes antes de que quede 100% funcional

- [ ] **Formulario de contacto y newsletter**: crear cuenta gratis en
      [formspree.io](https://formspree.io), crear un formulario nuevo, y
      reemplazar `TU_ID_AQUI` en el `action` de los `<form>` de
      `contacto.html` e `index.html` por el endpoint real
      (`https://formspree.io/f/XXXXXXX`).
- [ ] **Logo**: hoy es texto estilizado ("PlanCima" en `.nav-logo` /
      `.footer-logo`). Reemplazar por una imagen cuando esté lista, ajustando
      esas clases en `css/styles.css`.
- [ ] **Revisión de copy y precios**: el texto viene del copywriting
      original (2024/2025) — revisar precios de consultorías y vigencia de
      los servicios antes de publicar en producción.

---

## Guía de deploy: GitHub + Vercel

### ¿Qué es `gh` y por qué lo usamos?

`gh` es la CLI oficial de GitHub. Permite crear repositorios, hacer push y
gestionar todo desde la terminal, sin pasar por el navegador cada vez.
Es gratis y de código abierto (mismo dueño que GitHub).

### 1. Crear cuenta en GitHub (si no tenés)

Ir a [github.com/signup](https://github.com/signup) y seguir los pasos.

### 2. Instalar GitHub CLI

En Windows, con `winget` (ya viene con Windows 11):

```powershell
winget install --id GitHub.cli
```

### 3. Autenticarse

```powershell
gh auth login
```

Elegir: **GitHub.com** → **HTTPS** → **Login with a web browser**.
Se abre el navegador para loguearte (o crear la cuenta si no existe).

### 4. Crear el repositorio remoto y subir el código

Desde la carpeta del proyecto:

```powershell
git init
git add .
git commit -m "Sitio Plan Cima — versión inicial"
gh repo create plancima-web --public --source=. --remote=origin --push
```

Esto crea el repo `plancima-web` en tu cuenta de GitHub y sube el código.

### 5. Crear cuenta en Vercel

Ir a [vercel.com/signup](https://vercel.com/signup) y elegir
**"Continue with GitHub"** — así queda vinculado directamente a tu cuenta.

### 6. Importar el proyecto en Vercel

- **New Project** → seleccionar el repo `plancima-web`.
- Framework Preset: **Other** (no hay build, es HTML estático).
- Deploy. Vercel te da una URL tipo `plancima-web.vercel.app`.

### 7. Conectar el dominio propio (`plancima.com.ar`)

En el proyecto dentro de Vercel:
**Settings → Domains → Add** → escribir `plancima.com.ar` → seguir las
instrucciones de registros DNS (A / CNAME) que Vercel muestra, y cargarlos
en el panel del proveedor donde compraste el dominio.

### Actualizar el sitio a futuro

```powershell
git add .
git commit -m "descripción del cambio"
git push
```

Vercel redeploya automáticamente con cada push a `main`.
