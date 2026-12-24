# Reglas de limpieza aplicadas

Filas de entrada: **69,618**

| Regla | Qué corrige | Filas | % | Acción |
|---|---|---:|---:|---|
| R1 | Plazas con dos nombres (Ibagué La 21, Pereira La 41) | 1,010 | 1.451% | corrige |
| R2 | Etiquetas de grupo inconsistentes (7 -> 3) | 512 | 0.735% | corrige |
| R3 | Precio fuera de [100, 100,000] | 0 | 0.0% | marca |
| R4 | Precio idéntico 3+ días seguidos | 9,664 | 13.881% | marca |
| R5 | Atípico dentro de su serie (|z MAD| > 5.0) | 478 | 0.687% | marca |
| R6 | Día posterior a un puente (>3 días sin publicación) | 4,764 | 6.843% | marca |
| R7 | Serie con cobertura >= 95% (panel fijo) | 14,164 | 20.345% | marca |

> Las reglas marcadas como *marca* no eliminan filas: agregan una columna booleana para que el análisis decida.