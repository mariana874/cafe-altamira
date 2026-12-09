# Reto · Página de catas `eventos.html` (5.0)

Café Altamira organiza catas de café y necesita una página para anunciarlas e
inscribir a los asistentes. Créala **desde cero** en `eventos.html`, reutilizando
`css/estilos.css`. El verificador **no** revisa esta página: tú escribes tu propia
lista de verificación y demuestras que se cumple.

## Lo que debe tener la página

1. Mismo encabezado y navegación que `index.html` (con un enlace a `eventos.html`
   en las dos páginas y `aria-current="page"` en el de la página actual), enlace
   "Saltar al contenido", `<main>` y `<footer>`.
2. Un único `<h1>` y encabezados sin saltos de nivel.
3. **3 catas** como `<article>`, cada una con `<h3>`, una fecha en
   `<time datetime="2026-11-20T16:00">`, cupos y precio.
4. Un **formulario de inscripción** con:
   - nombre y correo con `<label>` asociado y `required`;
   - la cata elegida como grupo de `radio` dentro de `<fieldset>` con `<legend>`;
   - una casilla "Acepto el tratamiento de datos" (`checkbox` con su `label`);
   - `<button type="submit">`.
5. Al menos una imagen con `alt` descriptivo y una decorativa con `alt=""`.

## Lo que debes entregar

- `eventos.html` funcionando y enlazada desde `index.html`.
- En este mismo archivo, debajo de **Mi lista de verificación**, escribe **5 o más**
  verificaciones propias con el formato Dado / cuando / entonces y marca `[x]` las
  que comprobaste. Ejemplo:
  `- [x] Dado que estoy en el formulario, cuando presiono Tab, entonces paso por nombre, correo, cada cata y el botón, en ese orden.`
- Captura de Lighthouse (pestaña Accesibilidad) de `eventos.html` con **90 o más**,
  guardada como `evidencias/lighthouse-eventos.png`.
- `node verificar.js` sigue en 40/40 (no rompiste lo guiado).

## Rúbrica

| Criterio | Valor |
|---|---|
| Estructura semántica: landmarks, h1 único, orden de encabezados, `article` + `time` | 1.5 |
| Formulario accesible: labels, `fieldset`/`legend`, `required`, botón real, uso con teclado | 1.5 |
| Lista de verificación propia (5+, Dado/cuando/entonces) y captura de Lighthouse ≥ 90 | 1.0 |
| `index.html` sigue en 40/40 y la navegación entre páginas funciona | 1.0 |
| **Total** | **5.0** |

---

## Mi lista de verificación

- [x] Dado que abro Eventos, cuando reviso el HTML, entonces veo un enlace para saltar directamente al contenido principal.
- [x] Dado que reviso las catas, cuando leo cada artículo, entonces encuentro su título, fecha, cupos y precio.
- [x] Dado que reviso los datos de contacto del formulario, cuando comparo las etiquetas con los campos, entonces cada etiqueta coincide con el id de un campo obligatorio.
- [x] Dado que reviso la selección de una cata, cuando inspecciono sus opciones, entonces están agrupadas en un fieldset con un legend.
- [x] Dado que reviso las imágenes, cuando leo sus atributos alt, entonces la finca tiene una descripción y el grano decorativo tiene alt vacío.
- [x] Dado que reviso la navegación, cuando comparo ambas páginas, entonces cada menú enlaza a la otra página y señala la página actual.
- [ ] Dado que uso el formulario con el teclado, cuando recorro los controles, entonces puedo completar la inscripción con el foco visible.
- [ ] Dado que analizo Eventos con Lighthouse, cuando consulto Accesibilidad, entonces obtengo 90 o más y guardo la captura solicitada.
