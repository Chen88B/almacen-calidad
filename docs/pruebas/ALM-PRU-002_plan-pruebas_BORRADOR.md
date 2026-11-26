# ALM-PRU-002 Plan de pruebas del sistema de almacén químico

Versión: 0.1 BORRADOR (previo a la ejecución)
Fecha de redacción: 26 de noviembre de 2026
Responsable: Emilio Rodríguez Castañeda (ingeniero de calidad)
Proyecto: SQAP-ALMACEN-001, componente 7 (pruebas del producto)
Producto bajo prueba: repositorio de código `almacen-quimico-privado`, commit `38ef3c1`, clon limpio `almacen-pruebas`.

Este borrador se versiona ANTES de ejecutar cualquier caso. Los resultados esperados salen de los requisitos funcionales (RF) y no funcionales (RNF) levantados del código y de los valores de configuración reales (MAX_REQUESTS_LIMIT 1, MAX_USER_DEBT 500, horario 09:00 a 18:00 todos los días). Las columnas de resultado obtenido y estado se llenan hasta la ejecución.

## 1. Alcance

Dentro del alcance: inicio de sesión, creación de solicitudes y sus límites, límite de adeudo, cambio de estado de solicitudes, permisos por rol, descarga de reportes, PWA, CSRF y suite automatizada existente.

Fuera del alcance: envío de correo de recuperación de contraseña (RF-03, requiere SMTP real), escáner QR con cámara (RF-24), pruebas de carga, pruebas sobre datos reales de alumnos.

## 2. Estrategia

- Técnicas: partición de equivalencia (EP), análisis de valores límite (VL), tabla de decisión (TD), transición de estados (TE) y conjetura de errores (CE).
- Los casos de interfaz se ejecutan en el navegador con capturas. Los casos de servidor (permisos, CSRF, transiciones, descargas) se ejecutan con el cliente de pruebas de Django dentro del contenedor, para registrar códigos de estado exactos.
- El criterio de riesgo manda el orden: primero R1 (falta de revalidación en servidor), luego R3, R2, R4 y R5.

## 3. Entorno y datos

- Docker Compose con servicios `web` y `db` (MySQL 8.0.39), Django 5.0.6, DEBUG en False.
- Datos inventados, cargados con `seed_pruebas.py`:

| Usuario | Perfil | Rol | Condición |
|---|---|---|---|
| prb_alumno1 | sí | alumno | sin solicitudes ni adeudos |
| prb_alumno2 | sí | alumno | una solicitud pending (1 Matraz) |
| prb_alumno3 | sí | alumno | adeudo pendiente de 499 |
| prb_alumno4 | sí | alumno | adeudo pendiente de 500 |
| prb_alumno5 | NO | alumno | sin Profile |
| prb_almacen | sí | staff | view/change order y view/change debt |
| prb_almacen2 | sí | staff | solo view/change order |

- Artículos: Matraz Erlenmeyer 250 ml (costo 150, límite 2, 3 unidades), Probeta 100 ml (200, límite 1, 1 unidad), Vaso de precipitado (499, límite 1, 2 unidades), Pipeta (500, límite 1, 2 unidades).
- Las pruebas de fechas se hacen con fecha de pedido del día siguiente (viernes 27 de noviembre de 2026) porque el sistema rechaza pedidos en el pasado.

## 4. Criterios

Criterios de entrada (todos deben cumplirse antes de ejecutar):

1. Sistema arriba desde el commit 38ef3c1 con árbol limpio.
2. Datos de prueba cargados (9 usuarios, 4 artículos, 8 unidades, 3 órdenes, 2 adeudos).
3. Este plan versionado en `almacen-calidad` con fecha anterior a la primera ejecución.

Criterios de salida (se evalúan al final):

1. 100 % de los casos ejecutados o declarados bloqueados con motivo.
2. Al menos 80 % de los casos ejecutados en estado Pasó.
3. Todo defecto de severidad Alta registrado como issue y con disposición (corregir o aceptar el riesgo).
4. Los 16 casos cubren todos los riesgos de prioridad 6 o más (R1 y R2).
5. Suite automatizada existente sin fallos.

