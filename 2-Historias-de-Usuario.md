Agrupo por módulos como en la imagen, pero adaptadas al caso concreto.

## 2.1Módulo 1: Autenticación y Gestión de Usuarios
##  2.2Historias de Usuario – Sistema de Gestión de Pedidos para Cafetería

| **ID** | **Módulo** | **Historia de Usuario** | **Descripción / Criterios de Aceptación** | **Prioridad** |
|:-------:|:------------|:-------------------------|:-------------------------------------------|:--------------:|
| **HU-001** | Autenticación y Usuarios | Registro e inicio de sesión con correo institucional | - El usuario puede registrarse con su correo @campus.edu <br> - Validación por correo <br> - Roles: cliente, barista, administrador | Alta |
| **HU-00** | Autenticación y Usuarios | Recuperación de contraseña | - El usuario puede solicitar un enlace de restablecimiento <br> - El enlace expira en 1 hora | Media |
| **HU-00** | Autenticación y Usuarios | Gestión de roles | - El administrador puede asignar roles (cliente, barista, admin) <br> - Solo el administrador tiene permisos para editar roles | Baja |
| **HU-004** | Pedidos | Crear pedido desde el celular | - El usuario puede seleccionar productos, personalizarlos y confirmar el pedido <br> - El sistema muestra ETA (tiempo estimado de preparación) <br> - El pedido se guarda con número único | Alta |
| **HU-005** | Pedidos | Cancelar pedido antes de preparación | - Solo puede cancelarse si el estado es “pendiente” <br> - Se notifica al usuario y al personal de cafetería | Media |
| **HU-006** | Pedidos | Ver estado del pedido | - El usuario visualiza el estado en tiempo real (pendiente, en preparación, listo, entregado) <br> - Se envían notificaciones push o email | Alta |
| **HU-007** | Pedidos | Mostrar tiempo estimado de entrega | - ETA calculado según cola y tiempo base de preparación <br> - Se actualiza cada 30 segundos | Alta |
| **HU-008** | Menú | Ver menú actualizado | - El usuario visualiza el menú con fotos, precios y disponibilidad <br> - Solo productos disponibles se muestran | Alta |
| **HU-009** | Menú | Administración de productos | - El administrador puede crear, editar o eliminar productos <br> - Cambios reflejados en tiempo real | Media |
| **HU-010** | Menú | Personalizar productos | - Cliente elige tamaño, leche, azúcar, extras <br> - Precio se actualiza automáticamente | Alta |
| **HU-011** | Pagos | Pago en línea | - Integración con pasarela (Stripe, PayU) <br> - Confirmación automática del pago <br> - Notificación al cliente | Alta |
| **HU-012** | Pagos | Ticket y facturación | - Generación de ticket electrónico <br> - Se guarda en historial del usuario | Media |
| **HU-013** | Promociones | Promociones para estudiantes frecuentes | - Descuentos automáticos según frecuencia o puntos <br> - Aplicación de cupones y promociones activas | Alta |
| **HU-014** | Promociones | Validación de estudiante | - Solo correos institucionales pueden recibir promociones <br> - Validación automática o manual | Alta |
| **HU-015** | Administración | Ver pedidos activos en panel | - Personal de cafetería ve pedidos pendientes/en preparación/listos <br> - Puede actualizar estados | Alta |
| **HU-016** | Administración | Reportes y análisis | - Reportes de ventas, productos más vendidos, promociones usadas <br> - Descarga en CSV o PDF | Media |

---

###  Notas adicionales
- **Prioridad Alta** → Funcionalidad esencial para el MVP (mínimo producto viable).  
- **Prioridad Media** → Mejora la experiencia del usuario o gestión.  
- **Prioridad Baja** → Funcionalidad complementaria o administrativa.  
Criterios de aceptación (ejemplos concretos)
Criterios de aceptación (ejemplos concretos)

# 2.3Criterios de aceptación (ejemplos concretos)

* La creación de pedido devuelve un número de pedido y ETA válido en ≤ 2s.

* Pago bloquea el pedido y lo marca como confirmado; la UI muestra confirmación en ≤ 3s.

* Las promociones se aplican automáticamente según reglas definidas (ej.: "5º pedido gratis" o 10% descuento para estudiantes con 5+ compras).

* Notificación push cuando el pedido cambia a "listo" y el pedido se considera recogido si el barista lo marca como "entregado".
