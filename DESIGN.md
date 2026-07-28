# DESIGN.md — Jairo Watts | Fine Art

> Generado a partir de: perfil de Instagram @jwatts_art, grid de publicaciones, captions completos de 2 posts, texto curatorial del sitio web, y páginas de galería con precios (todo vía capturas de pantalla).
> **[CONFIRMADO]** = viene textual de tus capturas. **[ESTIMADO]** = lectura visual aproximada, sin forma de sacar el hex/fuente exacta de una imagen comprimida — verifícalo contra tu archivo de logo original si quieres precisión absoluta.

---

## 1. Identidad básica

| Campo | Valor |
|---|---|
| Nombre de marca | **Jairo Watts \| Fine Art** [CONFIRMADO] |
| Usuario Instagram | @jwatts_art [CONFIRMADO] |
| Sitio web | jairowatts.com [CONFIRMADO] |
| Ubicación | Cartagena de Indias / Barranquilla, Colombia [CONFIRMADO] |
| Título honorífico que usa para sí mismo | "el maestro Jairo Watts" (en textos de obra, tercera persona) [CONFIRMADO] |
| Modelo de negocio | Obra original (óleo/acrílico sobre lienzo) + merchandising: tote bags, réplicas en canvas, suéteres [CONFIRMADO] |

---

## 2. Paleta de colores

| Color | Hex | Uso | Estado |
|---|---|---|---|
| Negro carbón (fondo base) | `#0A0A0A` | Fondo de web e Instagram, navbar | **[CONFIRMADO]** (theme-color del sitio) |
| **Dorado champán** | **`#C9A227`** | Logo, "Jairo Watts", botón "ENCARGAR OBRA", precios, bordes, tabs activos | **[CONFIRMADO — decisión de rebranding, 28 jul 2026]** reemplaza al dorado estimado anterior |
| Blanco / hueso | `~#F5F5F0` | Texto de menú, títulos, cuerpo de captions | [ESTIMADO] — sigue pendiente de confirmar con inspector/CSS Peeper |
| Gris cálido apagado | `~#8A8A85` | Tab inactivo ("Historia de la obra"), texto secundario | [ESTIMADO] |

**Paleta pictórica (dentro de las obras, no de marca):** ocre/terracota de fachadas coloniales, azul cielo y azul noche, dorado de faroles, y en la serie "Mariposas" un estallido cromático (azules, naranjas, fucsias) que contrasta deliberadamente con el resto de tu marca, minimalista y oscura.

---

## 3. Tipografía

| Elemento | Fuente | Estado |
|---|---|---|
| Logo "Jairo Watts" / títulos ("Historia de la obra", "Texto curatorial") | **Playfair Display** (peso 500/700) | **[CONFIRMADO — decisión de rebranding, 28 jul 2026]** |
| Menú, botones, precios, texto de cuerpo | **Montserrat** (peso 400/500) | **[CONFIRMADO — decisión de rebranding, 28 jul 2026]** |

Ambas son fuentes de Google Fonts, gratuitas y fáciles de implementar:
```html
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@500;700&family=Montserrat:wght@400;500&display=swap" rel="stylesheet">
```
```css
.logo, h1, h2, h3 { font-family: 'Playfair Display', serif; }
body, nav, button, .precio { font-family: 'Montserrat', sans-serif; }
```

---

## 4. Estilo visual

- Galería oscura minimalista: fondo negro, marcos blancos, mockups de interiores reales (banco, flores) para mostrar la obra en contexto de decoración.
- Presentación comercial completa: cada obra tiene precio en COP con referencia en USD, año, número de edición, y línea de "Souvenirs" (tote bag, suéter, réplica) — es una marca que vende tanto la pieza única como el merchandising derivado.
- Motivos recurrentes: arquitectura colonial de Cartagena (Torre del Reloj, Plaza de los Coches, Plaza de la Aduana), reflejos de lluvia, coches de caballos, mariposas y movimiento/danza, atardeceres.
- Colecciones nombradas: **"Reflejos"** es una colección confirmada (agrupa las obras de escenas coloniales con reflejo de agua). [CONFIRMADO]
- Participación activa en circuito de galerías y exposiciones colectivas (La Aduana, Alianza Francesa de Barranquilla, curadurías externas como "Colectivo Correa Art") — no es solo venta directa, hay presencia institucional/curatorial real.

