## 1. Enunciado del proyecto

Título: ConfeccionesApp — Plataforma para la gestión integral de una pyme de confección

Descripción breve: ConfeccionesApp es una aplicación full‑stack para la administración de una pequeña empresa dedicada a la confección y venta de prendas de vestir. La plataforma integrará catálogo de productos, control de inventario por talla y color, gestión de pedidos y ventas, compras a proveedores, facturación, y paneles de control para usuarios con distintos roles (administrador, vendedor, cliente). El objetivo es eliminar procesos manuales (hojas de cálculo, documentos sueltos), reducir errores, y facilitar la toma de decisiones mediante reportes básicos.

# Alcance:

* Catálogo de productos con atributos (tallas, colores, materiales, imágenes).

* Control de inventario por combinación (producto + talla + color).

* Gestión de clientes y direcciones.

* Proceso de ventas: carrito, pedidos, facturación (emitir factura simple) y estado de pedidos.

* Gestión de compras y relacionamiento con proveedores.

* Autenticación y autorización por roles (ADMIN, VENDEDOR, CLIENTE).

# Reportes: ventas por periodo, stock bajo, productos más vendidos.

* API REST con documentación (Swagger/OpenAPI).

* Persistencia en PostgreSQL.

* Requisitos funcionales (selección principal):

* Crear/editar/eliminar productos y categorías (solo ADMIN/VENTEDOR según permisos).

* Registrar y actualizar inventario por talla y color.

* Registrar clientes y sus direcciones.

# Cliente: agregar productos al carrito y generar pedido.

* Generar factura asociada a un pedido (con totales e impuestos simples).

* Registrar compras a proveedores y actualizar inventario.

* Consultar reportes básicos en panel de ADMIN.

* Requisitos no funcionales:

* API REST segura (JWT para autenticación).

* Interfaz web responsiva (puede usar Vue o React).

* Despliegue sencillo (Docker + docker-compose).

* Código documentado y pruebas unitarias básicas.

## Tecnologías usadas:

* Backend: Node.js + Express.

* Base de datos: PostgreSQL.

* Frontend: Vue 3 (script setup).

* Autenticación: JWT.

* Documentación: Swagger / OpenAPI.

## Criterios de evaluación:

* Correcta modelación del dominio (diagrama de clases).

* Implementación mínima funcional (endpoints y UI para casos principales).

* Calidad del código y documentación en repo (README + Wiki con enunciado y diagrama).

* Uso de PostgreSQL y manejo correcto de relaciones.
