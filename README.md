# Stock vs Deuda · Petroflex

App web (PWA) que compara el stock de bodega 2 + bodega 7 contra la deuda de NV en estado A y P.

- Login con Firebase Authentication (correo y clave).
- Roles en Firestore (`usuarios/{uid}.rol`): `admin`, `programador`, `vendedor`.
- El Administrador carga los Excel (Query Stock B2 y B7, NV con programación); los datos se publican en Firestore para todos.
- El rol Vendedor solo ve la pestaña Stock vs Deuda y solo puede leer el resumen sin NV, clientes ni montos (ver `firestore.rules`).