---

## 5. Tono de voz — ahora con evidencia sólida

Identifiqué **dos registros distintos y consistentes**, cada uno con su propia voz:

### A) Voz de anuncio de obra / disponibilidad (mixta 1ª/3ª persona)
Ejemplo real [CONFIRMADO]:
> "Luz y Memoria: 'DISPONIBLE' La Torre del Reloj en Cartagena de Indias según Jairo Watts"

Luego pasa a tercera persona reverente: *"el maestro Jairo Watts captura con maestría este ícono del arte colonial y lo transforma en un poema visual de reflejos, texturas y color."*

Características:
- Se refiere a sí mismo en tercera persona como "el maestro Jairo Watts" o simplemente "Watts".
- Palabra "DISPONIBLE" en mayúsculas para marcar estado de venta.
- Siempre incluye ficha técnica: medida exacta (150 cm x 100 cm), técnica (acrílico/óleo sobre lienzo), colección a la que pertenece.
- Enmarca la obra en contexto histórico/cultural de Cartagena ("piedras centenarias", "galeones y libertadores", "heroica Cartagena de Indias").

### B) Voz de invitación / evento (primera persona, cálida)
Ejemplo real [CONFIRMADO]:
> "Con mucha emoción quiero invitarlos a acompañarme en una nueva experiencia artística... Me sentiría muy feliz de contar con su compañía en esta noche especial y compartir con ustedes una obra creada desde la pasión y el amor por el arte."

Características:
- Primera persona genuina, sin intermediar con "el maestro".
- Trato formal: **"ustedes"** (no "vosotros", registro formal latinoamericano/colombiano).
- Vocabulario emocional explícito: "con mucha emoción", "me sentiría muy feliz", "el honor de participar".
- Siempre da datos logísticos completos: lugar, fechas, horario, curaduría.

### C) Voz curatorial (sitio web, exclusivamente descriptiva/literaria)
El texto curatorial de "Sinfonía de mariposas en la Serrezuela" [CONFIRMADO] es notablemente más literario que cualquier caption de Instagram: prosa larga, metafórica, en tercera persona sobre la obra (no sobre el artista), con frases como *"todo en el cuadro parece estar en proceso de convertirse en otra cosa, congelado justo a mitad de camino"*. Este texto describe composición, simbolismo y técnica con vocabulario casi de crítico de arte — mucho más denso que el copy de Instagram.

**Conclusión importante:** no es un tono único — es un **artista que cambia de registro según el canal**: Instagram mezcla anuncio comercial + invitación emocional; la web tiene espacio para ensayo curatorial completo. Si vas a generar contenido nuevo, hay que preguntar primero para qué canal es.

---

## 6. Frases y patrones que usas [CONFIRMADO]

- "Con mucha emoción quiero invitarlos..."
- "Tendré el honor de participar..."
- "Me sentiría muy feliz de contar con su compañía..."
- "el maestro Jairo Watts" / "según Jairo Watts" (autorreferencia en tercera persona)
- "DISPONIBLE" en mayúsculas para marcar estado
- "poema visual de reflejos, texturas y color"
- "la pasión y el amor por el arte"
- Ficha técnica siempre presente: dimensiones + técnica + colección
- Trato formal "ustedes"
- Nombres de obra descriptivos y largos, casi un verso: "Plaza de la Aduana y la Silueta de San Pedro Claver"

## 7. Frases / elementos que NO usas [ahora con más evidencia, sigue siendo parcialmente inferido]

