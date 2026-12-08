# Documentación de pruebas de TickeTI

## Resumen

El repositorio contiene pruebas automatizadas para el backend y el frontend:

* **Backend:** 29 pruebas con Vitest, centradas en servicios y controladores.
* **Frontend:** 4 pruebas de integración de categorías con Vitest y 7 pruebas E2E con Playwright.
* **Total:** 40 pruebas definidas. Playwright está configurado para ejecutarlas en Chromium, Firefox y WebKit.

---

## Backend

Las pruebas del backend usan **Vitest**. En general, reemplazan los DAOs por mocks para verificar cómo los servicios y controladores procesan los datos y responden, sin acceder a una base de datos real.

### Categorías: controlador
* **Archivo:** `categoria.controller.integration.test.ts`
* **Cantidad:** 7 pruebas
* **Casos cubiertos:**
  * **Recuperación de todas las categorías:** verifica el estado HTTP `200` y el formato de la respuesta.
  * **Creación de una categoría:** comprueba el estado `201` y la respuesta de éxito.
  * **Actualización:** comprueba la respuesta exitosa y que se lance `NotFoundError` si la categoría no existe.
  * **Eliminación:** comprueba la respuesta exitosa y el error cuando la categoría no existe.
  * **Paginación:** verifica los resultados y los metadatos de paginación.

> **Nota:** Aunque el nombre del archivo indica “integration”, el DAO y el comportamiento de MikroORM se simulan; no se prueba una conexión real a la base de datos.

### Estados: servicio
* **Archivo:** `estado.service.spec.ts`
* **Cantidad:** 10 pruebas
* **Casos cubiertos:**
  * Crear un estado.
  * Obtener un estado por ID, tanto cuando existe como cuando no existe.
  * Obtener todos los estados.
  * Obtener estados paginados.
  * Actualizar un estado existente y manejar el caso en que no se encuentra.
  * Eliminar un estado personalizado, manejar el caso en que no existe y rechazar la eliminación de un estado base.

> **Nota:** Se verifica que el servicio invoque el DAO con los argumentos esperados y que responda con los datos correspondientes.

### Personas: servicio
* **Archivo:** `person.service.spec.ts`
* **Cantidad:** 1 prueba
* **Casos cubiertos:**
  * Paginación de personas con roles de usuario y técnico. Comprueba el filtro por roles, la inclusión de la oficina y el resultado entregado por el DAO simulado.

### Tickets: controlador
* **Archivo:** `ticket.controller.spec.ts`
* **Cantidad:** 11 pruebas
* **Casos cubiertos:**
  * Crear un ticket y propagar un error devuelto por el servicio.
  * Obtener todos los tickets, obtener los del usuario y obtener tickets paginados.
  * Actualizar y resolver un ticket.
  * Eliminar un ticket propio.
  * Cambiar el estado, la categoría y la prioridad de un ticket.

> **Nota:** Las pruebas verifican las llamadas al servicio, los códigos HTTP y el tipo de respuesta. El propio archivo aclara que no prueba la validación de datos ni el manejo global de errores. También marca `findAll` y `updateTicket` como endpoints en desuso.

---

## Frontend

### Integración de categorías
* **Archivo:** `categories.integration.test.tsx`
* **Cantidad:** 4 pruebas (renderizan la aplicación y recorren las operaciones de categorías)
* **Casos cubiertos:**
  * Listar las categorías iniciales.
  * Crear una categoría.
  * Editar una categoría existente.
  * Eliminar una categoría y comprobar que desaparezca del listado.

> **Nota:** Las peticiones HTTP se simulan mediante un `fetch` falso; por lo tanto, estas pruebas validan la interfaz y su interacción con la capa de peticiones simulada, no el backend real. La configuración de Vitest en `vite.config.js` limita esta suite a archivos `.test.*` y carga `setupTest.ts` para habilitar los matchers de Testing Library.

### Autenticación y control de acceso
* **Archivo:** `auth.spec.ts`
* **Cantidad:** 4 pruebas E2E
* **Casos cubiertos:**
  * Redirigir al login al intentar acceder sin sesión a rutas protegidas.
  * Iniciar sesión como usuario y comprobar la redirección a “Mis tickets”.
  * Iniciar sesión como técnico y comprobar la redirección al panel técnico.
  * Impedir que un usuario acceda al panel del técnico.

> **Nota:** Los flujos utilizan cuentas de prueba definidas en el archivo y requieren que estén disponibles los datos de autenticación correspondientes.

