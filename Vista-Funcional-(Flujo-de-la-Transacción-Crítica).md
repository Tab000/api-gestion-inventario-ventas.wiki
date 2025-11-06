El proceso de registro de venta es el flujo crítico de negocio y se implementó como una transacción atómica para garantizar la consistencia del inventario.

**Consistencia Transaccional (ASR-CONSISTENCY)**

La consistencia se garantiza ejecutando las siguientes operaciones dentro de una única transacción (BEGIN/COMMIT):

1. BEGIN TRANSACTION: Inicia el bloque atómico.

2. Insertar Cabecera de Venta: Crea el registro en la tabla sales.

3. Bucle por Producto:

    - Insertar línea en sale_details.

    - Actualizar Stock: UPDATE products SET stock_actual = stock_actual - quantity WHERE id = ?.

    - CRÍTICO: Si el stock es insuficiente (o hay cualquier error), se ejecuta ROLLBACK.

4. COMMIT: Si todas las operaciones tienen éxito, se confirman los cambios a la base de datos de manera permanente.

Este mecanismo asegura que si el stock falla para un solo producto, toda la venta es revertida, manteniendo la integridad de los datos.