- **Sin emojis** — ninguno de los captions o textos revisados usa emojis. [Razonablemente confirmado con la muestra vista, aunque no es 100% exhaustivo]
- **Sin hashtags visibles** en los posts analizados.
- Sin jerga informal ni abreviaturas ("q", "xq", "tmb").
- Sin "tú/vos" — usas consistentemente el "ustedes" formal, ni una vez informal.
- Sin lenguaje de urgencia agresiva tipo "¡Solo por hoy!" o "¡Última oportunidad!" — el llamado a la acción es siempre emocional/relacional, no de escasez.

---

## 8. Brechas que aún quedan

1. **Hex exacto del blanco/hueso actual** → si decides no tocarlo, confírmalo con CSS Peeper o el inspector del navegador.
2. **Implementación real del rebranding** → el dorado `#C9A227` y las fuentes Playfair Display/Montserrat están decididos aquí, pero falta aplicarlos en el CSS del sitio y en las plantillas de Instagram/Canva que uses.
3. Tono de voz y frases ya están confirmados con evidencia real.

## 9. Decisiones de rebranding (28 julio 2026)

| Elemento | Antes | Ahora |
|---|---|---|
| Dorado de marca | Estimado, rango #B8860B–#D4AF37 | **`#C9A227` (dorado champán)** — definido |
| Tipografía de logo/títulos | Estimada (familia Playfair/Cormorant) | **Playfair Display** — definida |
| Tipografía de menú/cuerpo | Estimada (familia Montserrat/Poppins) | **Montserrat** — definida |

---

## 10. Guía de carruseles para Instagram

> Estándar definido el 28 de julio de 2026, a partir de mock-ups probados para la obra "Luz y Memoria" (Colección Reflejos). Aplica a cualquier obra futura.

### 10.1 Estructura narrativa (4 slides estándar)

| Slide | Función | Contenido |
|---|---|---|
| 1 — Portada | Presentar la colección y el título poético de la obra | Etiqueta de colección (arriba) + título de la obra (centro, grande) |
| 2 — Gancho narrativo (parte 1) | Fragmento del texto curatorial, tono literario | Primera mitad de la historia/contexto de la obra |
| 3 — Gancho narrativo (parte 2) | Continúa el fragmento, remata la idea | Segunda mitad, cierre poético del concepto |
| 4 — Ficha técnica y cierre | Datos concretos + llamado a la acción suave | Técnica, medidas, colección, estado ("DISPONIBLE"), CTA sin urgencia agresiva |

Se puede extender a 5-6 slides para obras con más historia, repitiendo el patrón slides 2-3 (fragmento narrativo) tantas veces como haga falta antes de llegar siempre al cierre con ficha técnica.

### 10.2 Los tres tratamientos tipográficos (alternar, nunca repetir en slides consecutivos)

**A) Contraste dramático**
- Etiqueta pequeña arriba: Montserrat, 11px, mayúsculas, `letter-spacing: 3px`, color dorado `#C9A227`
- Palabra protagonista: Playfair Display italic bold, 56-64px, dorado
- Frase secundaria debajo: Cormorant Garamond italic, 20-24px, blanco hueso `#F5F5F0`
- Uso recomendado: portadas y cierres

**B) Capitular editorial (drop cap)**
- Línea dorada fina (26px x 1px) como separador superior
- Primera letra del fragmento: Playfair Display bold, 56-64px, dorado, `float: left`
- Resto del texto: Marcellus, 14-15px, `line-height: 1.6`, blanco hueso
- Uso recomendado: slides de fragmento narrativo, efecto "página de libro de arte"

**C) Toque de firma en script**
- Etiqueta pequeña arriba: Cinzel, 10px, mayúsculas, `letter-spacing: 3px`, dorado
- Cuerpo de texto: Bodoni Moda italic, 15px, blanco hueso
- Una palabra clave destacada en script: Parisienne, 30-36px, dorado, sin mayúsculas
- Uso recomendado: slides de fragmento narrativo con una palabra emocional/central que merece resaltarse (ej. "reflejos", "pasión", "memoria")

### 10.3 Regla de alternancia

