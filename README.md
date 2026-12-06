# Biblia Extracanónica

Biblioteca de cánones bíblicos y textos extracanónicos organizada en secciones independientes.

`index.html` es una portada ligera con el texto introductorio y enlaces a las secciones. Cada enlace abre `seccion.html?tema=…`, que solicita únicamente el fragmento de esa sección; el catálogo, la línea de tiempo y el calendario inicializan sus propios módulos sólo al abrirlos. Así las imágenes y el código de una sección no se descargan al entrar a la portada ni al visitar otra sección.

La aplicación funciona como PWA instalable. El catálogo carga sus datos sólo cuando se abre, y las imágenes de las páginas se cargan de forma diferida. Los enlaces externos a BibleGateway se retiraron porque no representan de forma fiable todos los cánones del catálogo.

# Subida a Github

cd /Users/gadiel/gadielMa/biblia-apocripha
git add .
git commit -m "."
git push origin main

# 2. Actualizar el submódulo y subir el nuevo puntero
cd /Users/gadiel/gadielMa/induliru
git -C biblia fetch origin; git -C biblia checkout main; git -C biblia pull --ff-only origin main
git add biblia
git commit -m "."
git push origin master

## Contenido

- **59 archivos PDF** en el repositorio (51 archivos distintos enlazados desde el catálogo)
- **192 ediciones indexadas** y **58.884 pasajes** disponibles para búsqueda

El estado de completitud de cada archivo y las fuentes abiertas candidatas se
mantienen en [AUDITORIA_PDFS.md](AUDITORIA_PDFS.md).

Las ausencias relevantes y el alcance respecto del Tanaj y el Corán se documentan
en [LACUNAS_CATALOGO.md](LACUNAS_CATALOGO.md).

## Lecturas disponibles

Las obras importadas se abren desde el catálogo y usan lectores propios; la portada ya no carga ni indexa esos textos.

2 Enoc también tiene una edición española automática de 73 capítulos, señalada
como pendiente de revisión; los capítulos 1–22 cuentan además con un borrador de
revisión humana en `textos/borradores/`.

La carpeta de trabajo `/Users/gadiel/BIBLIA` se sincroniza mediante
`node scripts/sync-work-corpus.mjs`. Las ediciones españolas deuterocanónicas y
etíopes conservan su fuente y nota de traducción automática en los metadatos.

La colección canónica publicada sigue siendo RVR1909, que es la edición de
dominio público actualmente almacenada. La migración a RVR1960 queda pendiente
de incorporar una copia con licencia de redistribución; no se sustituye el texto
1909 por una etiqueta 1960 sin contar con esa autorización.

El Protoevangelio de Santiago ya está incorporado en inglés (25 capítulos) y en
una edición española automática inicial.
También están incorporados el Evangelio de Nicodemo (20 capítulos) y el Evangelio
de la Infancia de Tomás (tres formas históricas: griega A, griega B y latina; 45
secciones), ambos con edición inglesa histórica y traducción automática inicial
al español.
La Didaché (Doctrina de los Doce Apóstoles) también está disponible en sus 16
capítulos, en inglés y con traducción automática inicial al español.
La Ascensión de Isaías está incorporada en 11 capítulos (296 versículos), a
partir de la edición inglesa de R. H. Charles (1900), con traducción automática
inicial al español.
El Pastor de Hermas está incorporado en sus tres partes (Visiones, Mandatos y
Semejanzas), con 100 secciones y traducción automática inicial al español.
La Epístola de Bernabé está incorporada en 21 capítulos y 199 versículos, con
traducción automática inicial al español.
El Apocalipsis de Pedro está incorporado en sus fragmentos griego, etíope y
testimoniales de la edición de 1924, organizados en 5 secciones y 124 pasajes.
El Evangelio de Pedro está incorporado como el Fragmento I de la edición de
1924, con 11 secciones y traducción automática inicial al español.
Las Preguntas de Bartolomé, también conocidas como Evangelio de Bartolomé, están
disponibles en los cinco capítulos de la edición inglesa de M. R. James (1924).
1 Clemente está incorporada en 65 capítulos y 393 versículos, con traducción
automática inicial al español.
Los Hechos de Pablo y Tecla están incorporados en 11 capítulos y 170 versículos,
con traducción automática inicial al español.
El Apocalipsis de Pablo está incorporado desde la edición de 1924, con 89
pasajes organizados en su visión principal y traducción automática inicial.
Los Salmos de Salomón están incorporados en sus 18 salmos, con traducción
automática inicial al español.
El Testamento de Abraham está incorporado en 20 capítulos, con traducción
automática inicial al español.
La Vida de Adán y Eva (Apocalipsis de Moisés) está incorporada en 43 capítulos
y 158 versículos, con traducción automática inicial al español.
4 Esdras está incorporado desde la edición inglesa pública que lo transmite como
2 Esdras (16 capítulos y 874 versículos); su ficha diferencia el núcleo de 4
Esdras de las adiciones latinas tradicionales y ofrece traducción automática inicial.
3 Macabeos también está incorporado desde la Septuaginta inglesa de Brenton (1851),
en sus 7 capítulos y con traducción automática inicial al español.
La misma edición pública incorpora 4 Macabeos (18 capítulos, 483 versículos) y la
Oración de Manasés (15 versículos), ambas con traducción automática inicial al español.
Salmo 151 está disponible por separado en sus 7 versículos, tal como lo transmite
la Septuaginta de Brenton, también con una traducción automática inicial.
El Evangelio copto de los Egipcios está disponible en sus siete capítulos a partir
de la edición española PDF incluida en el proyecto, con divisiones editoriales para búsqueda.

## Grupos

| Grupo | Descripción |
|---|---|
| Torá / Antiguo Testamento | Los 5 libros de Moisés |
| Antiguo Testamento | Resto del Tanaj (34 libros) |
| Deuterocanónicos | 7 libros católicos no en el Tanaj |
| Nuevo Testamento | 27 libros del NT |
| Antiguo Testamento Etíope | 5 libros exclusivos del canon etíope |
| Nuevo Testamento Etíope | 6 libros litúrgicos etíopes |
| Evangelios Gnósticos / Nag Hammadi | Textos de Nag Hammadi |
| Apócrifos del NT | Hechos, Apocalipsis y Epístolas apócrifas |
| Literatura Cristiana Primitiva | Didaché, 1 Clemente, Bernabé, Hermas |
| Pseudoepígrafos del Segundo Templo | Enoc, Testamentos, Odas, etc. |
| Textos de Qumrán / Rollos del Mar Muerto | DSS: 1QS, 1QM, 1QpHab, 1QH, CD |
| Canon Ortodoxo Oriental | 3 y 4 Macabeos, Oración de Manasés, Salmo 151 |

## Uso

Abrir `index.html` en un navegador o visitar [GitHub Pages](https://gadielMa.github.io/biblia-apocripha).
