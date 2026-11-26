# Memoria · Proyecto de obtención de datos y EDA

**Tema:** catálogo, precios, materiales y agotados de la marca española de streetwear **Scuffers**
**Integrantes:** _[Nombre 1]_ · _[Nombre 2]_
**Entrega:** 30/11/2026 · **Exposición:** 02/12/2026

> Documento vivo: se actualiza a medida que avanza el proyecto.

---

## 1. Elección del tema

Scuffers es una marca española de ropa streetwear que vende casi solo online y lanza su ropa por temporadas (SS / FW) y *drops*. Queremos describir de forma objetiva su catálogo: qué vende, a qué precio, de qué materiales, qué se agota y cómo lanza los productos.

La tienda usa **Shopify**, que ofrece el catálogo completo en formato JSON, y cada producto tiene una ficha HTML con la composición.

Inicialmente el proyecto comparaba tres marcas (ver *cambios de criterio*, apartado 5).

### Preguntas de investigación
1. **Catálogo:** ¿qué categorías y qué público (hombre / mujer) dominan el catálogo? ¿Cómo se reparten los precios por categoría?
2. **Agotados y precio:** ¿los productos más baratos se agotan más?
3. **Tallas:** ¿qué tallas se agotan más? ¿Cambia entre hombre y mujer?
4. **Colores:** ¿qué paleta domina? En un mismo modelo con varios colores (mismo precio), ¿qué color se agota antes?
5. **Materiales:** ¿un precio más alto se corresponde con más % de fibras naturales (algodón, lana, cuero)?
6. **Rebajas:** según las etiquetas, ¿qué productos y categorías han pasado por rebajas y a qué precio estaban?
7. **Lanzamientos:** ¿con qué ritmo publica productos la marca? ¿Hay picos por temporada? ¿Los productos más antiguos están más agotados?
8. **Outfit completo:** ¿cuánto cuesta vestirse de arriba abajo (sudadera + camiseta + pantalón + gorra)?

### Alcance
- Productos publicados en la tienda online oficial (`scuffers.com`) el día de la obtención (19/11/2026).
- No se incluyen tiendas físicas, revendedores ni datos de ventas reales (no son públicos).

---

## 2. Fuentes de datos

| Fuente | Tipo | URL | Qué aporta |
|---|---|---|---|
| Catálogo Shopify | **API JSON** | `https://scuffers.com/products.json` | Título, tipo (`product_type`), etiquetas, variantes (tallas), precio, precio tachado, disponibilidad, fechas. Cubre **todo el catálogo** (1.698 productos) |
| Ficha de producto | **Web scraping HTML** | `https://scuffers.com/products/{handle}` | **Composición** (materiales), que no viene en la API (`body_html` vacío). Muestra de 400 productos |

> Pendiente de confirmar con el profesor si `products.json` cuenta como API. Alternativa: API CDX de Wayback Machine (archive.org).

### robots.txt (consultado el 19/11/2026)
- Permite `/products/` y `/collections/`. Prohíbe `cart`, `account`, `checkout`, `orders` y URLs de colección con `sort_by` o filtros combinados. No accedemos a ninguna ruta prohibida.
- Peticiones espaciadas (3 s de pausa) para no sobrecargar el servidor.

---

## 3. Procedimiento de obtención (19/11/2026) · `notebook/01_scraping_scuffers.ipynb`

1. Exploración manual en el navegador de `products.json` y de las fichas de producto.
2. Petición a `products.json?limit=250&page=N`; 250 es el máximo de productos por página en Shopify. La página 1 devolvió 250 productos, así que el catálogo tiene más páginas.
3. Paginación hasta recibir una página vacía, con 3 s de pausa entre peticiones: 7 páginas con datos (la 8 vino vacía) y **1.698 productos** en total, sin ningún 429 (≈24 s).
4. Guardado del JSON original en `data/raw/scuffers_products_20261119.json` (≈12 MB), con la fuente y la fecha de obtención.
   - 1.698 productos únicos (sin duplicados por `id`), 8.895 variantes (tallas), publicados entre 2024 y 2026; 1.350 con al menos una talla disponible.
5. Conversión a dos tablas (sin limpiar) en `data/raw/`:
   - `scuffers_productos_20261119.csv` → 1 fila = 1 producto (id, título, handle, product_type, tags, fecha de publicación, nº de tallas, nº de imágenes).
   - `scuffers_variantes_20261119.csv` → 1 fila = 1 talla (id de producto, talla, precio, precio tachado, disponible).
6. Web scraping de las fichas `scuffers.com/products/{handle}` con `curl_cffi` + BeautifulSoup: se extrae el texto de `div.metafield-rich_text_field`. Probado con 3 productos (status 200, descripción correcta).
7. Scraping de una **muestra aleatoria de 400 productos** (`random.seed(42)`), con 3 s de pausa, guardando cada fila al momento en `data/raw/scuffers_descripciones_20261119.csv` (columnas: `handle`, `status`, `descripcion`). Celda reanudable: si se corta, salta los productos ya hechos. Resultado: **400 filas** (400 productos distintos), todas con status 200 y sin ningún 429. Solo 2 sin descripción. 389 descripciones (97 %) incluyen un porcentaje de composición ("100% cotton"…). **Ninguna indica el gramaje (GSM)**, así que esa variable no se puede analizar.

