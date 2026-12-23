# Reglas de limpieza aplicadas

Filas de entrada: **69,259**

| Regla | Qué corrige | Filas | % | Acción |
|---|---|---:|---:|---|
| R1 | Plazas con dos nombres (Ibagué La 21, Pereira La 41) | 986 | 1.424% | corrige |
| R2 | Etiquetas de grupo inconsistentes (7 -> 3) | 512 | 0.739% | corrige |
| R3 | Precio fuera de [100, 100,000] | 0 | 0.0% | marca |
| R4 | Precio idéntico 3+ días seguidos | 9,616 | 13.884% | marca |
| R5 | Atípico dentro de su serie (|z MAD| > 5.0) | 495 | 0.715% | marca |
| R6 | Día posterior a un puente (>3 días sin publicación) | 4,764 | 6.879% | marca |
| R7 | Serie con cobertura >= 95% (panel fijo) | 14,090 | 20.344% | marca |

> Las reglas marcadas como *marca* no eliminan filas: agregan una columna booleana para que el análisis decida.