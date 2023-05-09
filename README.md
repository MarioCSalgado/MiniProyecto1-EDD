# MiniProyecto1-EDD: ListArr en C++

Mini proyecto del curso **Estructuras de Datos** (Universidad de Concepción, 2023). Grupo 36: Catalina Constanza Bravo Hernández, Juan Ignacio Carvajal Ramírez y Mario César Salgado Orellana.

Implementamos **ListArr**, una lista enlazada de arreglos de capacidad `b`, con inserción por la izquierda, por la derecha y en cualquier índice, búsqueda y eliminación en los extremos. La interfaz está en `ListArrADT.h`.

`main.cpp` mide el tiempo promedio de inserción y búsqueda con n = 10.000 y 100.000 elementos y b = 1, 64, 128 y 256, y lo compara con un arreglo y con `std::list`.

## Compilar y ejecutar

```bash
g++ -o main main.cpp ListArr.cpp ListArrNode.cpp
./main
```
