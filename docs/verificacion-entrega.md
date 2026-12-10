# Verificación de la entrega

## Actualización del 4 de diciembre de 2026

**Segunda verificación local.** En una base PostgreSQL 18 recién restaurada pasaron 18 pruebas. Las tres nuevas comprobaron que dos confirmaciones del mismo carrito generan un solo pedido, que pago y cancelación simultáneos dejan un único estado con el stock correcto y que un token previo pierde permisos al cambiar el rol o dar de baja la cuenta.

- **Backend local.** Pasaron 15 pruebas con Java 21 y PostgreSQL 18. La suite cubre el celular requerido en el pedido, el rechazo de cancelación de un pedido pagado y la restricción 403 al marcar un pago como cliente. Los dos casos nuevos verifican el formato de celular en alta, perfil y administración, contraseñas cortas, el límite de BCrypt en bytes y el alta con contraseña de más de diez caracteres.
- **Frontend local.** Compiló con TypeScript y Vite. Se verificaron ocho casos de normalización, incluidos el número local, el formato guardado y la entrada con prefijo y separadores.
- **Producción.** Render desplegó `941d4ae` y OpenAPI incluye `PATCH /api/pedidos/{id}/pagado`. Con datos temporales, la API confirmó registro, login y carrito. El pedido sin celular y la actualización con celular inválido devolvieron 400. Con celular válido, el pedido se creó y el cliente recibió 403 al intentar marcar el pago. El administrador marcó el pago con HTTP 200 y el pedido pagado rechazó la cancelación con 400. Un segundo pedido se canceló con 204, recuperó el stock y rechazó la marcación de pago con 400. El token del administrador temporal devolvió 401 después de darlo de baja. Se retiraron los datos temporales y la almohada volvió a 12 unidades.

## Pruebas en el navegador

- **Cliente, 4 de diciembre de 2026.** Se verificaron el registro, el inicio de sesión, los cambios de cantidad en el carrito, el rechazo de un celular inválido en el checkout, la confirmación y la aparición de los pedidos en el historial. Se retiraron los datos temporales y el stock volvió a su valor inicial.
- **Administración, diciembre de 2026.** Las capturas muestran el acceso a Gestión de pedidos, un pedido pagado y otro cancelado. Los cambios de estado y la reposición de stock se verificaron por API. Queda pendiente documentar el cambio de estado desde el panel y la apertura del enlace de WhatsApp con el mensaje preparado.

## Registro histórico del 24 de noviembre de 2026

Pruebas realizadas el 24 de noviembre de 2026 sobre [la tienda pública](https://tfi-descanso-bygi-e-commerce.netlify.app/) y [la API de Render](https://descanso-by-gi-api.onrender.com/api/catalogo/producto).

## Producción

Verificamos en el navegador que la página de catálogo muestra tres productos ficticios. También ejecutamos pedidos HTTP contra la API real con el origen de Netlify. Se usaron dos cuentas temporales, una de cliente y otra de administrador, y se retiraron los registros de prueba cuando terminó la verificación.

| Operación comprobada | Resultado |
|---|---|
| Catálogo y tienda pública | HTTP 200. El catálogo muestra tres productos de demostración. |
| Registro, inicio de sesión y perfil | Registro 201. Inicio de sesión y perfil 200. Contraseña incorrecta 401. |
| Carrito | Consulta 200 y alta de un ítem 201. |
| Confirmación y consulta del pedido | Confirmación 201 y consulta del titular 200. El stock de la almohada bajó de 12 a 11. |
| Lista administrativa de pedidos | Cliente 403 y administrador 200. |
| Cancelación administrativa | HTTP 204. El stock volvió de 11 a 12. |

La API devolvió el origen autorizado de Netlify en los pedidos HTTP de prueba. En esa fecha quedaba pendiente recorrer los formularios y el panel completo desde la interfaz del navegador, además de validar el inventario comercial.

## Pruebas automatizadas

Gradle ejecutó 10 pruebas con Java 21 sobre una base PostgreSQL 18 local reconstruida con el dump. Las 10 pasaron. El entorno de verificación usó Mockito como agente de Java porque Windows bloqueó su conexión dinámica al proceso de pruebas.

`PersistenciaPedidoTest` verifica el cálculo y la persistencia del pedido, el descuento y la reposición de stock, y el rechazo al confirmar si el stock ya no alcanza. Los tres casos HTTP agregados verifican 403 para un cliente que solicita la lista administrativa, 404 para un cliente que solicita un pedido ajeno y 401 cuando un usuario registrado envía credenciales inválidas.

## Reconstrucción de la base

El [dump entregado](../database/dumps/descanso_by_gi.sql) se restauró con `psql` en una base vacía de PostgreSQL 18 usando una sola transacción y detención ante el primer error. Se comprobaron nueve tablas, tres productos y cero filas en las tablas de usuarios, carritos, ítems, pedidos y detalles. Las [instrucciones de restauración](../database/README.md) se pueden seguir con PostgreSQL local.

## Historial del repositorio

El commit `69a2f49` de reintegración tiene dos padres. El primer padre, `bd6e181`, conserva el historial del repositorio original. El segundo, `1fa0c80`, corresponde al commit inicial del repositorio nuevo. Antes de esta corrección, el commit `ad8eb27` tenía 96 commits alcanzables, incluidos los cambios de autenticación, autorización y frontend.

```powershell
git log --graph --oneline --all
git show --no-patch --format="%h %p %s" 69a2f49
```
