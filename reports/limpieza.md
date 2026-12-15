# Reglas de limpieza aplicadas

Filas de entrada: **67,121**

| Regla | Qué corrige | Filas | % | Acción |
|---|---|---:|---:|---|
| R1 | Plazas con dos nombres (Ibagué La 21, Pereira La 41) | 963 | 1.435% | corrige |
| R2 | Etiquetas de grupo inconsistentes (7 -> 3) | 512 | 0.763% | corrige |
| R3 | Precio fuera de [100, 100,000] | 0 | 0.0% | marca |
| R4 | Precio idéntico 3+ días seguidos | 9,307 | 13.866% | marca |
| R5 | Atípico dentro de su serie (|z MAD| > 5.0) | 479 | 0.714% | marca |
| R6 | Día posterior a un puente (>3 días sin publicación) | 4,764 | 7.098% | marca |
| R7 | Serie con cobertura >= 95% (panel fijo) | 13,647 | 20.332% | marca |

> Las reglas marcadas como *marca* no eliminan filas: agregan una columna booleana para que el análisis decida.