# PunyInformES

Una biblioteca de Inform para escribir aventuras de texto compactas y rápidas.

Versión 1.0, 18 de junio de 2025




**PunyInform** fue concebido, diseñado y programado por Johan Berntsson y Fredrik Ramsberg.

Código adicional por Pablo Martinez y Tomas Öberg. Incluye código de la biblioteca estándar de Inform 6, por Graham Nelson.

**PunyInformES** es la traducción al español de la librería PunyInform, por Pablo Martínez.

## Introducción

PunyInform es una biblioteca escrita en Inform 6 que permite a los autores crear aventuras de texto/ficción interactiva utilizando la máquina virtual Z-machine.

El principal objetivo de PunyInform es permitir que los juegos sean rápidos y ocupen poca memoria. Esto debería hacer que los juegos funcionen bien en arquitecturas antiguas, como los ordenadores de 8 bits de los años ochenta. Nuestro principal objetivo es hacerlo adecuado para juegos en el Commodore 64 usando Ozmoo (https://github.com/johanberntsson/ozmoo)

PunyInform se basa en la biblioteca estándar Inform 6, desarrollada por Graham Nelson. En este documento DM4 se refiere al Inform Designer's Manual, 4ª edición, que está disponible online en: http://www.inform-fiction.org/manual/html/index.html

Un juego PunyInform puede compilarse a Z-code versión 3, 5 u 8 (z3, z5 o z8), pero no a Glulx. Para compilar juegos usando PunyInform, necesitas el compilador oficial de Inform mantenido por David Kinder, en https://github.com/DavidKinder/Inform6. Los binarios se pueden encontrar en if-archive. Ten en cuenta que PunyInform usa características que fueron introducidas en Inform v6.36 y usar versiones anteriores del compilador causará errores. Recomendamos utilizar la última versión estable del compilador.

Aparte de este manual, necesitas conocer dos documentos más, ambos disponibles en la carpeta de documentación de la distribución de PunyInform:

* Guía del Autor del Juego - los primeros capítulos de este documento (todos menos el capítulo de Optimización) es lectura requerida para cualquiera que escriba un juego PunyInform. El capítulo de optimización es recomendado si quieres proveer la mejor experiencia de usuario posible.

* PunyInform QuickRef document - Un índice ordenado de todo lo incluido en el núcleo de la librería PunyInform (es decir, no las extensiones).

## Comparación con la biblioteca estándar de Inform 6

Un juego escrito en PunyInform es muy similar a un juego escrito con la librería estándar de Inform 6. Sin embargo, hay algunas diferencias que se documentan en esta sección.

### Empezando

Para compilar un juego, desempaqueta los archivos, coloca el binario del compilador de Inform 6 (Obtén el código fuente o un ejecutable en http://www.ifarchive.org/indexes/if-archiveXinfocomXcompilersXinform6.html) en el directorio base, y escribe por ejemplo inform6 +lib -v3 -s -e library_of_horror.inf (escribe inform6 -h2 para una explicación de todos los interruptores de la línea de comandos). PunyInform requiere al menos la versión v6.42 del compilador.

Puedes usar el archivo minimal.inf, suministrado con PunyInform, como punto de partida para desarrollar un nuevo juego.

El patrón general de un juego PunyInform es:



`    Constante INITIAL_LOCATION_VALUE = ...;`

`! Cambia "puntuación" por "tiempo" si quieres tiempo en la línea de estado`
`Constant STATUSLINE_SCORE; Puntuación de la línea de estado;`

`! defina las constantes de biblioteca aquí`

`Incluya "globals.h`

`! defina aquí sus propias variables globales`

`! añada rutinas de extensión y otras personalizaciones de la biblioteca aquí`

`Incluir "puny.h`

`Añade el código normal del juego aquí`

`[Inicializar;`
 `"¡Bienvenido al juego!";`
`]`

