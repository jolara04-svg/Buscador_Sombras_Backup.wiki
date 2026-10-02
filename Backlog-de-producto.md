# Backlog de producto

El **Product Backlog** es la lista priorizada de todo lo que el producto necesita. Aquí se recogen las Historias de Usuario (HU), sus prioridades, tamaños y el sprint en el que se abordan.

- **Tablero Kanban:** [enlace a Projects](https://github.com/usuario/repo/projects/1)
- **Issues:** [enlace a issues](https://github.com/usuario/repo/issues)
- **Plantilla de HU:** [Plantilla-HU](Plantilla-HU)

## Cómo leer esta tabla

| Campo | Significado |
|---|---|
| **ID** | Identificador único de la HU (HU-01, HU-02…). |
| **Título** | Nombre corto y claro. |
| **Rol** | Tipo de usuario: peatón, ciclista, conductor, usuario, admin. |
| **Quiero** | Acción que quiere realizar. |
| **Para** | Beneficio o valor que obtiene. |
| **Prioridad** | Alta / Media / Baja. |
| **Tamaño** | S / M / L o puntos de historia. |
| **Sprint** | Sprint en el que se aborda (si ya está asignada). |
| **Issue** | Enlace al issue de GitHub. |
| **Estado** | Pendiente / En sprint / Hecho. |
| **Épica** | Agrupación temática. |

## Historias de usuario

| ID | Título | Rol | Quiero | Para | Prioridad | Tamaño | Sprint | Issue | Estado | Épica |
|---|---|---|---|---|---|---|---|---|---|---|
| HU-01 | Mapa con mi ubicación | Peatón | ver mi ubicación en un mapa | orientarme | Alta | M | 1 | # | Pendiente | Visualización |
| HU-02 | Visualización 3D del campus | Usuario | visualizar el campus en 3D con edificios y árboles | orientarme | Alta | L | 1 | # | Pendiente | Visualización |
| HU-03 | Navegación y cambio de vista | Usuario | rotar, hacer zoom y alternar 2D/3D | explorar el campus cómodamente | Alta | M | 2 | # | Pendiente | Visualización |
| HU-04 | Posición solar por fecha y hora | Usuario | ver la posición del sol para una fecha y hora | entender la iluminación del campus | Alta | M | 2 | # | Pendiente | Simulación solar |
| HU-05 | Simulación horaria del sol | Usuario | simular el paso del tiempo | ver cómo cambia la posición del sol | Alta | M | 2 | # | Pendiente | Simulación solar |
| HU-06 | Proyección de sombras | Usuario | ver las sombras proyectadas por edificios y árboles | identificar zonas de sombra | Alta | L | 2 | # | Pendiente | Simulación solar |
| HU-07 | Consulta de sombra por hora | Usuario | seleccionar una hora concreta | ver dónde habrá sombra | Media | M | 3 | # | Pendiente | Simulación solar |
| HU-08 | Consulta de sombra por punto | Usuario | seleccionar un punto del mapa | saber a qué horas estará a la sombra | Media | M | 3 | # | Pendiente | Simulación solar |
| HU-09 | Evolución estacional de la sombra | Usuario | comparar la sombra en distintas estaciones | planificar rutas o estancias futuras | Baja | L | 3 | # | Pendiente | Simulación solar |
| HU-10 | Selección de origen y destino | Peatón / Ciclista | seleccionar origen y destino | calcular una ruta entre ambos | Alta | S | 2 | # | Pendiente | Rutas |
| HU-11 | Búsqueda de lugares | Usuario | buscar lugares por nombre | seleccionar origen, destino o aparcamiento rápidamente | Alta | M | 2 | # | Pendiente | Búsqueda |
| HU-12 | Ruta más rápida | Peatón / Ciclista | ver la ruta más rápida entre dos puntos | llegar cuanto antes | Alta | M | 2 | # | Pendiente | Rutas |
| HU-13 | Ruta más sombreada | Peatón / Ciclista | ver la ruta con más sombra entre dos puntos | reducir el calor | Alta | L | 3 | # | Pendiente | Rutas |
| HU-14 | Ruta equilibrada | Peatón / Ciclista | ver una ruta que equilibre sombra y tiempo | no dar un rodeo excesivo | Media | M | 3 | # | Pendiente | Rutas |
| HU-15 | Preferencias de ruta | Peatón / Ciclista | ajustar la importancia de la sombra frente a distancia o tiempo | elegir la ruta según mis preferencias | Media | M | 3 | # | Pendiente | Rutas |
| HU-16 | Aparcamiento con sombra | Conductor | saber qué zonas de aparcamiento tendrán sombra durante mi estancia | evitar que el coche se caliente | Media | M | 3 | # | Pendiente | Aparcamiento |
| HU-17 | Probabilidad de plaza libre | Conductor | conocer la probabilidad de que haya una plaza libre en una zona y franja horaria | decidir dónde dirigirme | Baja | L | 3 | # | Pendiente | Aparcamiento |
| HU-19 | Reportar cambios en el mapa | Usuario | reportar cambios en el mapa (árboles, edificios, sombras, aparcamiento) | mantener precisas las recomendaciones | Baja | L | 3 | # | Pendiente | Comunidad |

> **Nota:** algunas HU pueden dividirse en tareas más pequeñas. En ese caso, se crean nuevas filas con ID `HU-XXa`, `HU-XXb`, etc.

## Épicas

- **Visualización:** HU-01, HU-02, HU-03.
- **Simulación solar:** HU-04 a HU-09.
- **Rutas:** HU-10, HU-12, HU-13, HU-14, HU-15.
- **Búsqueda:** HU-11.
- **Aparcamiento:** HU-16, HU-17.
- **Comunidad:** HU-19.

## Criterios de aceptación

Los criterios detallados de cada HU se encuentran en su página individual o en el issue correspondiente. En esta tabla solo se resume la información principal.

## Estados

- **Pendiente:** aún no se ha empezado.
- **En sprint:** está en el Sprint Backlog actual.
- **Hecho:** completada y validada.

## Priorización

Se usa una escala simple:

- **Alta:** imprescindible para el MVP.
- **Media:** importante, pero no bloquea el MVP.
- **Baja:** deseable, se aborda si hay tiempo.

## Actualización

Este backlog se revisa al final de cada sprint. Las HU pueden añadirse, eliminarse, dividirse o repriorizarse según el feedback y los resultados.
