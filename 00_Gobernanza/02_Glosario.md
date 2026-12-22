# Glosario común del proyecto

**Proyecto:** Aegis-Compliance TIC · Grupo 5 · **Versión:** 1.0 · 22/12/2026 · **Autor:** Raúl Díaz Romero · **Revisor par:** Juan Jesús García Valdecasas

Todas las evidencias usan estos términos **con este mismo nombre**. Si alguien necesita un término nuevo, lo añade aquí antes de usarlo.

## Roles

| Término | Definición acordada | Fuente |
|---------|---------------------|--------|
| **Consejo de Administración** | Órgano de administración de Soluciones Cloud del Sur S.L. Aprueba la política de cumplimiento, designa al Responsable del Sistema y aprueba el procedimiento de gestión de informaciones. | Ley 2/2023, arts. 8.1 y 9.1 [6] |
| **Compliance Officer** | Responsable de la función de cumplimiento: supervisa el sistema de compliance penal y antisoborno y custodia sus evidencias. | ISO 37301 [2]; UNE 19601 [3]; protocolo de funciones previo de la empresa |
| **CISO** | Responsable de seguridad de la información: define y opera los controles técnicos (accesos privilegiados, MFA, logs, cifrado). | Protocolo de funciones previo de la empresa |
| **Responsable del Sistema** | Persona física designada por el órgano de administración para gestionar el Sistema interno de información y tramitar los expedientes de investigación. Si es un órgano colegiado, delega en uno de sus miembros. | Ley 2/2023, art. 8 [6] |
| **Propietario del riesgo** | Persona con la autoridad y la obligación de rendir cuentas para gestionar un riesgo concreto ("dueño del riesgo"). | ISO 31000, 5.4.3 [1] |
| **Informante** | Persona que comunica una infracción a través del Sistema interno de información. | Ley 2/2023 [6] |

## Riesgos (EP-01)

| Término | Definición acordada | Fuente |
|---------|---------------------|--------|
| **Riesgo** | Efecto de la incertidumbre sobre los objetivos. | ISO 31000, 3.1 [1] |
| **Control** | Medida que mantiene y/o modifica un riesgo. | ISO 31000, 3.8 [1] |
| **Riesgo inherente** | Nivel de riesgo antes de aplicar los controles propuestos: probabilidad × impacto. | Convención del proyecto (EP-01) |
| **Riesgo residual** | Nivel de riesgo que queda tras aplicar los controles. | ISO 31000, 6.5.2 [1] |
| **ID de riesgo** | Código R-01 a R-12 del catálogo `03_Catalogo_Riesgos.md`. Es el mismo en las cinco evidencias. | Convención del proyecto |

## Penal y forense (EP-03)

| Término | Definición acordada | Fuente |
|---------|---------------------|--------|
| **Doble vía de imputación** | La persona jurídica responde por delitos cometidos en su nombre y beneficio por sus representantes o directivos (letra a) o por empleados sometidos a su autoridad cuando se han incumplido gravemente los deberes de supervisión, vigilancia y control (letra b). | CP, art. 31 bis.1 [5] |
| **Debido control** | Los deberes de supervisión, vigilancia y control cuyo incumplimiento grave abre la segunda vía de imputación. | CP, art. 31 bis.1.b [5] |
| **Cadena de custodia** | Registro de quién ha tenido cada evidencia digital, cuándo y qué ha hecho con ella, para demostrar que no se ha alterado. | A citar en EP-03 (INCIBE / CCN-CERT) |
| **Hash** | Huella criptográfica (por ejemplo SHA-256) que demuestra que una evidencia no ha cambiado. | A citar en EP-03 |

## Canal de denuncias (EP-04)

| Término | Definición acordada | Fuente |
|---------|---------------------|--------|
| **Sistema interno de información** | Canal de denuncias de la empresa. Obligatorio para empresas del sector privado con 50 o más trabajadores (la empresa tiene 65). | Ley 2/2023, art. 10.1.a [6] |
| **Libro-registro** | Registro no público de las informaciones recibidas y de las investigaciones internas. Los datos no se conservan más de 10 años. | Ley 2/2023, art. 26 ("Registro de informaciones") [6] |
| **Acuse de recibo** | Confirmación al informante en un plazo de 7 días naturales desde la recepción. | Ley 2/2023, art. 9.2.c [6] |
| **Plazo de respuesta** | Máximo 3 meses desde la recepción para responder a las actuaciones de investigación. | Ley 2/2023, art. 9.2.d [6] |
| **Represalia** | Cualquier acto, amenaza o tentativa de perjudicar al informante. Está expresamente prohibida. | Ley 2/2023, art. 36 [6] |

## Antisoborno (EP-05)

| Término | Definición acordada | Fuente |
|---------|---------------------|--------|
| **Socio de negocio** | Proveedor, subcontratista TI o consultora intermediaria con el que la empresa tiene o va a tener relación. | ISO 37001 [4] |
| **Diligencia debida** | Evaluación previa y periódica del riesgo de soborno de un socio de negocio. | ISO 37001 [4] |
| **Conflicto de intereses** | Situación en la que el personal del órgano de contratación tiene un interés personal que puede comprometer su imparcialidad en la licitación. | Ley 9/2017 (LCSP), art. 64 [7] |
| **Red flag** | Señal de alerta que obliga a suspender una contratación hasta aclararla. | ISO 37001 [4] |
| **Paper compliance** | Cumplimiento solo sobre el papel, sin evidencias de que los controles funcionan. Es lo que el proyecto debe evitar. | Enunciado del proyecto |

## Scrum

| Término | Definición acordada |
|---------|---------------------|
| **HU** | Historia de usuario. Su ID es HU-[n.º épica].[n.º] (por ejemplo, HU-01.2). |
| **Épica (EP)** | Entregable grande: EP-01 a EP-06. |
| **DoR / DoD** | Definition of Ready / Definition of Done: ver `01_DoR_DoD.md`. |
| **Revisión por pares** | Validación de una tarea por un miembro distinto de su autor. |

Las referencias [n] corresponden a `05_Referencias_IEEE.md`.
