La Vista Lógica define las entidades clave del sistema y sus relaciones, garantizando la integridad de los datos transaccionales.

Diagrama Conceptual de Entidades
La API se estructura alrededor de 5 entidades principales para gestionar el inventario y las ventas.

- clients: Almacena la información de los clientes (RF-01).

- products: Almacena el inventario, incluyendo el stock actual y mínimo (RF-02).

- sales: Cabecera de la transacción de venta (RF-03).

- sale_details: Detalle de los productos vendidos en una transacción específica.

- inventory_movements: (Opcional, pero implementado en el diseño de BD) Registro de la trazabilidad de los cambios de stock.

**Cumplimiento de ASR-AUDIT (Auditoría)**

Las tablas clients y inventory_movements incluyen campos de auditoría (created_by, updated_by, created_at) que son llenados automáticamente en la capa de Repository o Service usando el user_id extraído del middleware.