### Flujo de gestión de tickets
* **Archivo:** `tickets.spec.ts`
* **Cantidad:** 2 pruebas E2E seriales, relacionadas entre sí
* **Casos cubiertos:**
  1. Iniciar sesión como usuario, crear un ticket y verificar que aparezca en el listado.
  2. Iniciar sesión como técnico, encontrar ese ticket, tomarlo y comprobar que figure entre sus asignaciones.

> **Nota:** El título del ticket incluye un valor único para reducir colisiones entre ejecuciones.

### Navegación inicial
* **Archivo:** `example.spec.ts`
* **Cantidad:** 1 prueba E2E
* **Casos cubiertos:**
  * Comprueba la navegación desde la página de inicio hasta el formulario de inicio de sesión.

---

## Cómo ejecutar las pruebas

* **Desde `Back`** (ejecutar Vitest una vez):
  ```bash
  npm test -- --run
  ```

* **Desde `Front`** (ejecutar la integración de categorías):
  ```bash
  npm run test:integration -- --run
  ```

* **Desde `Front`** (ejecutar las pruebas E2E):
  ```bash
  npm run test:e2e
  ```

> **Nota:** Los comandos también pueden ejecutarse con `pnpm` (por ejemplo, `pnpm test:integration` y `pnpm test:e2e`).

> **Requisitos de entorno:** La configuración de Playwright en `playwright.config.ts` inicia el servidor del frontend y define Chromium, Firefox y WebKit. Para que los flujos E2E que usan autenticación y tickets funcionen, también deben estar activos el backend y la base de datos con los datos de prueba necesarios.

---

## Resultado de las ejecuciones

### Backend

Se ejecutaron las pruebas automatizadas del backend con Vitest.

* **Comando ejecutado:** `npx vitest run`
* **Archivos de pruebas:** 4 ejecutados, 4 aprobados
* **Pruebas:** 29 ejecutadas, 29 aprobadas, 0 fallidas
* **Duración:** 3,72 segundos

| Archivo                                    | Pruebas | Resultado |
|--------------------------------------------|---------|-----------|
| `estado.service.spec.ts`                   | 10      | Correcto  |
| `categoria.controller.integration.test.ts` | 7       | Correcto  |
| `ticket.controller.spec.ts`                | 11      | Correcto  |
| `person.service.spec.ts`                   | 1       | Correcto  |
| **Total**                                  | **29**  |           |

### Frontend: integración de categorías

Se ejecutaron las pruebas de integración del frontend con Vitest.

* **Comando ejecutado:** `pnpm test:integration`
* **Archivos de pruebas:** 1 ejecutado, 1 aprobado
* **Pruebas:** 4 ejecutadas, 4 aprobadas, 0 fallidas
* **Duración total:** 4,38 segundos

| Caso de prueba                         | Resultado            |
|----------------------------------------|----------------------|
| Listar las categorías correctamente    | Aprobado             |
| Crear una nueva categoría              | Aprobado             |
| Actualizar una categoría existente     | Aprobado             |
| Eliminar una categoría correctamente   | Aprobado             |
| **Total**                              | **4 de 4 aprobadas** |

**Conclusión:** las pruebas de integración de categorías finalizaron satisfactoriamente. Se comprobó el funcionamiento de las operaciones de listado, creación, actualización y eliminación mediante peticiones HTTP simuladas.

### Frontend: pruebas E2E (Playwright)

Se ejecutaron las pruebas end-to-end con Playwright.

* **Comando ejecutado:** `pnpm test:e2e` (equivale a `npx playwright test`)
* **Pruebas:** 21 ejecutadas con 6 workers, 21 aprobadas, 0 fallidas
* **Duración total:** 20,4 segundos
* **Alcance:** 7 pruebas definidas, ejecutadas en 3 navegadores (Chromium, Firefox y WebKit), lo que da 21 ejecuciones.

| Archivo           | Pruebas definidas          | Cobertura                                                                                |
|-------------------|----------------------------|------------------------------------------------------------------------------------------|
| `auth.spec.ts`    | 4                          | Redirección sin sesión, login de usuario y técnico, acceso restringido al panel técnico |
| `tickets.spec.ts` | 2                          | Creación de un ticket y toma del ticket por un técnico                                   |
| `example.spec.ts` | 1                          | Navegación de inicio al formulario de login                                              |
| **Total**         | **7 × 3 navegadores = 21** |                                                                                          |

**Conclusión:** los flujos de autenticación, control de acceso y gestión de tickets se completaron correctamente en los tres navegadores.
