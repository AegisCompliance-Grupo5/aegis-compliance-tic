# Catálogo único de IDs de riesgo

**Proyecto:** Aegis-Compliance TIC · Grupo 5 · **Versión:** 1.0 · 22/12/2026 · **Autor:** Raúl Díaz Romero · **Revisor par:** Juan Jesús García Valdecasas

Estos 12 IDs se usan **igual** en las cinco evidencias. La matriz de la EP-01 (Juan Jesús) desarrolla cada riesgo con su probabilidad, impacto, controles, riesgo residual y propietario. Si se cambia o añade un riesgo, se actualiza primero este catálogo.

| ID | Riesgo | Origen en el caso | Desarrolla la tipificación | Aparece en |
|----|--------|-------------------|----------------------------|------------|
| R-01 | Acceso no autorizado a datos de terceros con credenciales privilegiadas compartidas, sin MFA ni registro inmutable | Hecho 1 | Gonzalo (EP-03) | EP-01, EP-02, EP-03 |
| R-02 | Apropiación y uso de secretos empresariales de un competidor (remisión a preventa) | Hecho 1 | Gonzalo (EP-03) | EP-01, EP-03 |
| R-03 | Soborno o tráfico de influencias en la licitación por el vínculo familiar del subcontratista con el técnico de pliegos | Hecho 2 | Raúl · ver `04_Riesgos_Hecho2_R03_R04.md` | EP-01, EP-05 |
| R-04 | Colusión con proveedores TI y consultora intermediaria sin homologar | Hecho 2 | Raúl · ver `04_Riesgos_Hecho2_R03_R04.md` | EP-01, EP-05 |
| R-05 | Sabotaje informático interno (daños a datos o sistemas) | Enunciado | Juan Jesús (EP-01) | EP-01 |
| R-06 | Uso de software sin licencia | Enunciado | Juan Jesús (EP-01) | EP-01, EP-02 |
| R-07 | Alteración o borrado de logs | Enunciado | Juan Jesús (EP-01) + Gonzalo (EP-03) | EP-01, EP-02, EP-03 |
| R-08 | Fuga de secretos empresariales propios | Enunciado | Juan Jesús (EP-01) | EP-01 |
| R-09 | Brecha de datos personales en el entorno multi-inquilino | Contexto del hecho 1 | Juan Jesús (EP-01) | EP-01, EP-02 |
| R-10 | No disponer de un Sistema interno de información operativo (empresa de 65 trabajadores) | Hecho 1 + Ley 2/2023, art. 10 | Raúl + Antonio (EP-04) | EP-01, EP-04 |
| R-11 | Represalias contra informantes | Ley 2/2023, art. 36 | Raúl (EP-04) | EP-01, EP-04 |
| R-12 | No poder acreditar el "debido control" por falta de protocolo de respuesta forense | Hecho 1 + CP, art. 31 bis | Gonzalo (EP-03) | EP-01, EP-03 |

**Regla:** solo los artículos ya comprobados en el BOE se escriben en la matriz. Si un riesgo todavía no tiene el artículo verificado, se deja la celda como "pendiente" y no se rellena de memoria.
