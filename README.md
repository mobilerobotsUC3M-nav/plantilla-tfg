<!--
  ════════════════════════════════════════════════════════════════════════
  PLANTILLA DE TFG · Mobile Robots Group · División de navegación

  Rellena todo lo que está entre [corchetes] y borra este comentario.
  Este README es lo primero que verá tu tutor/a, el tribunal y la persona que
  continúe tu trabajo. Mantenlo al día: sobre todo "Instalación" y "Uso".
  ════════════════════════════════════════════════════════════════════════
-->

# [Título del TFG]

**Autor/a:** [Nombre Apellidos] · **Tutor/a:** [Nombre Apellidos] · **Curso:** [2026/2027]
**Robot / plataforma:** [TurtleBot 2 · ADAM · simulación] · **ROS:** [ROS 1 Noetic · ROS 2 Jazzy]

[Una o dos frases sobre qué hace el proyecto. Por ejemplo: "Planificador de rutas que evita
zonas con personas, probado en el TurtleBot 2 del laboratorio".]

<!-- Si tienes un vídeo o una imagen del resultado, ponla aquí:
![Resultado](docs/figuras/resultado.png)
-->

## Estructura

```text
├── python/          Prototipos y algoritmos en Python puro
│   ├── src/
│   └── notebooks/
├── catkin_ws/src/   Paquetes de ROS
├── data/            Datos pequeños y enlaces a los grandes
├── docs/            Notas y figuras para la memoria
└── requirements.txt Librerías de Python
```

## Requisitos

- Ubuntu [20.04] y ROS [Noetic]
- [Hardware: cámara, láser, GPU...]
- Paquetes de ROS: [p. ej. `ros-noetic-navigation`, `ros-noetic-realsense2-camera`]
- Librerías de Python: ver `requirements.txt`

## Instalación

```bash
# 1. Clonar
git clone git@github.com:mobilerobotsUC3M-nav/[nombre-del-repo].git
cd [nombre-del-repo]

# 2. Dependencias de Python
pip install -r requirements.txt

# 3. Compilar los paquetes de ROS
cd catkin_ws
catkin_make
source devel/setup.bash
```

## Uso

[Los comandos exactos para ejecutar el proyecto, en orden y listos para copiar. Por ejemplo:]

```bash
roslaunch [mi_paquete] [demo.launch]
```

## Datos

[Dónde están los rosbags, datasets o modelos que usa el proyecto. Ver `data/README.md`.]

## Resultados

[Resumen de los resultados principales: una tabla, una gráfica o un enlace a la memoria.]
