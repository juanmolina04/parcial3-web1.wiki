# Diagrama de Clases - ConfeccionesApp

```mermaid
classDiagram
    direction TB

    class Usuario {
        +id
        +nombre
        +email
        +rol
        +activo
    }

    class Cliente {
        +telefono
        +fechaRegistro
    }

    class Producto {
        +nombre
        +precio
        +material
        +activo
    }

    class Inventario {
        +talla
        +color
        +cantidad
        +stockMinimo
    }

    class Pedido {
        +estado
        +fechaPedido
        +total
        +calcularTotal()
    }

    class Factura {
        +numeroFactura
        +fechaEmision
        +total
    }

    class Proveedor {
        +nombre
        +contacto
        +telefono
    }

    class Categoria {
        +nombre
        +descripcion
    }

    %% Relaciones principales
    Usuario <|-- Cliente
    Cliente "1" --> "*" Pedido
    Pedido "1" --> "*" Producto
    Pedido "1" --> "1" Factura
    Producto "1" --> "*" Inventario
    Producto "1" --> "1" Categoria
    Proveedor "1" --> "*" Producto
```

## Entidades Principales

- **Usuario/Cliente**: Gestión de usuarios y clientes
- **Producto/Inventario**: Catálogo y control de stock por talla/color  
- **Pedido/Factura**: Proceso de ventas y facturación
- **Proveedor**: Gestión de suministros
- **Categoria**: Organización de productos

## Flujos del Sistema

1. **Clientes** realizan **Pedidos** de **Productos**
2. **Inventario** controla stock por talla y color
3. **Pedidos** generan **Facturas** automáticamente
4. **Proveedores** suministran **Productos**
5. **Categorías** organizan el catálogo