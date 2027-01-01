# Reglas de limpieza aplicadas

Filas de entrada: **71,362**

| Regla | Qué corrige | Filas | % | Acción |
|---|---|---:|---:|---|
| R1 | Plazas con dos nombres (Ibagué La 21, Pereira La 41) | 1,036 | 1.452% | corrige |
| R2 | Etiquetas de grupo inconsistentes (7 -> 3) | 512 | 0.717% | corrige |
| R3 | Precio fuera de [100, 100,000] | 0 | 0.0% | marca |
| R4 | Precio idéntico 3+ días seguidos | 9,865 | 13.824% | marca |
| R5 | Atípico dentro de su serie (|z MAD| > 5.0) | 530 | 0.743% | marca |
| R6 | Día posterior a un puente (>3 días sin publicación) | 5,135 | 7.196% | marca |
| R7 | Serie con cobertura >= 95% (panel fijo) | 14,533 | 20.365% | marca |

> Las reglas marcadas como *marca* no eliminan filas: agregan una columna booleana para que el análisis decida.