# Alta Gama — Catálogos

Página web sencilla de la boutique **Alta Gama** para mostrar los catálogos en PDF.
Los clientes entran desde el celular o el computador, ven los catálogos organizados
por categorías y abren el que quieran. Incluye un botón de WhatsApp para contacto.

🔗 **Sitio en vivo:** https://alttagama.netlify.app

---

## ¿Qué contiene esta carpeta?

| Archivo | Para qué sirve |
|---|---|
| `index.html` | La página que ven los clientes. No hace falta tocarla. |
| `datos.js` | El archivo que controla todo: nombre, WhatsApp, categorías y catálogos. **Aquí se hacen los cambios.** |
| `logo.png` | El logo de Alta Gama. |
| `camisas.pdf`, `gafas.pdf`, etc. | Los catálogos en PDF. |
| `camisas.jpg`, `gafas.jpg`, etc. | Las portadas (imagen de la primera página de cada catálogo). |

---

## ¿Cómo se ve organizado?

- **Ropa:** Camisas, Pantalones
- **Accesorios:** Gafas, Relojes, Gorras

---

## Cómo hacer cambios (sin ser técnico)

Todos los cambios se hacen en el archivo **`datos.js`**, que se abre con el Bloc de
notas o cualquier editor de texto. Cada catálogo es una línea como esta:

```
{ "id": "camisas", "nombre": "Camisas", "categoria": "Ropa", "pdf": "camisas.pdf", "portada": "camisas.jpg", "publicado": true }
```

**Cambiar un PDF (precios nuevos o prendas nuevas):**
Pon el PDF nuevo en la carpeta con el **mismo nombre** (por ejemplo `camisas.pdf`),
reemplazando el anterior. No hace falta tocar nada más.

**Agregar un catálogo:**
Copia una línea, pégala dentro de la lista de catálogos, cámbiale el nombre, la
categoría y el archivo, y pon el PDF en la carpeta.

**Crear una categoría:**
Agrégala a la lista de categorías, por ejemplo:
`"categorias": ["Ropa", "Accesorios", "Calzado"]`

**Ocultar un catálogo:** cambia `"publicado": true` por `"publicado": false`.

**Eliminar un catálogo:** borra su línea.

> 💡 Si en `"portada"` dejas las comillas vacías (`"portada": ""`), la tarjeta se
> muestra con un diseño dorado con el nombre, sin necesidad de imagen.

---

## Cómo publicar los cambios

La página está alojada gratis en **Netlify**. Para que los cambios se vean en internet:

1. Comprime toda la carpeta en un archivo `.zip`.
2. Entra a [Netlify](https://app.netlify.com), abre el sitio **alttagama**.
3. Ve a la pestaña **Deploys** y arrastra el `.zip` a la zona de "drag and drop".
4. Espera unos segundos. ¡Listo! El enlace público sigue siendo el mismo.

Si no ves los cambios, refresca la página con **Ctrl + Shift + R**.

---

## Datos rápidos

- **Marca:** ALTA GAMA — *Moda que marca la diferencia*
- **WhatsApp:** 573206609109
- **Hosting:** Netlify (gratis)
- **Estilo:** negro con dorado, elegante

---

*Cualquier cambio grande (nuevas portadas, reorganizar categorías, rediseño) se puede
pedir a un asistente de IA para que deje el `.zip` listo para subir.*
