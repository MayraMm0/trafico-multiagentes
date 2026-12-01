# Simulación de tráfico multiagentes en una ciudad 3D

Simulación de tráfico en una ciudad ficticia donde coches, semáforos y un coordinador son agentes modelados en **Python con Agentpy**, visualizados en una ciudad 3D hecha con **PyOpenGL y pygame**.

Evidencia 2 · *Modelación de sistemas multiagentes con gráficas computacionales* · Tecnológico de Monterrey, Campus Puebla.

## Descripción

La ciudad mide 50 m × 40 m (cuadrícula de 20 × 25 celdas de 2 m) y tiene 6 intersecciones con semáforo.

- **Coches (n):** avanzan, frenan, giran, ceden el paso y piden permiso para cruzar.
- **Semáforos (12):** muestran la luz que les ordena el Coordinador.
- **Coordinador (1):** decide qué fase pasa en cada cruce según el valor de Shapley, la cola de coches y el tiempo de espera.

La lógica y los gráficos comparten el mismo mapa (`graficas/ciudad/mapa.py`) y se sincronizan cada 0.5 s.

## Cómo correrlo

Requisitos: Python 3.10 o superior.

```bash
git clone https://github.com/MayraMm0/trafico-multiagentes.git
cd trafico-multiagentes
pip install -r requirements.txt
python -m graficas.main
```

Ejecuta siempre con `python -m` desde la raíz del repo.

Otros modos:

```bash
python -m graficas.ciudad.mainCiudad   # solo la ciudad
python -m agentes.prueba_mundo         # pruebas de la lógica en consola
```

## Mapa

![Mapa lógico de la ciudad](docs/mapa_logico.png)

## Diagrama de clases

![Diagrama de clases](docs/diagrama_clases.png)

## Estructura

```
agentes/    Lógica multiagente (Coche, Semáforo, Coordinador, MundoModelo)
graficas/   Ciudad 3D, coches y semáforos
docs/       Diagramas
```

## Equipo

- Mayra Miranda Moreno
- María José Serrano Notario
- Rafael Veana Hernández
