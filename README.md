# Catálogo Nico Vende

Catálogo estático. HTML + JSON + imágenes, sin build, sin dependencias.

## ANTES DE SUBIR: poné tu número de WhatsApp

En `productos.json`, primera sección:

```json
"whatsapp": "5492941XXXXXX"
```

Formato: código de país + área sin el 0 + número sin el 15, todo junto y sin signos.
Ejemplo para un celular de Villa Regina: `5492941123456`.

Si esto queda mal, los botones de WhatsApp no abren nada.

## Subir a Vercel

Sin cuenta de GitHub:

```bash
npm i -g vercel
cd catalogo
vercel
```

Te pregunta cuatro cosas, respondé lo que viene por defecto. Al terminar te da la URL.
Para actualizar después de un cambio: `vercel --prod`.

Con GitHub: subís la carpeta a un repo, en Vercel le das "Import Project", framework
**Other**, y no toques nada más. Cada push actualiza el sitio solo.

## Agregar o editar artículos

Todo vive en `productos.json`. Para agregar uno, copiá un bloque y cambiá los campos:

```json
{
  "slug": "nombre-sin-espacios",     ← tiene que coincidir con img/nombre-sin-espacios.jpg
  "nombre": "Lo que ve el comprador",
  "categoria": "manuales",            ← uno de los id de "categorias"
  "precio": 50000,                    ← número sin puntos ni signos
  "estado": "Usado",                  ← "Usado" o "Nuevo"
  "destacado": true,                  ← opcional, lo manda arriba de todo
  "descripcion": "Un párrafo.",
  "detalle": ["Una línea", "Otra línea"]
}
```

La foto va en `img/` con el mismo nombre del slug y extensión `.jpg`.
Cuadrada, 800x800, menos de 150 KB. Si falta, la tarjeta igual se muestra.

Para borrar un artículo vendido, sacá su bloque del JSON. La foto podés dejarla.

## Qué hay que revisar

Los precios salieron de las publicaciones de Mercado Libre y Marketplace.
Verificá contra tus publicaciones antes de dar la URL, sobre todo si bajaste
alguno o si se vendió algo.

Artículos del catálogo: 29.
