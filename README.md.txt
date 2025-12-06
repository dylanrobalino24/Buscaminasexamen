BUSCA MINAS TERMINAL
INTEGRANTES 
DYLAN Robalino
Wellington Preciado
NOHELIA BRUNE
CARACTERISTICAS

Tablero de 10 filas x 10 columnas.

Total de minas: 10 (colocación aleatoria).

Acciones del jugador:
D = descubrir casilla
M = marcar o desmarcar casilla

Coordenadas válidas: A1 hasta J10.

Renderizado del tablero en formato texto.

Sonido MP3 al perder (opcional).

Pruebas unitarias mediante JUnit 5.

Código con comentarios neutros y simples.

ESTRUCTURA DEL PROYECTO

src/
buscaminas/
Casilla.java
EstadoCasilla.java
CasillaYaDescubiertaException.java
Tablero.java
JuegoConsola.java
SonidosMP3.java
perdiste.mp3 (opcional)

test/
buscaminas/test/
TableroTest.java

lib/
jlayer-1.0.1.jar (necesario para usar MP3)

EJECUCION

A) Ejecución en Eclipse

Importar el proyecto.

Para usar sonido:

Crear carpeta "lib" en el proyecto.

Colocar jlayer-1.0.1.jar dentro.

Abrir Project -> Properties -> Java Build Path -> Add JARs.

Agregar jlayer-1.0.1.jar.

En "Order and Export", marcar el jar y aplicar.

Colocar perdiste.mp3 dentro de src/buscaminas/.

Ejecutar JuegoConsola.java como Java Application.

B) Ejecución desde consola (sin audio):
javac -d out src/buscaminas/*.java
java -cp out buscaminas.JuegoConsola

C) Ejecución desde consola (con audio JLayer):

Windows:
javac -cp lib/jlayer-1.0.1.jar -d out src/buscaminas/*.java
java -cp "out;lib/jlayer-1.0.1.jar" buscaminas.JuegoConsola

Linux/Mac:
javac -cp lib/jlayer-1.0.1.jar -d out src/buscaminas/*.java
java -cp "out:lib/jlayer-1.0.1.jar" buscaminas.JuegoConsola

SONIDO MP3 (OPCIONAL)

El archivo perdiste.mp3 debe estar dentro de:

src/buscaminas/perdiste.mp3

La clase SonidosMP3 lo carga mediante:
getResourceAsStream("/buscaminas/perdiste.mp3")

Dependencia requerida:
lib/jlayer-1.0.1.jar

Problemas frecuentes:

Ruta incorrecta del archivo MP3.

El jar no se agregó al Classpath.

El jar no está marcado en Order and Export.


INSTRUCCIONES:
AL DESCARGAR EL REPOSITORIO ABRIR ECLIPSE
Y ABRIR DESDE ECLIPSE LA CARPETA BuscaminasConsola, LUEGO EJECUTAR


INSTRUCCIONES DE JUEGO:
CONTROLES: TECLADO
LA LETRA D SIRVE PARA *DESCUBIR MINAS*
LA LETRA M SIRVE PARA *MARCAR MINAS*
PRIMERO PRESIONA UNA DE LAS 2 TECLAS
Y LUEGO COLOQUE LAS COORDENADAS DONDE DESEA DESCUBRIR/MARCAR
EJ:
    1  2  3  4  5  6  7  8  9  10 
   +--+--+--+--+--+--+--+--+--+--+
 A |  |  |  |  |  |  |  |  |  |  |
   +--+--+--+--+--+--+--+--+--+--+
 B |  |  |  |  |  |  |  |  |  |  |
   +--+--+--+--+--+--+--+--+--+--+
 C |  |  |  |  |  |  |  |  |  |  |
   +--+--+--+--+--+--+--+--+--+--+

Ingresa acción (D/M): D
Ingresa coordenada (ej. A5): A5

   1  2  3  4  5  6  7  8  9  10 
   +--+--+--+--+--+--+--+--+--+--+
 A |  |  |  |  |1 |  |  |  |  |  |
   +--+--+--+--+--+--+--+--+--+--+
 B |  |  |  |  |  |  |  |  |  |  |
   +--+--+--+--+--+--+--+--+--+--+
 C |  |  |  |  |  |  |  |  |  |  |
   +--+--+--+--+--+--+--+--+--+--+
Ingresa acción (D/M): M
Ingresa coordenada (ej. A5): A6
  1  2  3  4  5  6  7  8  9  10 
   +--+--+--+--+--+--+--+--+--+--+
 A |  |  |  |  |1 |F |  |  |  |  |
   +--+--+--+--+--+--+--+--+--+--+
 B |  |  |  |  |  |  |  |  |  |  |
   +--+--+--+--+--+--+--+--+--+--+
 C |  |  |  |  |  |  |  |  |  |  |
   +--+--+--+--+--+--+--+--+--+--+

SI PIERDE LE SALDRA: 
Perdiste. Había una mina.
    1  2  3  4  5  6  7  8  9  10 
   +--+--+--+--+--+--+--+--+--+--+
 A |  |X |  |X |1 |F |  |X |  |  |
   +--+--+--+--+--+--+--+--+--+--+
 B |  |X |  |  |  |  |  |  |  |  |
   +--+--+--+--+--+--+--+--+--+--+
 C |  |  |  |  |  |  |  |  |  |  |
   +--+--+--+--+--+--+--+--+--+--+


DISEÑO (MVC Y POO)

Modelo:
Tablero, Casilla, EstadoCasilla.
Vista/Control:
JuegoConsola.
Servicio opcional:
SonidosMP3.
Excepción propia:
CasillaYaDescubiertaException.