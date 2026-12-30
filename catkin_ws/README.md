# catkin_ws/

Espacio de trabajo de **ROS 1**. Solo se sube a Git la carpeta `src/`: `build/`, `devel/`,
`install/` y `logs/` se generan al compilar y ya están en el `.gitignore`.

```bash
cd catkin_ws
catkin_make
source devel/setup.bash
```

> **¿Trabajas en ROS 2?** Renombra esta carpeta a `ros2_ws` y compila con `colcon build`.
> Su `.gitignore` ya está preparado.