**Nunca uses el mismo tratamiento en dos slides consecutivos.** Ejemplo de secuencia de 4 slides:
1. Portada → Tratamiento A
2. Fragmento 1 → Tratamiento B
3. Fragmento 2 → Tratamiento C
4. Cierre → Tratamiento A (o mezcla A+ficha técnica en Montserrat)

Esto da sensación de dinamismo al deslizar, sin romper coherencia de marca porque el negro `#0A0A0A`, el dorado `#C9A227` y las mismas 5 familias tipográficas (Playfair Display, Cormorant Garamond, Cinzel, Bodoni Moda, Marcellus, Parisienne, Montserrat) se mantienen constantes en todos los tratamientos.

### 10.4 Paleta y fuentes de la guía de carruseles

| Rol | Valor |
|---|---|
| Fondo | `#0A0A0A` |
| Acento dorado | `#C9A227` |
| Texto principal | `#F5F5F0` |
| Texto secundario/paginador | `#8A8A85` |
| Fuentes serif "artísticas" | Playfair Display, Cormorant Garamond, Cinzel, Bodoni Moda, Marcellus |
| Fuente script (uso puntual, una palabra) | Parisienne |
| Fuente sans (etiquetas, ficha técnica) | Montserrat |

Todas son Google Fonts gratuitas:
```html
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,700;1,700&family=Cormorant+Garamond:ital,wght@1,500&family=Cinzel:wght@500&family=Bodoni+Moda:ital,wght@1,500&family=Marcellus&family=Parisienne&family=Montserrat:wght@400;500&display=swap" rel="stylesheet">
```

### 10.5 Plantilla de caption (según el propósito del carrusel)

**Anuncio de obra disponible** (registro "maestro Jairo Watts", tercera persona reverente):
```
[Nombre de la obra]: "DISPONIBLE" — [elemento icónico] en [lugar] según Jairo Watts.

[1-2 frases de contexto histórico/cultural]. En "[nombre de la obra]", el maestro Jairo Watts
[verbo: captura/transforma/convierte] [el tema] en un poema visual de [elementos: reflejos,
texturas y color / lo que aplique].

[Técnica] sobre lienzo, [medidas] — Colección [nombre].
```

**Invitación a exposición** (primera persona, cálido, "ustedes" formal):
```
[Lugar del evento], [Ciudad]
Del [fecha inicio] al [fecha fin]
Horario de atención: [horario]
Curaduría: [nombre curador/colectivo, si aplica]

Con mucha emoción quiero invitarlos a acompañarme en [nombre/descripción de la experiencia].
Tendré el honor de participar en [nombre de exposición], que se realizará en [lugar] el
[fecha], en el marco de [contexto si aplica].

[1-2 frases sobre lo que representa el espacio/evento]. Me sentiría muy feliz de contar con
su compañía y compartir con ustedes una obra creada desde la pasión y el amor por el arte.
```

### 10.6 Ejemplo completo de referencia: "Luz y Memoria"

| Slide | Tratamiento | Texto |
|---|---|---|
| 1 | A | "COLECCIÓN REFLEJOS" / **Luz** / *y memoria* |
| 2 | B | **E**n el corazón del centro histórico de Cartagena, las piedras centenarias susurran historias de galeones y libertadores. |
| 3 | C | "CARTAGENA DE INDIAS" / Watts transforma este ícono en un poema visual de *reflejos* (script), texturas y color. |
| 4 | A | "OBRA" / **Disponible** / Acrílico sobre lienzo · 150 x 100 cm · Colección Reflejos / Escríbeme para más información |

Nunca uses regla en solitario para textos y hashtags que no correspondan con tu tono ya confirmado (sin emojis, sin hashtags, sin urgencia agresiva, trato formal "ustedes") — la guía de carruseles hereda todas las reglas de tono de las secciones 5, 6 y 7 de este documento.

---

## 11. Transiciones y continuidad entre slides

> Esto es lo que hace que el carrusel se sienta "una sola pieza" aunque cada slide use un tratamiento tipográfico distinto (sección 10.2). Son reglas de posición y ritmo, no de animación — el objetivo es que el ojo no se pierda al deslizar.

