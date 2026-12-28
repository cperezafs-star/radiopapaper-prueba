# Radio Paper \| Especificación funcional v1

## 1. Producto

Aplicación web de gestión y comprensión de literatura científica.
Entrada: DOI o PMID. Consulta automática en internet, ficha
estructurada, prompt de podcast adaptado al tipo de artículo,
seguimiento de lectura/escucha y archivo por proyectos. Idioma UI:
español. Estética Apple: minimalista, limpia, responsive, tipografía
sobria, espacios amplios; naranja, blanco y negro. No usar logotipos
ajenos.

## 2. Interfaces y flujo

**I. Inicio:** pantalla centrada tipo buscador Google, marca "Radio
Paper", campo único PMID/DOI y botón "Buscar". Aceptar identificadores o
URL DOI/PubMed; normalizar y validar. Enter ejecuta. Mostrar carga,
errores y reintento. **II. Ficha:** mostrar datos por secciones
plegables, identificadores copiables y enlaces externos. Botones en este
orden: 1. Generar prompt para podcast → interfaz III. 2. ¿Creaste el
podcast? Sí/No (pendiente por defecto). 3. ¿Escuchaste el podcast? Sí/No
(pendiente). 4. ¿Te gustó? Sí/No (pendiente). 5. Archivar → interfaz IV.
6. Guardar artículo en PDF: subir archivo propio o importar solo si la
licencia y fuente lo permiten; mostrar estado. 7. Comentarios: texto
libre, editable y persistente. 8. Adjuntos: subir, visualizar y
descargar audio, video e imágenes; asociar al artículo. Los estados
deben persistir al salir y volver. Permitir cambiar respuestas; no
confundir "No" con "sin responder". **III. Prompt:** mostrar prompt
generado, botón copiar y confirmación. No generar audio automáticamente.
**IV. Guardar en:** lista de proyectos existentes, búsqueda opcional,
seleccionar proyecto o crear uno nuevo y guardar. Permitir asociar un
artículo a varios proyectos; evitar duplicados.

## 3. Recuperación automática

Fuentes sugeridas: PubMed/NCBI E-utilities (PMID), Crossref (DOI),
Europe PMC (metadatos/texto abierto), OpenAlex (metadatos/citas),
Unpaywall (acceso abierto). Resolver identificadores cruzados; si no hay
PMID, no inventarlo. Conservar fuente y fecha por campo. Preferir
metadatos originales; registrar conflictos y permitir verificación.
Distinguir resumen de texto completo. Si no hay acceso completo,
informar y permitir subir PDF propio. No eludir paywalls. Normalizar DOI
sin URL, conservar mayúsculas/minúsculas del contenido original. Evitar
duplicados por DOI/PMID y permitir actualización.

## 4. Diccionario de ficha

Campos con *: prioritarios si existen; no bloquear por ausencia. Listas
almacenadas como listas; fechas ISO. - Identificación: título original*,
título español (traducción etiquetada), DOI*, PMID*, PMCID, año*, fecha,
autores completos en orden* (nombre, ORCID si existe), primer/último
autor derivados, afiliaciones, revista*, abreviatura, ISSN, editorial,
volumen, número, páginas o article ID, idioma, tipo de publicación*. -
Acceso: URL DOI, PubMed, editorial, texto completo, PDF; acceso
abierto/restringido/desconocido; licencia; archivo local; fecha
incorporación/actualización. - Clasificación: área, disciplina,
tema/subtema, palabras clave originales*, MeSH, población, edad, sexo,
contexto, etiquetas personales. - Métodos: diseño*, enfoque, objetivo*,
hipótesis, muestra, grupos, duración, intervención/exposición,
comparador, variables, instrumentos, análisis estadístico, registro de
ensayo. - Contenido: abstract original*, traducción etiquetada,
antecedentes, problema, fenómeno, resultados principales/secundarios,
conclusión, discusión, limitaciones, fortalezas, implicancias, futuras
líneas, vacío potencial (inferido, requiere validación). -
Bibliometría/integridad: citas, fuente y fecha; cuartil/factor de
impacto con fuente, categoría y año; financiación, conflictos de
interés, retractación, correcciones, riesgo de sesgo solo si consta una
evaluación identificable. Cuartil no equivale a calidad del estudio. -
Gestión: proyectos, lectura (pendiente/leyendo/leído), podcast
creado/escuchado/gustó (nullable boolean), comentarios, adjuntos, fecha
guardado, verificación. Cada campo: valor, origen, estado
{recuperado,inferido,verificado,no_disponible,no_aplicable}. No
presentar inferencias como hechos. Guardar evidencia/localización para
datos científicos cuando sea posible. Campos no aplicables o no
disponibles deben mostrarse como tales.

## 5. Prompt de podcast

Detectar tipo y diseño con metadatos + texto; si hay ambigüedad,
indicarla. Generar prompt en español, copiable, con
título/identificadores, tipo de artículo, nivel de acceso
(abstract/texto completo), datos disponibles y límites. Instrucción
base: explicar rigurosamente antecedentes, fenómeno/problema, objetivo,
métodos, análisis, resultados, discusión, limitaciones e implicancias;
distinguir resultados de interpretación, asociación de causalidad,
significación estadística de relevancia práctica; no inventar datos ni
atribuir información ausente; explicitar incertidumbre y calidad de
evidencia. Solicitar lenguaje claro para profesional con formación
científica, definir términos técnicos, ejemplos pertinentes sin alterar
resultados, tono analítico y crítico, no promocional. Si solo hay
abstract, advertirlo al inicio y no afirmar comprensión completa.
Adaptación: - Ensayo experimental: aleatorización, grupos, intervención,
desenlaces, efecto e incertidumbre. - Observacional: exposición,
confusión, sesgo y límites causales. - Revisión
sistemática/metaanálisis: búsqueda, selección, heterogeneidad, sesgo y
certeza. - Revisión narrativa: alcance, selección y límites. -
Cualitativo: contexto, participantes, análisis, reflexividad y
transferibilidad. - Estudio diagnóstico: población, referencia,
sensibilidad/especificidad y aplicabilidad. - Caso/serie: descripción,
plausibilidad y límites de generalización. -
Editorial/opinión/protocolo/otros: naturaleza, argumentos o diseño
previsto; no presentar como resultados originales. Incluir secciones no
disponibles como "no reportado"; si hay texto completo, basarse en él.
No copiar extensamente texto protegido al prompt; priorizar síntesis y
datos esenciales.

## 6. Modelo mínimo

Entidades: Article(id, doi unique nullable, pmid unique nullable, pmcid,
metadata, scientific_data, provenance, timestamps); Author;
ArticleAuthor(order, affiliations); Project; ArticleProject; Attachment;
Comment; PodcastStatus; Tag; ArticleTag. Preferir PostgreSQL; JSONB para
campos variables con validación. Archivos en almacenamiento privado,
metadatos en BD. Usuario propietario de proyectos/archivos; control de
acceso. Búsqueda por título, autores, año, DOI, PMID, revista, tema,
etiquetas, diseño, proyectos y estado; texto completo solo si legalmente
almacenado.

## 7. Criterios de aceptación

Buscar por DOI o PMID válido; mostrar ficha parcial si faltan datos;
deduplicar; copiar prompt; persistir respuestas y comentarios;
crear/seleccionar proyecto; subir PDF y multimedia; informar fuente,
acceso y límites. Manejar errores de red, identificadores inexistentes,
datos contradictorios y falta de texto completo.
