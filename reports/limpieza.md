# Reglas de limpieza aplicadas

Filas de entrada: **66,321**

| Regla | Qué corrige | Filas | % | Acción |
|---|---|---:|---:|---|
| R1 | Plazas con dos nombres (Ibagué La 21, Pereira La 41) | 963 | 1.452% | corrige |
| R2 | Etiquetas de grupo inconsistentes (7 -> 3) | 512 | 0.772% | corrige |
| R3 | Precio fuera de [100, 100,000] | 0 | 0.0% | marca |
| R4 | Precio idéntico 3+ días seguidos | 9,198 | 13.869% | marca |
| R5 | Atípico dentro de su serie (|z MAD| > 5.0) | 456 | 0.688% | marca |
| R6 | Día posterior a un puente (>3 días sin publicación) | 4,764 | 7.183% | marca |
| R7 | Serie con cobertura >= 95% (panel fijo) | 13,499 | 20.354% | marca |

> Las reglas marcadas como *marca* no eliminan filas: agregan una columna booleana para que el análisis decida.