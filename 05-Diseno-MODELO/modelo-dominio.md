
# DISEÑO DEL MÓDULO MODELO — ALMACÉN DE COLCHONES

**Proyecto:** Sistema de gestión de un almacén de colchones (Grupo A)
**Versión:** 0.1
**Fecha:** 29/11/2026
**Autores:** Alexandru Luis Budurea Moise, Matei Mihai Popescu

---

## 1. Entidades del Dominio y Atributos

| Entidad                  | Atributos Principales                                                                                                                         | Descripción                                                            |
| :----------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------- |
| **Usuario**        | `idUsuario`, `nombre`, `email`, `passwordHash`, `rol` (`ADMIN`, `OPERARIO`, `REPARTIDOR`), `activo`                         | Personal autorizado del almacén y flota de reparto.                    |
| **Almacen**        | `idAlmacen`, `nombre`, `direccion`, `capacidadMaximaM3`, `ocupacionActualM3`                                                        | Centro físico o zona de almacenamiento de colchones.                   |
| **Ubicacion**      | `idUbicacion`, `pasillo`, `estanteria`, `nivel`, `capacidadUnidades`                                                                | Posición exacta dentro de un almacén.                                 |
| **Colchon**        | `sku`, `modelo`, `medidas` (ej. `150x190`), `material`, `firmeza`, `pesoKg`, `volumenM3`, `precioUnitario`, `stockMinimo` | Catálogo de colchones gestionados en el sistema.                       |
| **StockUbicacion** | `idStock`, `cantidadDisponible`, `cantidadReservada`, `loteFabricacion`                                                               | Existencias reales de un modelo de colchón en una ubicación concreta. |
| **Pedido**         | `idPedido`, `fechaCreacion`, `clienteNombre`, `direccionEntrega`, `telefonoContacto`, `estado`                                    | Solicitud de compra y salida de colchones.                              |
| **LineaPedido**    | `idLinea`, `cantidad`, `precioAplicado`                                                                                                 | Desglose de modelos de colchón y unidades dentro de un pedido.         |
| **Envio**          | `idEnvio`, `codigoSeguimiento`, `fechaSalida`, `fechaEntregaEstimada`, `fechaEntregaReal`, `estado`, `observacionesIncidencia`  | Expedición física asociada a un pedido confirmado.                    |
| **Vehiculo**       | `matricula`, `modeloVehiculo`, `cargaMaximaKg`, `volumenMaximoM3`, `disponible`                                                     | Flota de camiones y furgonetas de reparto.                              |
| **Ruta**           | `idRuta`, `fechaRuta`, `zona`, `estadoRuta`                                                                                           | Planificación diaria asignada a un repartidor y vehículo.             |

---

## 2. Diagrama de Clases del Dominio (UML)

```mermaid
classDiagram
    class Usuario {
        +String idUsuario
        +String nombre
        +RolUsuario rol
        +autenticar()
    }
    class Almacen {
        +String idAlmacen
        +String nombre
        +double capacidadMaximaM3
        +calcularOcupacion()
    }
    class Ubicacion {
        +String idUbicacion
        +String pasillo
        +String estanteria
        +int capacidadUnidades
    }
    class Colchon {
        +String sku
        +String modelo
        +String medidas
        +String material
        +double pesoKg
        +double volumenM3
        +int stockMinimo
    }
    class StockUbicacion {
        +int cantidadDisponible
        +int cantidadReservada
        +reservarStock(int cant)
        +descontarStock(int cant)
    }
    class Pedido {
        +String idPedido
        +Date fechaCreacion
        +EstadoPedido estado
        +calcularPesoTotal()
        +calcularVolumenTotal()
    }
    class LineaPedido {
        +int cantidad
        +double subtotal()
    }
    class Envio {
        +String codigoSeguimiento
        +EstadoEnvio estado
        +cambiarEstado(EstadoEnvio nuevo)
    }
    class Vehiculo {
        +String matricula
        +double cargaMaximaKg
        +double volumenMaximoM3
        +admiteCarga(double peso, double vol)
    }
    class Ruta {
        +String idRuta
        +Date fechaRuta
        +asignarEnvio(Envio e)
    }

    Almacen "1" *-- "1..*" Ubicacion : contiene
    Ubicacion "1" -- "0..*" StockUbicacion : aloja
    Colchon "1" -- "0..*" StockUbicacion : existencias
    Pedido "1" *-- "1..*" LineaPedido : compuesto por
    LineaPedido "0..*" --> "1" Colchon : referencia
    Pedido "1" -- "0..1" Envio : genera
    Ruta "1" o-- "1..*" Envio : agrupa
    Ruta "0..*" --> "1" Vehiculo : utiliza
    Ruta "0..*" --> "1" Usuario : conducida por
```

