# AGENTS.md — Normas y procedimientos de TRDR · 1.º ESO

> **Versión de estas normas:** 1.2.0  
> **Última actualización:** 03/12/2026  
> **Estado:** Documento vivo.

## 1. Finalidad

Este repositorio reúne materiales de Taller de Relaciones Digitales Responsables para alumnado de 1.º ESO (aproximadamente 12–13 años). Antes de cualquier cambio, leer este archivo, el README y los contenidos afectados. Adoptar la organización y el flujo de trabajo de [digitaliza4](https://github.com/bitschips/digitaliza4/blob/main/AGENTS.md), sin importar su temario ni su nivel de dificultad. Mantener el proyecto genérico, sin referencias institucionales innecesarias.

## 2. Referencias visuales obligatorias

El docente ha aprobado expresamente el estilo de los PDF existentes:
- [Dispositivos digitales](materiales/01-dispositivos-digitales/Dispositivos_Digitales_1ESO.pdf).
- [Del cerebro al código](materiales/02-del-cerebro-al-codigo/Del_Cerebro_Al_Codigo_1ESO.pdf).

Antes de diseñar una plantilla o regenerar una presentación, abrir y renderizar ambos PDF, observar portada, composición, ilustraciones, tipografía, colores, densidad de texto y secuencia de explicaciones. Usarlos como referencia principal y preservar sus cualidades didácticas; modernizar de forma gradual, sin sustituir el estilo por una plantilla empresarial o una copia de las diapositivas de 4.º ESO. Si no pueden visualizarse, informar de la limitación y no afirmar que se ha reproducido su diseño. Conservar los PDF y PPTX originales hasta validar las nuevas versiones.

Los Markdown actuales muestran un enfoque basado en definiciones breves, dispositivos cotidianos, analogías (preparar una tostada para explicar algoritmos), ejemplos de código pequeños, pasos concretos, errores frecuentes, retos y repaso. Preservar ese enfoque.

## 3. Estilo visual y pedagógico de futuras presentaciones

Estas pautas concretan la modernización propuesta; ajustar detalles al comprobar los PDF originales.

- Diseñar como material educativo visual para adolescentes, con aspecto de cómic o libro ilustrado contemporáneo cuando ayude, no infantilizar ni utilizar decoración corporativa.
- Una idea principal por diapositiva. Titulares breves, preguntas que despierten curiosidad, lenguaje sencillo y ejemplos de casa, aula, videojuegos y dispositivos familiares.
- Priorizar ilustraciones grandes, esquemas, viñetas narrativas, secuencias de pasos, comparaciones visuales y tarjetas de conceptos. Combinar texto e imagen en una misma diapositiva cuando resulte natural; usar diapositivas independientes de imagen cuando el esquema lo requiera.
- Preferir formato panorámico 16:9 en nuevas presentaciones, respetando las proporciones de las referencias durante su revisión. Como orientación: títulos de 32–44 pt y texto de 22–28 pt, ajustados para proyección, sin reducir letra para encajar párrafos.
- Usar tipografía sans serif legible, paleta alegre y limitada con contraste suficiente, espacios generosos, contornos claros y esquinas suaves. Reservar colores de acento para conceptos, flechas y llamadas de atención; no abusar de adornos.
- Mantener coherencia gráfica entre temas, pero permitir variar composición y ritmo. Evitar diapositivas que solo reproduzcan listas extensas de Markdown.
- Explicar primero con un ejemplo familiar, después introducir el término técnico, mostrar cómo funciona y cerrar con una pregunta breve o reto de comprensión. Los enunciados completos de actividades van aparte.
- Para programación: presentar instrucciones y algoritmos con escenas cotidianas, código monoespaciado grande, pocas líneas, resultado visible, pasos numerados y ejemplos de errores corregidos. No presuponer conocimientos técnicos.
- Incluir portada, objetivos sencillos, desarrollo gradual, ejemplos y cierre de repaso; versión y fecha discretas en portada o pie.
- Revisar visualmente todas las páginas exportadas: sin texto cortado, solapamientos, imágenes deformadas, iconos ilegibles ni diferencias de significado entre formatos.

## 4. Estructura común y migración sin pérdidas

Estructura objetivo, equivalente a digitaliza4:

```text
trdr-1/
  README.md
  AGENTS.md
  temas/
    tema-01-dispositivos-digitales/
      tema-01.md
      img/
      presentaciones/
        tema-01.html
        tema-01-dispositivos-digitales.pptx
        tema-01-dispositivos-digitales.pdf
        manifest.json
      actividades/
        README.md
      videos/
        README.md
    tema-02-del-cerebro-al-codigo/
      ...
  scripts/
  .github/workflows/
```

- Actualmente los dos temas se encuentran en `materiales/`, con `contenido.md`, PDF y PPTX. No declarar realizada la migración hasta verificarla.
- Migrar progresivamente los materiales existentes, conservar sus originales y comprobar todos los enlaces antes de retirar rutas antiguas. No duplicar fuentes activas: tras validar cada migración, identificar un único Markdown oficial.
- No reorganizar ni eliminar los originales por el mero hecho de editar estas normas. Mantener el tema 2 como ampliación de programación, tal como señala el README actual.
- Usar un único índice general en README.md, con bloques cuando se definan y títulos de temas enlazados a su Markdown oficial. No inventar un currículo de 18 temas ni copiar el de 4.º ESO.
- Al inicio del Markdown: título, estado, volver al índice, Materiales del tema (HTML, PPTX, PDF y recursos complementarios comprobados), objetivos.
- Usar siempre el encabezado H1 `# Tema N. Título del tema` (sin ceros iniciales ni separador de punto medio). Tras Materiales del tema incluir `## Objetivos de aprendizaje`, con objetivos concretos y adecuados al nivel. Materiales y Objetivos no se numeran.
- Numerar consecutivamente todos los apartados posteriores a Objetivos mediante `## 1. Título`, `## 2. Título`, etc., incluidos actividades, retos, repaso y glosario cuando existan; usar `### 2.1. Título` para subapartados si procede. El bloque administrativo Control de versiones queda separado y sin numerar, como en digitaliza4. Aplicar también a los temas existentes al revisarlos.
- Desarrollar apartados numerados, definiciones, ejemplos, imágenes, repaso y glosario breve. Antes del repaso, incluir Actividades propuestas con el índice completo de títulos y enlaces directos a cada archivo de actividad, no un enlace único al índice ni enlaces en Materiales del tema.
- Al final, control de versiones: versión semántica, fecha DD/MM/AAAA (Europe/Madrid) y estado. PATCH para correcciones, MINOR para ampliaciones, MAJOR para reorganizaciones.
- En HTML propio, enlaces externos en nueva pestaña con target="_blank" rel="noopener noreferrer"; GitHub Markdown no garantiza este comportamiento.

## 5. Imágenes didácticas obligatorias

Crear automáticamente imágenes al desarrollar temas o ampliaciones, incluso si la instrucción se dicta por voz. Como orientación, 3–6 o más por tema, según necesidad. En 1.º ESO dar prioridad a explicaciones visuales frecuentes sobre la cantidad de texto.

- SVG originales para esquemas, diagramas, iconos y viñetas vectoriales; PNG/JPEG/WebP para ilustraciones cuando convenga. Etiquetas en español, grandes y precisas; evitar imágenes meramente decorativas.
- Guardar recursos del tema en `img/` con nombres descriptivos. Los de actividades en `actividades/img/`.
- Insertar en el Markdown una referencia con texto alternativo y una marca junto a su explicación:

```markdown
![Ejemplo de un algoritmo cotidiano](img/algoritmo-tostada.svg)

<!-- IMAGEN: img/algoritmo-tostada.svg | TITULO: Un algoritmo cotidiano | POSICION: DESPUES -->
```

- El futuro generador debe admitir estas marcas y SVG, permitiendo composición ilustrada con texto y, para marcas de imagen independiente, respetando ANTES/DESPUES. Evitar duplicar la misma imagen si aparece como enlace Markdown y como marca.
- Conservar SVG original; rasterizar a alta resolución para PPTX/PDF si resulta necesario, sin afirmar que es vector nativo cuando no lo sea.
- Usar recursos propios o con licencia compatible y atribuir los externos. Verificar los archivos y su apariencia.

## 6. Formatos y sincronización

A diferencia de digitaliza4, mantener **PDF como formato habitual obligatorio** de cada tema aprobado, porque el docente valora los PDF originales para clase. También generar PPTX editable y HTML navegable, adaptable a pantalla y con controles de teclado. Los tres deben compartir la misma fuente, contenido, estilo y versión. No convertir las diapositivas en simples capturas si se puede conservar edición y accesibilidad.

La automatización es un objetivo de implantación, no una funcionalidad ya comprobada en este repositorio:
- Adaptar un generador reutilizable en scripts/ y un workflow de GitHub Actions similar a digitaliza4, pero con plantilla específica de TRDR y exportación PDF.
- Antes de activar la generación automática sobre materiales antiguos, validar una muestra contra los PDF originales; conservar su riqueza gráfica. No usar una conversión plana de Markdown que destruya el diseño.
- Usar huella SHA-256 del contenido didáctico, recursos referenciados, plantilla y generador; guardar manifest.json con versión, fecha, huella y número de diapositivas.
- Regenerar solo temas afectados; excluir actividades, vídeos, metadatos sin impacto y bloques opcionales delimitados por PRESENTACION:EXCLUIR y PRESENTACION:FIN_EXCLUSION.
- No activar GitHub Pages ni servicios externos sin autorización.
- Evitar conflictos concurrentes: agrupar los cambios relacionados en un commit cuando sea posible; sincronizar con main antes de publicar, reintentar de manera segura con fuentes actualizadas, nunca forzar la subida. Evitar bucles de Actions.
- Tras cambiar un tema aprobado, actualizar automáticamente HTML, PPTX y PDF sin petición adicional. Si el workflow no existe, generar durante el encargo si es posible o declarar con precisión qué está pendiente. Verificar archivos y manifiesto, no confundir ejecución iniciada con publicación exitosa.

## 7. Revisión y aprobación

Para nuevos temas crear REVISION-tema-NN.md y compartir su enlace. No crear tema-NN.md oficial ni sus presentaciones hasta aprobación expresa. Las modificaciones posteriores de temas aprobados sí implican sincronizar sus tres formatos. No retirar borradores sin autorización. Mantener enlaces originales durante cualquier migración.

## 8. Actividades y vídeos

Actividades independientes con índice actividades/README.md y archivos actividad-NN-titulo.md. Mostrar también la lista numerada completa de enlaces directos en el apartado Actividades propuestas del Markdown principal (rutas relativas actividades/actividad-NN-titulo.md). Mantener ambas listas sincronizadas al crear, renombrar o retirar actividades. No duplicar los enunciados en el tema ni obligar al alumnado a abrir un índice intermedio. Excluir esta lista de enlaces de la huella y contenido de las presentaciones; editarla no implica cambiar la versión didáctica ni regenerar HTML, PPTX o PDF. Cada actividad incluye objetivo, duración orientativa, materiales, pasos concretos, entrega y criterios de logro. Diseñar retos cortos, seguros y realizables en aula. No regenerar presentaciones por editar únicamente actividades. Las actividades de seguridad digital deben usar situaciones ficticias, sin pedir datos personales reales ni experimentar en cuentas ajenas.

En videos/README.md guardar ideas con guion independiente, objetivo, escenas, narración, duración y estado. Shorts verticales 9:16 cuando se soliciten, con texto legible y una idea por clip. No afirmar que un guion es un vídeo producido.

## 9. Flujo de trabajo

1. Leer las normas y revisar fuentes existentes.
2. Desarrollar o ampliar el Markdown con lenguaje de 1.º ESO e imágenes.
3. Respetar estado de revisión/aprobación, incrementar versión y fecha cuando corresponda.
4. Si el tema está aprobado, sincronizar presentaciones y PDF; validar visualmente y comprobar enlaces.
5. Actualizar solo el índice necesario; preservar los demás temas y los materiales aprobados.
6. Informar de los cambios publicados, verificaciones y limitaciones.

## Historial

| Versión | Fecha | Cambio |
|---|---|---|
| 1.0.0 | 03/12/2026 | Normas iniciales adaptadas de digitaliza4, con PDF originales como referencia visual, estilo ilustrado moderno para 1.º ESO, conservación del PDF y flujo de migración y sincronización. |
| 1.1.0 | 03/12/2026 | Unificar encabezados Tema N. Título, objetivos de aprendizaje y numeración consecutiva de apartados. |
| 1.2.0 | 03/12/2026 | Índice visible de actividades con enlaces directos en cada tema, sincronizado con el índice independiente y sin regenerar presentaciones por cambios de enlaces. |
