# Urban Scooter — End-to-End QA (Web, Mobile, API)

Final project of the TripleTen QA Engineer bootcamp. I tested **Urban Scooter**, a scooter-rental product, on three layers — web app, Android app and REST API — against the written requirements and the Figma designs, and reported every defect in Jira.

## Results at a glance

| Layer | What I did | Result |
|-------|-----------|--------|
| **Web** | 51 checks run in two environments: Chrome 1280×720 and Opera GX 1920×1080, plus a data-validation table for the order form | 26 bugs reported |
| **Mobile (Android)** | 29 test cases on an Android emulator: delivery-day notifications and offline behavior ("no Internet" window) | 12 bugs reported |
| **API** | 57 checks on courier and order endpoints (create, login, delete, track, accept, finish, cancel), comparing status codes and bodies against the API contract | 47 passed, 10 failed — 14 bugs reported |
| **Total** | | **52 bug reports in Jira** (1 Highest, 3 High, 42 Medium, 6 Low) |

## Approach

- **Requirements first:** a mind map of the order flow and its states before writing any check ([mind map](https://drive.google.com/file/d/1Sytk2ePWo1f6AA-OAybqD06tccbKRIxn/view)).
- **Test design:** boundary values and equivalence classes for every form field (name, surname, address, phone, date, rental period, comment).
- **Cross-browser:** every web check was run in Chrome and in Opera, with the result recorded per browser.
- **API evidence:** each API check stores the real request and response (status code + body) so the result can be reproduced.
- **Bug reports:** title, steps to reproduce, expected vs. actual result, environment, severity and a screenshot or response as evidence.

## Example findings

- **Highest — Mobile:** the delivery-day notification never arrives 2 hours before the end of the delivery day (TQS10-39).
- **High — Mobile:** the app crashes when the device is rotated without Internet (TQS10-37).
- **Medium — Web:** the "Yes" button in the order confirmation window does nothing, so no order can be created (TQS10-25).
- **Medium — API:** `PUT /api/v1/orders/finish/:id` answers 200 but the order stays unfinished (TQS10-9).
- **Medium — API:** `GET /api/v1/orders/track?t=abc` returns 500 instead of 400 (TQS10-10).

## Evidence

- [Test documentation (Google Sheets)](https://docs.google.com/spreadsheets/d/1IRKk6lvXyZd0HU8uH3GxP7K0p4FIj9OukfbrJowURYk/edit) — theory answers, web checklist, data-validation table, mobile test cases and API checklist.
- [Screenshots folder (Google Drive)](https://drive.google.com/drive/folders/1btV_a-FaC30Tab3t0cT0y2qfHFVjDUUs) — one screenshot per web and mobile check, named after the check.

## Screenshots

| Bug | Screenshot |
|-----|-----------|
| **TQS10-42** — order status 4 shows the raw placeholder `{{data}}` instead of the rental end date | <img src="screenshots/web-status4-data-placeholder.jpg" width="360"> |
| **TQS10-41 / TQS10-46** — long courier name is cut with "..." and status 2 has no "Cancel order" button | <img src="screenshots/web-status2-name-cut-no-cancel.jpg" width="360"> |
| **TQS10-47** — the "Who is the scooter for" form lets you continue with an empty Address field | <img src="screenshots/web-form-empty-address.jpg" width="420"> |
| **TQS10-40** — Android "No Internet access" window: button text is "OK" instead of "ok" from the design | <img src="screenshots/mobile-no-internet-ok-button.png" width="220"> |

Mind map of the order flow used to plan the web checks: [screenshots/mind-map-order-form.svg](screenshots/mind-map-order-form.svg)

The full set of screenshots (one per check) is in the [Google Drive evidence folder](https://drive.google.com/drive/folders/1btV_a-FaC30Tab3t0cT0y2qfHFVjDUUs).

## All bug reports

Titles are kept in the original Spanish, as they were filed in Jira.

| Key | Area | Priority | Summary |
|-----|------|----------|---------|
| TQS10-1 | API | Medium | API: POST /api/v1/courier crea un repartidor con login de 1 u 11 caracteres (responde 201) |
| TQS10-2 | API | Medium | API: POST /api/v1/courier acepta login con numeros, caracteres especiales, cirilico o espacios (responde 201) |
| TQS10-3 | API | Medium | API: POST /api/v1/courier acepta contrasena de 3 o 5 digitos (responde 201) |
| TQS10-4 | API | Medium | API: POST /api/v1/courier acepta contraseña con letras o caracteres especiales (responde 201) |
| TQS10-5 | API | Medium | API: POST /api/v1/courier acepta firstName de 1 u 11 caracteres (responde 201) |
| TQS10-6 | API | Medium | API: POST /api/v1/courier acepta firstName con números, caracteres especiales o cirílico (responde 201) |
| TQS10-7 | API | Medium | API: DELETE /api/v1/courier/:id no elimina los pedidos vinculados al repartidor |
| TQS10-8 | API | Medium | API: DELETE /api/v1/courier/abc devuelve 500 Internal Server Error en lugar de 400 |
| TQS10-9 | API | Medium | API: PUT /api/v1/orders/finish/:id responde 200 pero el pedido queda con finished false y status 1 |
| TQS10-10 | API | Medium | API: GET /api/v1/orders/track?t=abc devuelve 500 Internal Server Error en lugar de 400 |
| TQS10-11 | API | Medium | API: PUT /api/v1/orders/cancel no acepta track en el cuerpo JSON como indica la documentación (responde 400) |
| TQS10-12 | API | Medium | API: GET /api/v1/orders/track de un pedido cancelado devuelve 404 en lugar del pedido con status -1 |
| TQS10-13 | API | Medium | API: PUT /api/v1/orders/cancel?track=abc devuelve 500 Internal Server Error en lugar de 400 |
| TQS10-14 | Web | Medium | Web: los campos Nombre y Apellido aceptan un valor de solo espacios en Para quién es el scooter |
| TQS10-15 | Web | Medium | Web: el campo Apellido acepta más de 15 caracteres en Para quién es el scooter |
| TQS10-16 | Web | Medium | Web: mensaje de error incorrecto en el campo Apellido (muestra "Introduce un nombre correcto") |
| TQS10-17 | Web | Medium | Web: el campo Dirección rechaza una dirección de 50 caracteres |
| TQS10-18 | Web | Medium | Web: mensaje de error incorrecto en el campo Dirección (muestra "Introduce un número válido") |
| TQS10-19 | Web | Medium | Web: el campo Teléfono acepta de 11 a 13 caracteres en lugar de 10 a 12 |
| TQS10-20 | Web | Medium | Web: mensaje de error incorrecto en el campo Teléfono (muestra "Introduce un número válido") |
| TQS10-21 | Web | Medium | Web: en Fecha de entrega se pueden elegir hoy y fechas pasadas |
| TQS10-22 | Web | Medium | Web: en Fecha de entrega se puede escribir la fecha a mano con el teclado |
| TQS10-23 | Web | Medium | Web: el campo Fecha de entrega no se resalta en azul después de elegir una fecha |
| TQS10-24 | Web | Medium | Web: al presionar Pedir con Fecha de entrega o Periodo de alquiler vacíos no aparece ningún error |
| TQS10-25 | Web | Medium | Web: no se puede crear un pedido, el botón Sí de la ventana ¿Deseas hacer un pedido? no funciona |
| TQS10-26 | Web | Medium | Web: el campo Comentario acepta más de 24 caracteres y caracteres no permitidos |
| TQS10-27 | Web | Medium | Web: Estado del pedido muestra una fecha de entrega distinta a la guardada (7 de diciembre aparece como 8 o 9) |
| TQS10-28 | Web | Medium | Web: presionar Enter en el campo del número de pedido no muestra el pedido |
| TQS10-29 | Web | Medium | Web: el cuarto estado se sustituye por "El periodo de alquiler terminó" en un pedido no entregado |
| TQS10-30 | Web | Medium | Web: Cancelar el pedido muestra "El pedido ha sido cancelado" pero el pedido no se cancela |
| TQS10-31 | Mobile | High | Móvil: Sin Internet, "Iniciar sesión" no muestra la ventana "Sin acceso a Internet" |
| TQS10-32 | Mobile | Medium | Móvil: Sin Internet, "Olvidé la contraseña" muestra otra ventana |
| TQS10-33 | Mobile | Medium | Móvil: Sin Internet, el filtro de estaciones se abre vacío sin avisar |
| TQS10-34 | Mobile | Medium | Móvil: Sin Internet, el botón de salir permite cerrar sesión sin avisar |
| TQS10-35 | Mobile | Medium | Móvil: La ventana "Sin acceso a Internet" se cierra sin tocar su botón |
| TQS10-36 | Mobile | Medium | Móvil: La app gira a orientación horizontal |
| TQS10-37 | Mobile | High | Móvil: La app se cae al girar el dispositivo sin Internet |
| TQS10-38 | Mobile | High | Móvil: "Mis pedidos" muestra cada pedido dos veces |
| TQS10-39 | Mobile | Highest | Móvil: No llega la notificación 2 horas antes del fin del día de entrega |
| TQS10-40 | Mobile | Low | Móvil: El botón de la ventana "Sin acceso a Internet" dice "OK" en lugar de "ok" |
| TQS10-41 | Web | Low | Web: El nombre largo del repartidor se corta con "..." en lugar de pasar a la segunda línea |
| TQS10-42 | Web | Medium | Web: El estado "Bien, vamos a dar un paseo" muestra "{{data}}" en lugar de la fecha de fin del alquiler |
| TQS10-43 | Web | Medium | Web: El estado "El servicio de entrega llegó" nunca se activa; el pedido pasa del estado 2 al 4 |
| TQS10-44 | Web | Low | Web: En "Para quién es el scooter" la estación de metro elegida no muestra su círculo de color |
| TQS10-45 | Web | Low | Web: El campo de fecha del formulario "Alquiler" dice "Fecha de entrega" en lugar de "Cuándo entregar el scooter" |
| TQS10-46 | Web | Medium | Web: En el estado 2 no aparece el botón "Cancelar el pedido" |
| TQS10-47 | Web | Medium | Web: El formulario "Para quién es el scooter" avanza con el campo "Dirección" vacío |
| TQS10-48 | Web | Medium | Web: El pedido se marca como atrasado ("se demoró") un día antes de la fecha de entrega |
| TQS10-49 | Web | Low | Web: El título del estado 2 no coincide con Figma |
| TQS10-50 | API | Low | API: DELETE /api/v1/courier sin id devuelve 404 "Not Found." en lugar de 400 |
| TQS10-51 | Mobile | Medium | Móvil: Sin Internet, "Aceptar" → "Sí" no muestra la ventana "Sin acceso a Internet" |
| TQS10-52 | Mobile | Medium | Móvil: Sin Internet, "Completar" → "Sí" no muestra la ventana "Sin acceso a Internet" |

**Stack:** Jira · Google Sheets · Chrome DevTools · Postman · Android emulator · Figma
