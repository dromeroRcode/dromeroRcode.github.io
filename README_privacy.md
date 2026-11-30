# Política de privacidad para la app OAuth (GitHub Pages)

Archivo: `privacy/index.html`, bilingüe (inglés primero, porque Google revisa en inglés). Sin datos personales.

## Antes de publicar
1. Sustituye `APP_NAME` por el nombre exacto que tiene la app en la pantalla de consentimiento (Google Auth Platform → Branding).
2. Sustituye `CONTACT_EMAIL` por un correo de contacto. Quedará público: puede ser uno distinto del de la cuenta autorizada.
3. Revisa la sección 5 ("no se comparte con terceros"). Es cierta para el pipeline automático (gog-readonly, scripts y modelos locales).
   Si alguna vez revisas esos datos con un asistente en la nube, decide si quieres matizarla.

## Publicar (lo haces tú)
1. Crea en GitHub un repositorio público `<usuario>.github.io` (o cualquiera, con Pages activado).
2. Sube `privacy/index.html` y activa Settings → Pages → Deploy from branch → `main` / root.
3. La URL será `https://<usuario>.github.io/privacy/` (o `https://<usuario>.github.io/<repo>/privacy/`).

## Google Cloud Console
1. Google Auth Platform → Branding:
   - Application home page: `https://<usuario>.github.io/`. Si Google exige una página de inicio, basta con un `index.html` mínimo.
   - Privacy policy: la URL anterior.
   - Authorized domains: `<usuario>.github.io`. Si pide verificar la propiedad del dominio, hazlo en Search Console con el método de archivo HTML, subiendo el archivo al mismo repositorio.
2. Audience → Publish app.
3. Renueva el token: `bash ~/openclaw-audit/gog-renew.sh`. Acepta la advertencia de app no verificada y concede solo lectura.

NO VERIFICADO: si Google exige la home page o la verificación de dominio para una app sin verificar y con menos de 100 usuarios.