---

## 3. Reglas de Negocio e Invariantes del Modelo

* **RN-01 (Integridad de stock):** `cantidadDisponible >= 0` y `cantidadReservada <= cantidadDisponible` en todo momento. No se puede confirmar un pedido si la suma de stock disponible entre ubicaciones no cubre todas sus líneas.
* **RN-02 (Capacidad de carga del vehículo):** Al asignar un `Envio` a una `Ruta`, la suma del peso (`pesoKg`) y del volumen (`volumenM3`) de todos los colchones de la ruta no puede superar `cargaMaximaKg` ni `volumenMaximoM3` del `Vehiculo` asignado.
* **RN-03 (Ciclo de vida válido del Envío):** Solo se permiten transiciones secuenciales válidas: `PENDIENTE` → `PREPARADO` → `EN_TRANSITO` → `ENTREGADO` (o `INCIDENCIA` desde `PREPARADO` o `EN_TRANSITO`).
* **RN-04 (Alerta de stock mínimo):** Siempre que el stock total de un `Colchon` sea inferior a `Colchon.stockMinimo`, el modelo genera una notificación de reposición.

---

## 4. Contratos de Operaciones Principales

### 4.1 Bloque Almacén, Stock y Pedidos (Responsable: Alexandru Luis Budurea)

* **`StockUbicacion.reservarStock(cant)`**
  * **Precondición:** `cant > 0` y `cantidadDisponible - cantidadReservada >= cant`.
  * **Postcondición:** `cantidadReservada` se incrementa en `cant`.
* **`StockUbicacion.descontarStock(cant)`**
  * **Precondición:** `cant > 0` y `cantidadReservada >= cant`.
  * **Postcondición:** `cantidadDisponible` y `cantidadReservada` decrementan en `cant`; si el stock total del colchón baja de `stockMinimo`, se activa alerta (`RN-04`).
* **`Pedido.confirmarPedido()`**
  * **Precondición:** El pedido está en estado `BORRADOR`, contiene al menos una `LineaPedido` y existe stock suficiente para todas las líneas (`RN-01`).
  * **Postcondición:** Se reserva el stock correspondiente en las ubicaciones, el pedido pasa a `CONFIRMADO` y se instancia su `Envio` asociado en estado `PENDIENTE`.

### 4.2 Bloque Expediciones, Flota y Rutas (Responsable: Matei Mihai Popescu)

* **`Ruta.asignarEnvio(envio)`**
  * **Precondición:** `envio.estado == PREPARADO`, el vehículo de la ruta está `disponible == true` y `vehiculo.admiteCarga(pesoTotalRuta + envio.peso, volTotalRuta + envio.volumen)` es verdadero (`RN-02`).
  * **Postcondición:** El envío queda vinculado a la ruta y actualiza su estado a `ASIGNADO`.
* **`Envio.cambiarEstado(nuevoEstado)`**
  * **Precondición:** La transición `estadoActual -> nuevoEstado` cumple `RN-03`.
  * **Postcondición:** Se actualiza `estado` y, si `nuevoEstado == ENTREGADO`, se registra `fechaEntregaReal` y se descuenta definitivamente el stock reservado.