### 11.1 Anclas visuales fijas (nunca se mueven de slide a slide)

| Elemento | Posición fija | Por qué funciona |
|---|---|---|
| Logo/marca (círculo + "JAIRO WATTS") | Esquina superior izquierda, mismo tamaño exacto | El ojo encuentra el mismo punto de partida en cada slide, sin importar qué tan distinto sea el tratamiento tipográfico del resto |
| Paginador ("1 / 4", "2 / 4"...) | Esquina inferior, misma línea base | Da ritmo de lectura y le confirma al espectador cuánto falta — ancla inferior que "cierra" cada slide igual que el logo lo "abre" |
| Línea dorada fina (26px x 1px) | Aparece siempre justo debajo del logo o encima del bloque de texto principal | Actúa de separador visual constante entre "zona de marca" y "zona de contenido", sin importar el tratamiento (A, B o C) |

**Regla práctica:** define estas tres posiciones en píxeles/porcentaje una sola vez y reutilízalas en Canva/Figma como capas bloqueadas ("locked layers") que copias de slide a slide — así nunca se desalinean por accidente.

### 11.2 Técnica del "cliffhanger" textual

Corta el fragmento narrativo justo antes de resolver la idea, para que el espectador sienta el impulso de deslizar:

- Slide 2 termina en: *"...las piedras centenarias susurran historias de galeones y libertadores."* → deja la curiosidad en "¿qué se alza ahí?"
- Slide 3 resuelve: *"Allí se alza la Torre del Reloj, transformada en un poema visual..."*

Nunca cierres una idea completa al final de un slide de fragmento narrativo (2 o 3) — el cierre completo de la idea solo pasa en el último slide (ficha técnica).

### 11.3 Continuidad cromática (color bleed)

Si vas a insertar fragmentos de la obra real (fotos, no solo texto sobre negro) dentro del carrusel:
- Usa un recorte del mismo tono dominante de la pintura como acento de color en el slide de texto que la precede o la sigue (ej. si la obra tiene un cielo azul-violeta al atardecer, ese mismo tono puede aparecer como línea o borde sutil en el slide de texto vecino).
- Nunca reemplaces el dorado `#C9A227` como acento de marca — el color de la obra se usa como detalle puntual, no como reemplazo de la paleta de marca.

### 11.4 Dirección de lectura

- El swipe en Instagram va de derecha a izquierda — el paginador y cualquier flecha o indicador de "continúa" deben apuntar visualmente hacia la izquierda o simplemente ser neutros (nunca apuntar a la derecha, contradice la dirección real del gesto).
- Evita texto justificado a la derecha en los fragmentos narrativos — el alineado a la izquierda refuerza la dirección natural de lectura y de swipe.

### 11.5 Si conviertes el carrusel en Reel/video (transición animada real)

- **Crossfade suave, 250-400ms** entre slides — es la única transición que no compite con la estética minimalista de galería.
- Evita zoom, glitch, deslizamiento con rebote o transiciones "de moda" (whip pan, flash blanco) — no encajan con el tono poético/curatorial de la marca.
- Si usas texto animado, que aparezca con fade-in simple (sin rebote ni escritura letra por letra tipo máquina de escribir) — mantiene la elegancia del tratamiento tipográfico ya definido.

---

## 12. Dirección cinematográfica

> Lectura del documento completo desde la perspectiva de dirección de fotografía y guion, hecha el 28 de julio de 2026. El objetivo: que cada carrusel se sienta como una escena de una misma obra mayor, no como un catálogo de venta con estética bonita.

### 12.1 Diagnóstico: lo que ya funciona como cine

- **Claroscuro real, no decorativo.** La combinación `#0A0A0A` + `#C9A227` es la misma lógica lumínica de Caravaggio o de la fotografía de Roger Deakins: luz dorada emergiendo de la oscuridad. Es la decisión más fuerte del branding — no tocar.
- **Voz en off de documental de autor.** El registro curatorial (sección 5C) — *"todo en el cuadro parece estar en proceso de convertirse en otra cosa, congelado justo a mitad de camino"* — ya funciona como narración de documental. Es el registro más infrautilizado del contenido actual.