Escala de severidad: Alta (permite saltarse una regla de negocio o seguridad, o provoca error 500), Media (comportamiento incorrecto con alternativa), Baja (mensaje, texto o presentación).

## 5. Casos de prueba

Convención: PRB = datos de prueba, E = resultado esperado.

### CP-01 Inicio de sesión por rol (EP, RF-01, RNF-05)
- Entrada: login con prb_alumno1 y luego con prb_almacen, contraseñas correctas.
- E: el alumno llega a `/requests/active/` y el staff llega a `/warehouse`. Ambos con estado 200 tras la redirección.

### CP-02 Credenciales inválidas (EP, RF-01)
- Entrada: usuario prb_alumno1 con contraseña incorrecta.
- E: permanece en la pantalla de login, muestra el mensaje de error estándar de AuthenticationForm y no se crea sesión.

### CP-03 Usuario autenticado sin perfil (EP, RF-09, R1)
- Entrada: login con prb_alumno5 (sin Profile) y abrir `/requests/active/`.
- E: la página carga (200) y muestra la alerta de perfil incompleto con el enlace para completarlo. No debe haber error 500.

### CP-04 Límite de unidades por artículo (VL, RF-06)
- Entrada: prb_alumno1 solicita Matraz (límite 2) con cantidad 3.
- E: rechaza con el mensaje "Solo se pueden solicitar 2 unidad(es) de 'Matraz Erlenmeyer 250 ml (PRUEBA)' por alumno." y no crea orden.
- Valores límite: 2 se acepta (se cubre en CP-06) y 3 se rechaza.

### CP-05 Horario de pedido (VL, RF-06)
- Entrada: prb_alumno1 pide 1 Matraz para el día siguiente con hora 08:59, 09:00, 18:00 y 18:01.
- E: 08:59 rechazada por hora antes de apertura. 09:00 aceptada. 18:00 aceptada (la regla dice "después de cierre", y 18:00 no es posterior al cierre). 18:01 rechazada por hora después de cierre.
- Nota: el requisito no aclara si el cierre es inclusivo. Se registra como ambigüedad. Cada orden creada se cancela antes del siguiente valor.

### CP-06 Solicitud válida (EP, RF-06, RF-10)
- Entrada: prb_alumno1 pide 2 Matraz para el día siguiente a las 10:00.
- E: mensaje "La orden se ha creado exitosamente.", orden en estado pending con 2 unidades y fecha de devolución del día siguiente al pedido a las 18:00.

### CP-07 Límite de solicitudes activas (TD, RF-07, R1)
- Precondición: prb_alumno1 con la orden pending de CP-06.
- Entrada: crear una segunda solicitud (por interfaz y por POST directo con el cliente de pruebas).
- E: el límite es 1, así que la segunda solicitud se rechaza con mensaje y no se crea la orden. La pantalla de inicio muestra el aviso de bloqueo.

### CP-08 Límite de adeudo (VL, RF-08, R1)
- Entrada: inicio de sesión de prb_alumno3 (adeudo 499) y de prb_alumno4 (adeudo 500). Se intenta crear una solicitud con cada uno.
- E: prb_alumno3 puede solicitar (499 es menor que 500). prb_alumno4 ve "Has excedido el límite de adeudo…" y no puede crear solicitud (500 alcanza el límite, la regla es mayor o igual). El bloqueo debe valer también en el servidor.

### CP-09 Cancelar solicitud (TE, RF-11)
- Entrada: prb_alumno1 cancela su orden pending.
- E: mensaje "La orden ha sido cancelada.", estado cancelled y las unidades quedan disponibles. Un segundo intento de cancelar la misma orden no cambia el estado.

### CP-10 Entregar y disponibilidad (TE, RF-13, RF-10)
- Entrada: prb_almacen entrega la orden pending de prb_alumno2.
- E: mensaje "La orden ha sido marcada como entregada.", estado delivered y la unidad PRB-ERL-001 deja de aparecer como disponible en el catálogo.