---

## 4. Dificultades encontradas

| Fecha | Problema | Causa | Solución |
|---|---|---|---|
| 19/11 | El notebook no ejecutaba celdas (pedía `ipykernel`) | VS Code usaba el Python de MSYS64, que no tenía las librerías | Cambiar el kernel a Python 3.14 |
| 19/11 | **Error 429** *Too Many Requests* al pedir `products.json` con `requests`, aunque en el navegador sí cargaba | Shopify limita el número de peticiones y detecta clientes que no son navegadores | 1) Cambiar el `User-Agent` por el de Chrome → no bastó. 2) Esperar sin hacer peticiones. 3) Usar `curl_cffi` con `impersonate="chrome"`, que imita la conexión de un navegador real → **funcionó** (status 200, 250 productos en la página 1) |
| 19/11 | La tienda de Cold Culture redirige a `/password` | Venta por *drops*: la tienda solo se abre en los lanzamientos | Uno de los motivos para centrarnos solo en Scuffers (apartado 5) |
| 26/11 | Las librerías (pandas, numpy…) habían desaparecido del ordenador del aula | Reinicio del equipo | Reinstalación con `pip install -r requirements.txt` |
| 26/11 | `KeyError` al volver a ejecutar celdas de limpieza | Una celda que borra columnas no se puede ejecutar dos veces (la columna ya no existe) | Ejecutar siempre con *Restart + Run All* |
| 26/11 | Reglas de categoría que fallaban: "Polo **Short**sleeved" contenía "shorts" y "Sweat**shirt**" contenía "shirt" | Búsqueda de palabras dentro del texto | Revisar todas las coincidencias y ordenar las reglas de la más específica a la más general |

---

## 5. Decisiones y cambios de criterio

- **Cambio de criterio: solo Scuffers (26/11).** El plan inicial comparaba Cold Culture, Scuffers y Milfshakes. Decidimos centrarnos solo en Scuffers porque _[revisar / completar motivos]_: la tienda de Cold Culture está protegida con contraseña y solo muestra el drop activo, y con el plazo de entrega preferimos analizar una marca a fondo. **Efecto:** las preguntas comparativas entre marcas se sustituyen por preguntas dentro de Scuffers (tallas, colores dentro de un mismo modelo, drops, rebajas por etiquetas); se pierde la comparación entre marcas (limitación).
- **Composición vía scraping:** en el JSON el campo `body_html` viene vacío, sin materiales. Por eso la composición se obtiene del HTML de cada ficha, y esa parte es nuestro web scraping. La descripción con la composición ("100% cotton") está en el elemento `div.metafield-rich_text_field`, en inglés.
- **Variable `grams` descartada:** vale 0 en el 82 % de las tallas y no aporta información.
- **Muestra aleatoria para el scraping (cambio de criterio):** scrapear las 1.698 fichas con 3 s de pausa llevaría ~1,5 h y cargaría mucho el servidor. Valoramos limitarnos a la ropa (~1 h), reducir la pausa (más riesgo de 429) o hacerlo de noche, y elegimos una **muestra aleatoria simple de 400 productos** (~20 min) con semilla fija (`random.seed(42)`) para que sea reproducible. **Efecto:** la pregunta sobre materiales se responde con esa muestra, no con el catálogo completo. El resto de variables (precio, categoría, disponibilidad, fechas) cubren los 1.698 productos de la API.
- **Pausas de 3 s entre peticiones** después del error 429.
- **Dos tablas (productos y variantes):** un producto tiene varias tallas con su disponibilidad; separarlas evita repetir los datos del producto en cada talla.
- **Notebooks separados:** `01` obtención (hace peticiones web), `02` limpieza y `03` EDA (solo leen archivos locales). Así se puede repetir la limpieza y el análisis sin volver a descargar nada.
- **Fecha fija (`FECHA = "20261119"`)** en la limpieza: siempre se leen los mismos archivos aunque se ejecute otro día.

---

## 6. Herramientas

- Python 3.14 + Jupyter (VS Code)
- `requests`, `curl_cffi` (peticiones HTTP)
- `beautifulsoup4` (parsear HTML)
- `re` (expresiones regulares para extraer drops, colores y composición)
- `pandas`, `numpy` (tratamiento de datos)
- `matplotlib`, `seaborn` (gráficos)
- Git + GitHub
- _[Si se menciona: asistente de IA usado como apoyo para orientación y depuración]_

---

## 7. Distribución del trabajo

| Integrante | Tareas |
|---|---|
| _[Nombre 1]_ | Obtención de datos de Scuffers… |
| _[Nombre 2]_ | … |

---

## 8. Preparación de datos · `notebook/02_limpieza.ipynb`

Los datos originales se conservan sin tocar en `data/raw/`; los preparados se guardan en `data/processed/`.

