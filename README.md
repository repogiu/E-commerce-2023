# Tienda de Recuerdos - E-commerce 2023

Este repositorio contiene una tienda en línea de souvenirs inspirada en Río Ceballos. El cliente es una SPA ligera construida con HTML, CSS y JavaScript puro, mientras que el backend utiliza Express para servir el frontend, exponer un catálogo proveniente de MySQL e integrar el flujo de pago de Mercado Pago.

## Arquitectura

| Capa | Ubicación | Descripción |
| ---- | --------- | ----------- |
| **Frontend** | [`client/`](client/) | `index.html` renderiza la tienda, carga estilos globales (`styles.css`) y la lógica en `js/` para el catálogo, carrito y checkout. |
| **Backend** | [`server/server.js`](server/server.js) | API en Express que sirve los archivos estáticos, expone `/api/products`, crea preferencias de pago con Mercado Pago y maneja el callback `/feedback`. |
| **Base de datos** | MySQL | El catálogo se obtiene de la tabla `products` en la base `ecommerce`. |

## Requisitos previos

- Node.js 18+ y npm.
- MySQL 8 o compatible.
- Cuenta de Mercado Pago con credenciales de prueba o producción.

## Configuración inicial

1. **Clonar el repositorio**
   ```bash
   git clone https://github.com/repogiu/E-commerce-2023.git
   cd E-commerce-2023
   ```

2. **Configurar el backend**
   ```bash
   cd server
   npm install
   ```
   Define las siguientes variables de entorno antes de ejecutar el servidor:
   - `MERCADOPAGO_ACCESS_TOKEN`: token privado para la SDK.
   - `MERCADOPAGO_PUBLIC_KEY`: clave pública utilizada por el frontend.
   - `DB_HOST`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`: credenciales de MySQL (actualiza `server.js` para leerlas desde `process.env`).

3. **Preparar la base de datos**
   - Crea la base `ecommerce`.
   - Crea la tabla `products` con columnas mínimas `id`, `productName`, `price`, `quanty`, `img`.
   - Inserta los registros que quieras mostrar en el catálogo.

## Ejecución en desarrollo

Desde el directorio `server/`:
```bash
npm start
```
Esto levanta el servidor Express con nodemon en `http://localhost:8080`. El frontend estático se sirve automáticamente desde la misma URL.

## Flujo funcional

1. El visitante abre la página y `client/js/index.js` solicita `GET /api/products` para poblar el catálogo con tarjetas de producto.
2. Al presionar “Agregar al carrito” se invoca la lógica de `client/js/cart.js`, que controla el modal, cantidades y totales.
3. El botón de pago crea una preferencia mediante `POST /create_preference`; el backend responde con el `preferenceId` que se usa para renderizar el botón de Mercado Pago.
4. Tras completar el pago, Mercado Pago redirige a `/feedback`, donde se muestran los parámetros de retorno.

## Endpoints principales

- `GET /api/products`: devuelve el listado de productos desde MySQL.
- `POST /create_preference`: genera una preferencia de pago en Mercado Pago.
- `GET /feedback`: expone el resultado del pago.

## Personalización y mejoras

- Ajusta estilos en [`client/styles.css`](client/styles.css) y contenido en [`client/index.html`](client/index.html).
- Extiende la lógica del catálogo en [`client/js/products.js`](client/js/products.js) o agrega nuevos endpoints en Express.
- Se recomienda mover las credenciales sensibles a variables de entorno y considerar HTTPS/CORS para despliegues productivos.

## Ideas futuras

- Autenticación de usuarios y cuentas de cliente.
- Panel de administración para gestionar productos.
- Persistencia del carrito (localStorage o base de datos).
- Automatizar pruebas y agregar Docker para facilitar la puesta en marcha.
