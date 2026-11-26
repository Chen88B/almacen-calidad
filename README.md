# Almacén de químicos FCQI-UABC: documentos de calidad

Repositorio privado con los documentos controlados del proyecto (SQAP, riesgos, costos, evaluación y acciones).
El código del sistema vive en otro repositorio privado (Chen88B/almacen-quimico-privado).
Plan que rige este repositorio: ALM-DOC-001, SQAP, sección 8.

## Estructura

| Carpeta | Contenido |
|---|---|
| docs/01-planes | ALM-DOC-001 SQAP |
| docs/02-riesgos | ALM-DOC-002 matriz de riesgos |
| docs/03-costos | ALM-DOC-003 costos, roles y herramientas |
| docs/04-evaluacion | ALM-DOC-004 modelo, 005 plan de evaluación, 006 informe |
| docs/05-acciones | ALM-DOC-007 causa raíz y acciones; 008 guía de interacción; 009 catálogo de reglas |
| configuracion | registro_estado.xlsx y solicitudes de cambio (solicitudes/SC-NNN.md), incluidas las rechazadas |
| registros | revisiones, hallazgos, bitácora y capturas. No se versionan como elementos |

## Convención de nombres

`ALM-TIPO-NNN_Nombre-corto_vMAYOR.MENOR.extensión`, por ejemplo `ALM-DOC-001_SQAP_v1.1.docx`.
TIPO: DOC, COD, PRU, CFG, AUT. Documentos: mayor.menor. Software: MAYOR.MENOR.PARCHE.

## Líneas base

Se marcan con etiquetas `LBn-vX.Y`. Las etiquetas no se mueven ni se eliminan.
Si una línea base resulta incorrecta, se crea una nueva versión y se documenta por qué.

## Qué no se sube

Contraseñas, claves, la SECRET_KEY de Django, datos personales de usuarios ni la base de datos real.
Lo que no deba subirse se anota en referencias-externas.md.

## Convención de ramas y commits

- Ramas: `tipo/descripcion-corta`, por ejemplo `docs/convencion-ramas-commits`. Tipos: docs, fix, feat, chore.
- Commits: `tipo: descripción (#n)`, donde n es el número del issue.
- Todo cambio entra por solicitud de incorporación (PR) y lo revisa un integrante distinto del autor, que deja un comentario técnico y lo aprueba antes de fusionarse.