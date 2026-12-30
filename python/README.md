# python/

Código en **Python puro** (sin ROS): prototipos de algoritmos, pruebas y análisis.

- `src/`: módulos reutilizables (funciones, clases). Si un nodo de ROS los necesita, impórtalos
  desde aquí en vez de copiar el código.
- `notebooks/`: cuadernos de Jupyter para pruebas, análisis de resultados y gráficas.

Lo normal es desarrollar aquí un algoritmo y, cuando funcione, llevarlo a un paquete de ROS en
`catkin_ws/src/`.
