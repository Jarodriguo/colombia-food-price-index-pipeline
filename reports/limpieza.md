# Reglas de limpieza aplicadas

Filas de entrada: **65,917**

| Regla | Qué corrige | Filas | % | Acción |
|---|---|---:|---:|---|
| R1 | Plazas con dos nombres (Ibagué La 21, Pereira La 41) | 937 | 1.421% | corrige |
| R2 | Etiquetas de grupo inconsistentes (7 -> 3) | 512 | 0.777% | corrige |
| R3 | Precio fuera de [100, 100,000] | 0 | 0.0% | marca |
| R4 | Precio idéntico 3+ días seguidos | 9,144 | 13.872% | marca |
| R5 | Atípico dentro de su serie (|z MAD| > 5.0) | 442 | 0.671% | marca |
| R6 | Día posterior a un puente (>3 días sin publicación) | 4,764 | 7.227% | marca |
| R7 | Serie con cobertura >= 95% (panel fijo) | 13,425 | 20.367% | marca |

> Las reglas marcadas como *marca* no eliminan filas: agregan una columna booleana para que el análisis decida.