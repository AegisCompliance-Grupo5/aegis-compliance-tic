# Definition of Ready (DoR) y Definition of Done (DoD)

**Proyecto:** Aegis-Compliance TIC · Grupo 5 · Módulo 5026
**Versión:** 1.0 · 22/12/2026 · **Autor:** Raúl Díaz Romero (Scrum Master S1) · **Revisor par:** Juan Jesús García Valdecasas
**Fuente:** SOW del proyecto, apartado 6 (Estándares de calidad).

---

## 1. Definition of Ready (DoR)

Una tarea solo entra en un sprint (columna *Por hacer* del tablero) si cumple **las tres** condiciones:

| # | Condición | Cómo se comprueba |
|---|-----------|-------------------|
| 1 | Las fuentes normativas oficiales y verificables (BOE, DOUE, UNE, ISO, INCIBE, CCN-CERT, AEPD o jurisprudencia real) están identificadas y cargadas en la biblioteca común de Zotero. | La referencia aparece en Zotero y en `00_Gobernanza/05_Referencias_IEEE.md`. |
| 2 | Las dependencias con bloques previos están resueltas o acordadas a nivel de interfaz (por ejemplo, los IDs de riesgo de la EP-01 cerrados antes de citarlos en la EP-02). | La tarea de la que depende está en *Terminado* o el acuerdo está escrito en la issue. |
| 3 | La tarea tiene responsable principal y revisor par asignados, y son personas distintas. | Etiqueta `Resp:` en la issue y revisor indicado en su tabla de detalles. |

## 2. Definition of Done (DoD)

Una tarea solo pasa a *Terminado* si cumple **todos** los criterios. Sin excepciones: un borrador sin citas o sin formato no está terminado.

| # | Criterio | Qué significa en la práctica |
|---|----------|------------------------------|
| 1 | **Rigor normativo verificado** | Cero artículos inventados. Cada artículo citado se ha leído en el texto consolidado del BOE o en la norma oficial. Todas las citas `[n]` corresponden, en orden correlativo, a la bibliografía unificada IEEE (Zotero), sin referencias huérfanas. |
| 2 | **Coherencia transversal** | Se usan los IDs de riesgo de `03_Catalogo_Riesgos.md`, los roles y términos de `02_Glosario.md` y los controles de la EP-01, conectados con el marco previo de la empresa (catálogo de obligaciones ISO 37301, protocolo Compliance Officer/CISO y cláusulas con terceros). |
| 3 | **Calidad técnica y visual** | Respeta la extensión orientativa e incluye los elementos visuales obligatorios: mapa de calor (EP-01), diagrama de flujo (EP-04) y checklist (EP-05). Exportación limpia a .xlsx o .pdf. |
| 4 | **Revisión por pares** | Otro miembro del equipo, distinto del autor, la ha revisado y lo ha dejado escrito como comentario en la issue de GitHub. |
| 5 | **Nomenclatura exacta** | Nombre de archivo según las normas formales, dentro del paquete `5026_Grupo05_AegisCompliance.zip` (pendiente de confirmar con el docente si es *Grupo05* o *Grupo5*). |

## 3. Flujo en el tablero de GitHub

`Por hacer` → `En curso` → (`Bloqueado` si hay un impedimento) → `Revisión por pares` → `Terminado`

- Máximo 1–2 tareas *En curso* por persona.
- Una tarea pasa a *Bloqueado* en cuanto aparece el impedimento, y se avisa en la Daily de ese día.
- El autor pasa la tarea a *Revisión por pares* y avisa a su revisor; solo el revisor la pasa a *Terminado*, tras comprobar la DoD.
- Archivos finales del paquete: `00_Memoria_Ejecutiva_y_Referencias.pdf`, `01_Matriz_Riesgos_ISO31000.xlsx`, `02_Manual_Compliance_Evidencias.pdf`, `03_Dictamen_Pericial_Penal_TIC.pdf`, `04_Protocolo_Tecnico_Canal_Denuncias.pdf`, `05_Procedimiento_Diligencia_Debida_TI.pdf`.