### 12.2 El leitmotiv visual que falta centralizar: el reflejo

El agua y el reflejo aparecen dispersos por toda tu obra: la colección "Reflejos", la lluvia y los charcos de Cartagena, y hasta la raíz de "Watts" evoca agua. Un motivo tan presente merece ser deliberado y no accidental.

**Regla:** cada carrusel debe abrir o cerrar con un fragmento visual de reflejo (agua, ventana, charco, vidrio) — igual que un director usa la simetría (Wes Anderson) o el contraluz (Malick) como firma reconocible en toda su filmografía. Esto es una firma de autor, no solo un elemento decorativo puntual.

### 12.3 El "establishing shot" que falta en la portada

En cine, el plano de apertura no solo presenta el título — presenta el mundo. La portada actual (Tratamiento A, sección 10.2) es solo tipografía sobre negro: funciona, pero le falta profundidad de campo real.

**Regla nueva para el slide 1:** antes o detrás del bloque tipográfico, incluir un fragmento recortado y oscurecido de la obra real (no la pieza completa, un detalle casi abstracto — una esquina de fachada, un reflejo, una textura de pincelada) a baja opacidad o muy oscurecido detrás del texto dorado. El texto sigue siendo protagonista; la imagen da mundo.

### 12.4 Textura sonora sugerida (aunque el contenido sea estático)

Escribir pensando en lo que se "oye" en la escena obliga a un texto con más cuerpo, incluso si el carrusel no lleva audio.

**Ejercicio para cada obra nueva:** antes de escribir el fragmento narrativo (slides 2-3), responde: ¿qué se oye en esa escena? Ejemplos para "Luz y Memoria": el eco de un patio colonial, el paso lejano de un coche de caballos, el goteo de la lluvia en el charco que refleja la Torre del Reloj. Esa textura sonora, aunque no se publique como audio, debe filtrarse al lenguaje del texto (verbos y sustantivos ligados a sonido: "susurran", "eco", "silencio").

### 12.5 El desenlace emocional que falta en el cierre

El slide 4 actual resuelve el lado **comercial** (ficha técnica, precio) pero no cierra el lado **emocional** que abrió el slide 1. Un guion de tres actos necesita las dos resoluciones, no solo una.

**Regla nueva:** antes de la ficha técnica en el slide de cierre, agregar una línea corta de cierre poético que devuelva la emoción de apertura — no repetir el título, sino completar el sentimiento. Ejemplo aplicado a "Luz y Memoria":

> *"La lluvia se fue, pero la Torre se queda."*
>
> Acrílico sobre lienzo · 150 x 100 cm · Colección Reflejos

### 12.6 Carrusel "Luz y Memoria" con dirección cinematográfica aplicada

| Slide | Tratamiento | Función dramática | Contenido actualizado |
|---|---|---|---|
| 1 | A | Establishing shot | Fragmento oscurecido de la Torre del Reloj reflejada en el charco, detrás del texto "Luz / y memoria" |
| 2 | B | Planteamiento (con textura sonora) | "En el corazón del centro histórico de Cartagena, donde el eco de los coches de caballos aún resuena entre piedras centenarias..." |
| 3 | C | Nudo / resolución visual | "...se alza la Torre del Reloj, transformada en un poema visual de *reflejos*, texturas y color." |
| 4 | A | Desenlace emocional + comercial | "La lluvia se fue, pero la Torre se queda." / Acrílico sobre lienzo · 150 x 100 cm · Colección Reflejos |

### 12.7 Frase de dirección para recordar el criterio general

*"Cada obra es una escena de un mismo largometraje sobre el reflejo entre lo que fue Cartagena y lo que Watts elige recordar de ella — y cada carrusel es un tráiler de esa escena, no un catálogo de venta que se disfraza de arte."*

---

*Documento vivo — actualízalo si cambias de colección, canal o estilo de copy.*