### CP-11 Transición inválida (TE, Order.change_status)
- Entrada: desde el shell, intentar cambiar una orden pending directamente a returned.
- E: se rechaza con "Transición no válida de pending a returned." y el estado no cambia.

### CP-12 Matriz de permisos (TD, RF-12, RF-18, RNF-05, R3)
- Entrada: con el cliente de pruebas: (a) prb_alumno1 abre `/warehouse`, (b) prb_almacen2 abre la lista de adeudos, (c) prb_almacen2 marca un adeudo como pagado, (d) prb_almacen marca un adeudo como pagado.
- E: (a) acceso denegado (403 o redirección a login), (b) y (c) denegados, (d) permitido con el mensaje "El adeudo ha sido marcado como pagado.".

### CP-13 Descarga de reportes sin sesión (CE, RF-26 a RF-29, RNF-05, R3)
- Entrada: usuario anónimo solicita cada descarga de Excel.
- E: cada ruta exige autenticación y rol staff, así que responde con redirección a login o 403, nunca 200 con archivo.

### CP-14 PWA y service worker (EP, RNF-01, RNF-02, R2)
- Entrada: solicitar `/manifest.json`, `/serviceworker.js` y `/offline/`.
- E: las tres responden 200, el manifest tiene nombre y modo standalone, y el service worker no intercepta peticiones POST.

### CP-15 Protección CSRF (EP, RNF-04)
- Entrada: POST de login y de creación de solicitud sin token CSRF, con el cliente de pruebas en modo de verificación CSRF.
- E: ambas responden 403.

### CP-16 Suite automatizada existente (RNF-11)
- Entrada: ejecutar los 16 tests con `almacen/test_settings.py`.
- E: 16 pruebas ejecutadas, 0 fallos, 0 errores.

## 6. Trazabilidad y cobertura

| Requisito | Casos |
|---|---|
| RF-01 | CP-01, CP-02, CP-03 |
| RF-06 | CP-04, CP-05, CP-06 |
| RF-07 | CP-07 |
| RF-08 | CP-08 |
| RF-09 | CP-03 |
| RF-10 | CP-06, CP-10 |
| RF-11 | CP-09 |
| RF-12, RF-18 | CP-12 |
| RF-13 | CP-10 |
| RF-26 a RF-29 | CP-13 |
| Order.change_status | CP-11 |
| RNF-01, RNF-02 | CP-14 |
| RNF-04 | CP-15 |
| RNF-05 | CP-01, CP-12, CP-13 |
| RNF-11 | CP-16 |

Requisitos funcionales cubiertos: RF-01, 06, 07, 08, 09, 10, 11, 12, 13, 18, 26, 27, 28 y 29, es decir 14 de 30 (47 %). Los 16 restantes no se prueban en esta ronda (recuperación de contraseña, perfil, devolución con adeudos, reportes con datos, QR y admin) y se declaran como alcance pendiente.

| Riesgo | Prioridad | Casos |
|---|---|---|
| R1 sin revalidación en servidor | 9 | CP-03, CP-07, CP-08 |
| R2 service worker | 6 | CP-14 |
| R3 permisos | 4 | CP-12, CP-13 |
| R4 datos de prueba | 4 | Entorno y datos (sección 3) |
| R5 sin fecha de cambio de estado | 4 | CP-09 y CP-10 (se observa si el registro guarda la fecha) |

## 7. Registro de resultados (se llena en la ejecución)

| Caso | Resultado obtenido | Estado | Evidencia | Defecto |
|---|---|---|---|---|
| CP-01 a CP-16 | pendiente | pendiente | pendiente | pendiente |

## 8. Registro de defectos

Cada defecto se registra como issue en `almacen-calidad` con: identificador (D-NN), caso, pasos, resultado esperado, resultado obtenido, severidad, commit bajo prueba 38ef3c1 y evidencia.

Defecto candidato ya observado antes de la ejecución formal: el usuario `emilio` (sin Profile) recibe error 500 en `/` y en `/warehouse` y el usuario autenticado sin perfil recibe 500 en `/requests/active/`. Se confirmará o descartará con CP-03.