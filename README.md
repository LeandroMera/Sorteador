Sorteador de Ganadores

Aplicación de escritorio en Java Swing que permite realizar sorteos aleatorios de ganadores. Los usuarios pueden seleccionar un mes, definir la cantidad de ganadores y obtener los resultados en una tabla.

Características

Interfaz gráfica amigable con Java Swing.

Selección del mes del sorteo mediante ComboBox.

Ingreso de la cantidad de ganadores.

Generación aleatoria de números de ganadores.

Resultados mostrados en una tabla (JTable).

Botón de Limpiar para reiniciar la aplicación.

Tecnologías utilizadas

Java 8+

Java Swing para la interfaz gráfica

Instalación y ejecución

Clonar el repositorio:

git clone https://github.com/tuUsuario/tuRepositorio.git


Abrir el proyecto en tu IDE favorito (NetBeans, IntelliJ, Eclipse).

Ejecutar la clase principal Principal.java.

java igu.Principal

Estructura del proyecto
igu
│
├── Principal.java  # Ventana principal de la aplicación (GUI)

Uso

Abrir la aplicación.

Seleccionar el mes del sorteo desde el ComboBox.

Ingresar la cantidad de ganadores en el campo de texto.

Presionar Sortear para generar los ganadores aleatoriamente.

Los resultados se muestran en la tabla con número de orden y descripción del ganador.

Presionar Limpiar para reiniciar los datos y realizar un nuevo sorteo.

Ejemplo de la tabla de ganadores
#	Ganador
1	Ganador 542 - Mes: 03
2	Ganador 127 - Mes: 03
3	Ganador 899 - Mes: 03
