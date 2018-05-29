# INTRODUCCIÓN

## SOBRE EL PROGRAMA

Para el desarrollo de la práctica se ha empleado el lenguaje Java, con una sencilla interfaz gráfica que permite manipular de forma sencilla las variables del problema a resolver (obstáculos, nuevo mapa, comienzo…).

Dado que se tiene una vista, pero la lógica no es excesivamente extensa, se ha seguido el modelo-vista-controlador de forma simplificada.

Aunque se pretende que el uso del programa sea bastante intuitivo, se adjunta un manual de uso (manual.pdf) con todas las opciones disponibles.

## SOBRE LAS AMPLIACIONES
A parte de la funcionalidad básica (calcula el A* entre dos puntos), de las posibilidades propuestas en el enunciado se han implementado las siguientes:

* Se realiza un recorrido por distintas posiciones predeterminadas denominadas *“way points”*.
* Se realiza un recorrido por un mapa con diferentes alturas de terreno.

# CÓDIGO DEL PROGRAMA
Como se ha adelantado en la introducción, el código del programa ha seguido una estructura _MVC _de manera superficial, ya que la cantidad de clases empleadas no es muy grande. Se ha creado una vista por cada ampliación de la práctica implementada (básica, *way-point*, altura).

En el paquete *‘business’* están contenidas todas las clases correspondientes a objetos de negocio (estructuras de datos).

## CELDAS

Se ha aprovechado la herencia propia de java para programar una celda (_Cell.java_) genérica con los atributos básicos comunes a todos los tipos de celdas consideradas al comienzo de la implementación (coordenada _x-y_ donde se encuentra y si es transitable).

A partir de la celda genérica, se desarrollan otras especializadas que serán de utilidad para funciones más específicas.

Las celdas _CellGround_ y _CellWall_ corresponden a una casilla de “suelo” o “muro”, que tan solo especifican si son transitables (_Ground_) o no caminables (_Wall_). Aunque para la implementación básica no sería estrictamente necesario, más adelante es útil la distinción de casos para añadir funcionalidades futuras (peligrosidad del terreno, coste de tránsito, altura del muro…).

Así pues se han implementado a partir de ellas otras celdas como _CellWayPoint_ (para señalar los puntos por los que debe pasar una ruta), _CellHeight_ (Celdas con altura) y otros derivados.

## MAPAS
Del mismo modo, se ha implementado un mapa genérico (Map.java) definido como una matriz de *‘Cells’* genéricas con constructor, *getters*, *setters*, obtención de dimensiones y limpiar el mapa (todas las casillas a *null*). 

No obstante, la lógica mayor de la representación del mapa corresponde a la clase _**SimpleMap**_, (extensión de _Map_) que satisface las necesidades de la funcionalidad básica de la práctica. Aparte del mapa básico, se almacena como atributo la celda de inicio y de destino, para poder recuperarlas en cualquier momento sin recorrer toda la matriz (y como dichas celdas a su vez almacenan su posición x-y, se puede acceder a ellas en el mapa rápidamente).

Tal vez el método más relevante para el cálculo del A* sea _getAdyacentes_ (_Cell_ origen), que dada una casilla determinada devuelve las celdas pegadas a ella (actualmente, como máximo 8).

Por otro lado, se ha implementado **_WayPointMap_**, que hereda de _SimpleMap_. Esta implementación añade una lista de _WayPointCells_, que serán los puntos por los que debe pasar el camino antes de llegar al final. Del mismo modo que en _SimpleMap _existían métodos para añadir y eliminar puntos de comienzo y final, también en este caso hay métodos para eliminar y añadir ‘_way points_’. 

Derivado del _WayPointMap_, se ha implementado el **_ThreeDMap_**, que administra un mapa de celdas con diferentes alturas. De este modo, a la idea de los puntos de ruta se añade la dificultad de que entre una casilla y la siguiente no debe haber una altura definida por el usuario.

## CONTROLADORES

En los controladores se encuentra el procesamiento lógico del programa en cuestión. Así, cada controlador resuelve los problemas específicos que pueden quererse resolver para cada tipo de mapa. Por ello, cada tipo de mapa tiene asociado un controlador diferente.

### SIMPLE MAP CONTROLLER

La clase _SimpleMapController_ contiene cuatro funciones, todas de funcionalidad crítica. Tiene un método público que, dado un mapa simple suministrado, devuelve un _ArrayList_ de celdas que forman el camino resultante, o _null_ si no es posible hallar el camino.

