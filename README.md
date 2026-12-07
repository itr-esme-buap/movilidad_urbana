# Sistema de Movilidad Urbana Inteligente - Propuesta B

Simulador de red vial en Python que compara 4 algoritmos de búsqueda de rutas.

## Algoritmos implementados
- DFS Iterativo (Pila)
- DFS Recursivo
- BFS (Fila)
- Greedy Euclidiano

## Cómo ejecutarlo
Si es notebook, abre `movilidad urbana.ipynb` en Google Colab / Jupyter.
Si es .py:
```bash
python movilidad_urbana.py
python movilidad_urbana.py --test
python movilidad_urbana.py --test
```

## Manejo de errores
- Valida que la cantidad de lugares sea entero entre 10 y 40
- Valida que origen y destino existan y sean distintos
- Controla pila/fila vacía con IndexError
- Controla error al escribir reporte_ciudad.txt con OSError

## Estructuras de datos propias
- CaminoEnlazado (lista enlazada)
- PilaLIFO
- FilaFIFO
