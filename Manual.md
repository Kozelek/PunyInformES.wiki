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

    Constant INITIAL_LOCATION_VALUE = ...;
    
    ! Cambia "score" por "time" si quieres que el tiempo aparezca en la línea de estado.
    Constant STATUSLINE_SCORE; Statusline score;

    ! define constantes de librería aquí

    Include "globals.h";

    ! define tus propias variables globales aquí

    ! añade rutinas de extensión y otras librerías personalizadas aquí

    Include "puny.h";

    ! añade código de juego normal aquí

    [Initialise;
      "¡Bienvenido al juego!";
    ];

Todas las constantes de la biblioteca, incluyendo Story, Headline, MAX_SCORE, OBJECT_SCORE, ROOM_SCORE, NUMBER_TASKS, TASKS_PROVIDED, AMUSING_PROVIDED, MAX_CARRIED y SACK_OBJECT deben definirse antes de incluir globals.h, si es necesario. Las funciones de estas constantes están documentadas en DM4.

La personalización de la biblioteca, como el suministro de una rutina de punto de entrada como PrintTask, va entre las inclusiones globals.h y puny.h.

Después de incluir puny.h, se añade el código del juego y una rutina Initialise, como en otros juegos de Inform.

### Acciones

PunyInform tiene la mayoría de las acciones que tiene la biblioteca estándar, pero están divididas en cuatro conjuntos + la acción deshacer. El conjunto básico de acciones es parte del núcleo de la librería. Luego hay un conjunto de acciones normales que pueden ser habilitadas definiendo la constante OPTIONAL_EXTENDED_VERBSET y un conjunto de meta acciones que pueden ser habilitadas definiendo OPTIONAL_EXTENDED_METAVERBS. OPTIONAL_PROVIDE_UNDO proporciona el verbo deshacer (sólo z5 y z8). Por último, al igual que en la biblioteca estándar, hay un conjunto de verbos de depuración, que pueden activarse definiendo el símbolo DEBUG.

**Las acciones básicas**

Acciones normales: Answer, Ask, AskTo, AskFor, Attack, Close, Consult, Cut, Dig, Disrobe, Drink, Drop, Eat, Enter, Examine, Exit, Fill, GetOff, Give, Go, Inv, Insert, Jump, JumpOver, Listen, Lock, Look, Open, Pull, Push, PushDir, PutOn, Remove, Rub, Search, Shout *, ShoutAt *, Show, Smell, SwitchOff, SwitchOn, Take, Tie, Tell, ThrowAt, Touch, Transfer, Turn, Unlock, Wait, Wear.

Meta acciones: Again, FullScore, LookModeNormal, LookModeLong, LookModeShort, NotifyOn, NotifyOff, Oops, OopsCorrection, Quit, Restart, Restore, Save, Score, Version.

[*] La acción Grito no está presente en la biblioteca estándar. Shout se activa si el jugador escribe "shout", "scream" o "yell", o "shout hello sailor" (con consult_from y consult_words señalando las palabras que el jugador quiere gritar, o 0 si no se han dado palabras).

[*] La acción ShoutAt no está presente en la biblioteca estándar. ShoutAt se activa si el jugador escribe "gritar al cartero".

**Acciones OPTIONAL_EXTENDED_VERBSET**

Acciones normales: Blow, Burn, Buy, Empty, EmptyT, GoIn, Kiss, Mild, No, Pray, Set, SetTo, Sing, Sleep, Sorry, Strong, Squeeze, Swim, Swing, Taste, Think, Wake, WakeOther, Wave, WaveHands, Yes.

**Acciones OPTIONAL_EXTENDED_METAVERBS**

Meta acciones: CommandsOn, CommandsOff, CommandsRead, Places, Objects, ScriptOn, ScriptOff, Verify.

Nota: Places y Objects pueden desactivarse definiendo la constante NO_PLACES.

**Acciones DEBUG**

Meta acciones: ActionsOn, ActionsOff, Debug *, Forest, GoNear, Goto, Pronouns, Purloin, RandomSeed, Rooms, RoutinesOn, RoutinesOff, Scope, TimersOn, TimersOff, Tree.

[*] La acción Debug no está presente en la biblioteca estándar. Se utiliza para comprobar qué objetos pueden necesitar el atributo "reactive", cuando se utiliza OPTIONAL_MANUAL_REACTIVE.

**UNDO**

Definir OPTIONAL_PROVIDE_UNDO activa el comando “undo”, que puede ser usado en intérpretes que soporten undo. Esto también hará que la biblioteca mencione deshacer como una opción si el jugador muere/pierde. Si DEATH_MENTION_UNDO está definido, la opción de usar deshacer siempre se menciona cuando el juego termina, incluso si el jugador ha ganado. Ten en cuenta que deshacer no está soportado en juegos z3.

**Acciones implícitas**

PunyInform tiene dos rutinas para realizar acciones implícitas:

    ImplicitGrabIfNotHeld(object) - Toma algo si el jugador no lo tiene.
    ImplicitDisrobeIfWorn(object) - Quitar algo si el jugador lo lleva puesto.

Una rutina de acción que quiera asegurarse de que el jugador está sujetando un objeto, por ejemplo un sustantivo, normalmente hará esto cerca del inicio de la rutina de acción:

  if(ImplicitGrabIfNotHeld(sustantivo)) rtrue;

Si, al final de la rutina ImplicitGrabIfNotHeld, el objeto está en poder del jugador, la rutina devuelve false, en caso contrario, true. Si devuelve true, también se imprime un mensaje. También es legal llamar a esta rutina con un parámetro de valor 0, en cuyo caso siempre devuelve false.

Para quitarse un artículo si está desgastado, utiliza la rutina ImplicitDisrobeIfWorn, que funciona de forma muy parecida.

