# Página web de Geo Agro Report

Sitio estático para GitHub Pages, con dominio propio `geoagroreport.com.ar`.

```
index.html              Portada
privacidad/index.html   Política de privacidad (muestra privacidad/privacidad.txt)
terminos/index.html     Términos y condiciones (muestra terminos/terminos.txt)
assets/                 Estilos y logo
CNAME                   Dominio propio para GitHub Pages
```

## Textos legales

Las páginas legales muestran los mismos textos que usa la App. Copiar desde el proyecto de la App:

```
cp ~/StudioProjects/Geo-Agro-Report/legal/privacidad.txt privacidad/privacidad.txt
cp ~/StudioProjects/Geo-Agro-Report/legal/terminos.txt   terminos/terminos.txt
```

Cada vez que cambien los Términos o la Política, repetir la copia y hacer push.

URL para Play Console (Política de privacidad): https://geoagroreport.com.ar/privacidad/

## Publicar en GitHub Pages

1. Crear un repo **público** nuevo (ej. `geoagroreport-web`). GitHub Pages en repos privados requiere plan pago, y el repo de la App queda privado aparte.
2. `git remote add origin git@github.com:cucattigaston/geoagroreport-web.git && git push -u origin main`
3. En el repo: Settings → Pages → Source: *Deploy from a branch*, rama `main`, carpeta `/ (root)`.
4. En Settings → Pages → Custom domain debe figurar `geoagroreport.com.ar` (lo toma del archivo CNAME). Cuando el DNS propague, activar **Enforce HTTPS**.

## DNS en DonWeb (zona de geoagroreport.com.ar)

| Tipo  | Nombre | Valor                    |
|-------|--------|--------------------------|
| A     | @      | 185.199.108.153          |
| A     | @      | 185.199.109.153          |
| A     | @      | 185.199.110.153          |
| A     | @      | 185.199.111.153          |
| CNAME | www    | cucattigaston.github.io. |

GitHub Pages da el certificado HTTPS gratis (Let's Encrypt): el certificado SSL de DonWeb no hace falta para este sitio.