```java
private static Cell getMinimum(ArrayList<Cell> open, Map<Cell, Double> f ){
	double min = f.get(open.get(0));
	Cell mincell = open.get(0);
	for(Cell e : open) {
		if (f.get(e) < min) {
			mincell = e;
			min = f.get(e);
		}
	}
	return mincell;
}
```
La función _getMinimum _ es la encargada de seleccionar, dada la lista abierta (_open_) y el mapa de costes (_f_), selecciona la celda contenida en _open_ que posee el menor coste _f_. Es usada por el algoritmo A* para seleccionar la siguiente celda a explorar como opción de camino. 
```java
private static double distanceTo(Cell or, Cell dest) {
	double dist = Math.hypot(dest.getX()-or.getX(), dest.getY()-or.getY());
	return dist;
}
```
El funcionamiento del método _distanceTo_ es sumamente trivial. Dadas dos casillas origen y destino, extrae sus posiciones x e y las emplea para la invocación del método _hypot_ de la librería _Math_ de java para resolver la función correspondiente a la distancia euclidiana entre dos puntos (√[ (x2-x1)^2 - (y2-y1 )^2 ]).
```java
public static ArrayList<Cell> aStar(SimpleMap board) {
 	//Si el mapa no tiene inicio y/o final, no hay resultado posible
	if(board.getStart()==null || board.getEnd()==null) return null;

	//Declaraciones iniciales
	ArrayList<Cell> open = new ArrayList<Cell>(); 
	open.add(board.getStart());

	ArrayList<Cell> closed = board.getObstacles();

	Map<Cell, Cell> cameFrom = new HashMap<Cell, Cell>();

	final Map<Cell, Double> g = new HashMap<Cell, Double>();
	g.put(board.getStart(), 0.00);

	final Map<Cell, Double> f = new HashMap<Cell, Double>();
	f.put(board.getStart(), distanceTo(board.getStart(),board.getEnd()));

	//Cálculo
	while(!open.isEmpty()) {
		final Cell current = getMinimum(open, f);
		if ((current)==board.getEnd()) return reconstructedPath(board, board.getEnd(), cameFrom);
		else {
			open.remove(current);
			closed.add(current);
			for (Cell ady : board.getAdyacentes(current)) {
				if (closed.contains(ady)) continue;
				double tempG = g.get(current) + distanceTo(current,ady);
				if(!open.contains(ady)) open.add(ady);
				else if (tempG >= g.get(ady)) continue;
					
				cameFrom.put(ady, current);
				g.put(ady, tempG);
				double estimatedH = distanceTo(ady, board.getEnd());
				double estimatedF = g.get(ady) + estimatedH;
				f.put(ady, estimatedF);
			}
		}
	}
   	return null;
  }
```
La función _aStar_ es la encargada de ejecutar el algoritmo A* para un _SimpleMap_ con comienzo, final y obstáculos. Para evitar cálculos innecesarios; en primer lugar, se comprueba que exista realmente un comienzo un final. En caso contrario, devuelve el valor de error (_null_).

Tras esto, se inicializan las estructuras necesarias. Se genera una lista de celdas (_open_) para la lista abierta y se inserta como primer valor la casilla de salida. Por el contrario, la lista de celdas cerradas (_closed_) se inicializa con el resultado de pedirle al mapa todas las celdas obstáculo (_cellWall_) existentes. Dado que no se deben usar incluir en la ruta, pasan directamente a la lista cerrada.

Para almacenar los datos de los valores _g_ y _f_ para cada casilla, se genera dos _HashMaps_, cuyos valores iniciales son Inicio-0 y 0-distancia al final para _g_ y _f_ respectivamente. Con todos los valores inicializados, se pasa al cálculo iterativo (del que sale tan solo si la lista abierta se queda vacía para devolver un error _null_).

Para empezar la iteración, se extrae de _open_ la casilla con menor coste f, y si se trata de la casilla final, se devuelve la ruta reconstruida con _reconstructedPath_ (se describirá más adelante). 

Si por el contrario aún no se ha alcanzado el final, se elimina la casilla de la lista abierta, pasa a cerrada y se evalúan todas las casillas adyacentes a la misma.

