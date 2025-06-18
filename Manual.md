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