### Tablas resultantes
| Archivo | Qué es cada fila | Filas | Variables |
|---|---|---|---|
| `scuffers_productos_limpio.csv` | Un producto | 1.698 | 42 |
| `scuffers_variantes_limpio.csv` | Una talla de un producto | 8.895 | 14 |
| `scuffers_composicion_limpio.csv` | Una ficha scrapeada con su composición | 400 | 19 |
| `diccionario_variables_productos.csv` | Una variable de productos: significado, tipo, unidad, nulos | 42 | 6 |

El significado, tipo y unidad de cada variable están en `diccionario_variables_productos.csv`.

### Revisión inicial
- Sin filas duplicadas ni identificadores repetidos (`product_id`, `variant_id`, `handle`).
- Sin nulos en los datos de la API. Solo 2 descripciones scrapeadas vacías.
- `n_tallas` coincide con el nº de variantes de cada producto; no hay variantes sin producto.
- Precios sin valores a 0 ni decimales raros (todos enteros, entre 9 € y 199 €).

### Correcciones y transformaciones
| Paso | Problema | Decisión |
|---|---|---|
| Tallas | La misma talla escrita de dos formas (`M` / `MEDIUM`, `XL` / `X-LARGE`); `ONE SIZE` y `U` | Unificar: de 32 a 25 tallas distintas. `tipo_talla` distingue letra, cintura, calzado, anillo y única (el `40` puede ser pantalón o zapatilla) |
| Categoría | `product_type` con 115 valores | Agrupar por palabras clave en 15 categorías + `publico` (Hombre / Mujer) + `gama` (Premium / Standard / Basic) |
| Errores de la tienda | 11 productos mal clasificados por Scuffers (una falda como *Longsleeve*, bolsos como *Pants* o *T-Shirt*, polos como *Top*…) | Corrección manual por título exacto, documentada en el notebook |
| Títulos | 2 con espacios invisibles / dobles | Normalizar espacios |
| Packs | 40 packs de varias unidades (precio no comparable) | Se marcan con `es_pack`, no se eliminan |
| No ropa | Un monopatín y un perfume | Categoría `otros` |
| Precio tachado | Igual al precio en las 8.895 variantes → hoy no hay descuentos | Se elimina; las rebajas se estudian con las etiquetas |
| Fechas | Texto con dos zonas horarias (+01:00 / +02:00) | Fecha en hora de Madrid; se derivan año, mes, año-mes y días publicado |
| Temporada y drop | En las etiquetas, escritos de muchas formas (`drop 7 fw26`, `d7 ss26`, `drop vi ss25`…) | Se unifican (`SS26-D07`). Temporada de la etiqueta; si falta (180), se deduce de la fecha. `published_at` a veces es una re-publicación (65 productos SS25 con fecha de otoño) |
| Stock | Disponibilidad por talla | `pct_agotado` y `agotado_total` por producto |
| Color y modelo | El color solo está en el título | Diccionario de colores → `color`, `tono`; `modelo` = título sin colores (477 modelos con varios colores) |
| Rebajas | Historial solo en etiquetas | `rebajado_ss26` (True / False / vacío si se publicó después), `rebaja_max_pct`, `last_units`, `outlet`… |
| Composición | Texto libre en inglés con forros, suelas y altura del modelo | Se extrae el bloque principal y se traduce a fibras (% algodón, % natural, % sintético). **3 fichas con errores de la tienda** (suman 82 %, 104 % y 76 %) se marcan como no válidas, sin corregir |

### Nulos que se mantienen (no se imputan)
| Variable | Nulos | Motivo |
|---|---|---|
| `gama` | 896 | La tienda solo la indica en algunos tipos |
| `corte` | 1.425 | Solo ~16 % de productos lo indican en las etiquetas |
| `color` | 68 | El título no tiene ninguna palabra de color |
| `drop` | 558 | Sin etiqueta de drop numerado |
| `rebajado_ss26` | 328 | Publicados después de las rebajas de verano 2026 |
| composición | 1.309 | Solo 400 fichas scrapeadas; 14 sin composición válida |

Imputar estos valores sería inventar información: "no consta" no equivale a "no".

## 9. EDA · `notebook/03_eda.ipynb`
_[En curso: punto 4]_

## 10. Relaciones entre variables y conclusiones
_[Pendiente: punto 5]_

## 11. Limitaciones
- Los datos son una foto del catálogo el 19/11/2026; el stock y los precios cambian a diario.
- Solo vemos lo que sigue publicado: las temporadas antiguas están incompletas (la tienda retira productos).
- "Agotado" es binario (sí / no por talla): no sabemos unidades en stock ni ventas. Agotarse puede deberse a éxito o a poca producción.
- No hay descuentos activos el día de la descarga; las rebajas se estudian solo por etiquetas, y "up to X %" es el máximo anunciado, no el descuento real.
- Composición solo para una muestra de 400 productos y sin gramaje.
- "Man" es la línea principal de la tienda, no necesariamente ropa solo de hombre.
- Al estudiar una sola marca no hay comparación con la competencia.