Dicha evaluación se descarta si la celda ya está en la lista cerrada o si su coste _G_ es mayor que otro almacenado para la misma casilla. Dicha _G_ es el resultado de sumarle la _g_ de la casilla actual a la distancia de la actual a la evaluada. Si aún no está en abierta, se guarda en la lista.

Por otro lado, para poder reconstruir posteriormente el camino, se guarda el par casilla evaluada-casilla actual, de modo que si se selecciona dicha casilla se puede saber de dónde ha venido (_cameFrom_). 

Por último, se almacena el valor de _g_ para esa casilla y se calcula h para guardar el _f_ total de la evaluación.

Se repite este proceso para todas las adyacentes y el bucle mayor continúa hasta que se encuentra la casilla final o se concluye que no hay camino posible.
```java
private static ArrayList<Cell> reconstructedPath(SimpleMap board, Cell current, Map<Cell, Cell> cameFrom){
	ArrayList<Cell> result = new ArrayList<Cell>();
	
	while (current != null) {
		Cell previous = cameFrom.get(current);
		result.add(current);
		current = previous;
	}	
	return result;
}
```
La función _reconstructedPath_ es la encargada de, dado el mapa de `cameFrom` y la casilla final del camino (`current`) reconstruir el camino que se ha seguido para llegar a dicha casilla.

Para ello se declara una lista de celdas (_result_) a la que se le va añadiendo la casilla apuntada por `current`, cuyo valor va actualizándose buscando en el mapa de qué casilla viene (`previous = cameFrom.get(current)`). El bucle acaba cuando la casilla apuntada por `current` no está asociada a una casilla previa.

### WAY-POINT MAP CONTROLLER
Para implementar el A* en un mapa con puntos intermedios, se ha añadido una función en la clase `SimpleMapController` que permite realizar el A* con parámetros distintos. En lugar de obtener los puntos iniciales y finales del `SimpleMap`, se pasan por parámetro. Esto permitirá ser invocado de forma iterativa por el `WayMapController` entre los puntos intermedios.

Así, el funcionamiento del controlador es llamar de forma iterativa a aStar entre cada par de celdas de la lista de _WayPoints_.

```java
public static ArrayList<Cell> stepAStar(WayPointMap board) {
	ArrayList<CellWayPoint> list = board.getWayPoints();
	ArrayList<Cell> path = new ArrayList<Cell>();
	int nextIndex = 1;
	if (list.size()<2) return null;	
	else {	
		CellWayPoint second = list.get(0);
		CellWayPoint first = null;
		
		while (nextIndex < list.size()) {
			first = second;
			second = list.get(nextIndex);
			ArrayList<Cell> temp = new ArrayList<Cell>();
			temp = SimpleMapController.aStar(board, first, second);
			if(temp == null) return null;
			else {
				path.addAll(temp);
				nextIndex++;
			}
		}
		return path;
	}
}
```
### HEIGHT MAP CONTROLLER
Por último, se ha ampliado el `WayMapController`, que redefine el A* para la última de las ampliaciones. Contiene la misma función iterativa invocada por la vista (que resuelve la ruta para cada tramo) y una nueva instrucción dentro del A*: 

`if(!validSlope(current, evaluating, slope)) continue;` 

que descarta la casilla candidata si la diferencia de altura entre ambas es mayor que la máxima permitida. Para resolver ese caso se implementa la función:
```java
private static boolean validSlope(Cell current, Cell ady, int slope) {
	int currentSlope= Math.abs(((CellHeight) current).getHeight()-((CellHeight) ady).getHeight());	
	if(currentSlope<=slope) return true;
	return false;
}
```
Contenida en la clase `HeightMapController`, e invocada cada vez que se evalúa una casilla, resuelve la nueva variable de esta ampliación.

# CONCLUSIÓN

Aunque existen muchas clases, la mayor parte del procesamiento lógico se lleva a cabo en el paquete _controllers_, que a su vez adaptan el algoritmo A* del _SimpleMapController_ para los casos específicos de cada ampliación.

El paquete _business_ contiene todas las representaciones de datos, bastante simples, pero con funciones críticas para una implementación sencilla del algoritmo.

El paquete _view_ contiene las 3 vistas asociadas a las ampliaciones de la práctica (básica, con puntos de ruta y con diferentes alturas). Contienen gran cantidad de código relativo al procesamiento de una interfaz intuitiva que represente los problemas a solucionar.
