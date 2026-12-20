<a href="https://buymeacoffee.com/elruso">
  <img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png"
       alt="Buy Me a Coffee" width="140">
</a>

PS4 BlackFiles
PS4 BlackFiles es un explorador de archivos y gestor de paquetes para PS4, desarrollado por Blacklab|Group. Su interfaz de dos paneles permite ver el almacenamiento de la consola y una unidad USB al mismo tiempo.

Revisión actual: v4.8 (r48) · Idiomas: español e inglés
Funciones
- Explorador de dos paneles. Consulta los juegos instalados, sus tamaños y el espacio disponible. Cambia entre USB 1 y USB 2 desde el selector de origen.
- Árbol de paquetes. En una carpeta USB, BlackFiles agrupa el juego base con sus Updates, DLC y otros complementos reconocidos mediante el identificador del título. El juego base muestra la carátula y cada fila indica su tipo y tamaño.
- Cola de instalación. Añade paquetes de ambas USB mientras se procesa la cola. La ventana muestra el PKG activo, su progreso, los pendientes, el origen de cada paquete y el avance total. Puedes quitar elementos pendientes fuera del grupo que se está instalando.
- Exportación selectiva. Elige qué componentes detectados del juego quieres copiar a USB. Las categorías disponibles se marcan inicialmente.
- Detalles y desinstalación. Consulta el título, CUSA, versión, Updates, DLC y otros componentes detectados. Puedes solicitar al sistema la desinstalación del juego desde el panel de la consola.
- Modo avanzado. Navega por archivos y carpetas, y realiza operaciones de copia, movimiento, borrado, creación y renombrado según el origen y el elemento seleccionado.
- Información del sistema. Consulta la versión del software, el espacio disponible y la temperatura de la APU.
Controles
Control	Explorador	Cola de instalación
Cruceta	Cambiar de panel y recorrer la lista	Recorrer los paquetes
X	Abrir una carpeta o ver detalles	
□	Marcar elementos. Sobre un juego base USB, marca también sus complementos	Cancelar la cola
△	Cambiar el origen del panel	Quitar un paquete pendiente cuando el control está habilitado
L1	Revisar los PKG USB antes de instalar. En modo avanzado, mover	
R1	Exportar desde el panel de la consola. En modo avanzado, copiar	Agregar más PKG
OPTIONS	Abrir acciones del elemento, incluida la desinstalación cuando corresponde	
○	Volver	Ocultar la cola
R3	Volver a mostrar una cola activa	
L2 abre el Explorador y R2 abre Sistema. Sigue la leyenda en pantalla para la asignación de confirmación y retroceso de tu consola.
Estado de la revisión
El entorno de prueba principal es PS4 12.52. La revisión v4.8 actualiza la presentación de la cola de instalación. La lectura de la batería del mando y del sensor de salida de aire sigue en investigación.
Código y compilación
El código está escrito en C y utiliza CMake. El entorno de desarrollo del proyecto usa Ubuntu 24.04 en WSL2, Clang/LLVM 18, Ninja y Orbis SDK v1, además de FreeType y libpng para generar los recursos gráficos.
- [](src/) contiene la interfaz, la lectura de metadatos y las operaciones de archivos y paquetes.
- [](tools/) contiene los scripts de compilación y empaquetado y las herramientas para generar recursos.
- VERSION registra la versión que se muestra en el título del paquete.
Los scripts actuales dependen de herramientas y rutas externas al directorio del proyecto.
Agradecimientos
PS4 BlackFiles es un desarrollo de Blacklab|Group. Gracias a Lapy por PS4-Xplorer, que fue nuestro punto de partida, y por sus explicaciones sobre el sistema de archivos de PS4. Gracias a LightningMods y al equipo de Itemzflow por el módulo que usamos, y a Sleirsgoevy y Specter por sus aportes a la comunidad. Gracias a Apollo Save Tool y a los desarrolladores de las herramientas Orbis por las referencias y herramientas, y a Yan y KOBE por prestarnos sus PS4 para las pruebas.
