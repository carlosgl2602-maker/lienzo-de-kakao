# Lienzo de Kakao - GitHub Pages site

Sitio publico minimo para hospedar:
- Pagina de aterrizaje con links a redes y WhatsApp
- Politica de Privacidad (requerida por Meta para App Settings)
- Terminos y Condiciones (requeridos por Meta para App Settings)

## Pasos para publicar (5 minutos)

### 1. Crear repo

1. Ir a https://github.com/new
2. Repository name: `lienzo-de-kakao` (o cualquier nombre)
3. Public (obligatorio para GitHub Pages gratis)
4. NO inicializar con README (ya tenemos)
5. Create repository

### 2. Push de archivos

Desde esta carpeta `github-pages/` corre en terminal (PowerShell o Bash):

```bash
git init
git add .
git commit -m "Initial site for Meta App Settings"
git branch -M main
git remote add origin https://github.com/TU-USUARIO/lienzo-de-kakao.git
git push -u origin main
```

Sustituye `TU-USUARIO` por tu username de GitHub.

### 3. Activar GitHub Pages

1. En el repo: Settings > Pages
2. Source: "Deploy from a branch"
3. Branch: `main` / folder: `/ (root)`
4. Save
5. Espera 1-2 minutos

### 4. Obtener URL

GitHub te dara una URL del tipo:
```
https://TU-USUARIO.github.io/lienzo-de-kakao/
```

Verifica que carguen:
- `https://TU-USUARIO.github.io/lienzo-de-kakao/` -> index
- `https://TU-USUARIO.github.io/lienzo-de-kakao/privacy.html` -> politica
- `https://TU-USUARIO.github.io/lienzo-de-kakao/terms.html` -> terminos

### 5. Pasame las URLs

Cuando tengas las 3 URLs funcionando, dimelas y yo seteo via Graph API en la App de Meta:
- privacy_policy_url
- terms_of_service_url
- website_url
- app_domains
- user_support_email

## Que hace este sitio

- **index.html**: landing minima con links a WhatsApp, FB, IG, email. Sirve como `website_url` legitimo para la App
- **privacy.html**: Politica de Privacidad conforme LFPDPPP Mexico + politicas Meta. Esto satisface a Meta App Review
- **terms.html**: Terminos y Condiciones cubriendo cursos, pagos, salud, IP, jurisdiccion Mexico

## Personalizacion

Para cambiar algun dato (nuevo telefono, direccion, etc.) edita los 3 HTML, commit y push. GitHub Pages re-deploya solo.

## Futuro

Cuando Liliana tenga dominio propio (ej. `lienzodekakao.com`):
1. En GitHub Pages settings > Custom domain: poner el dominio
2. Agregar registros CNAME al DNS del dominio
3. GitHub emite certificado SSL gratis
4. Las URLs cambian a `https://lienzodekakao.com/privacy.html`, etc.
5. Avisame y reseteo via API en App Settings
