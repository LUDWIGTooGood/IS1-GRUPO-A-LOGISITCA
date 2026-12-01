# Especificación de Requisitos del Software (SRS)

* **Proyecto:** Sistema de Gestión de un Almacén de Colchones (SGAC)
* **Estándar:** IEEE Std. 830-1998
* **Versión:** 1.1.5
* **Fecha:** 11/12/2026
* **Equipo de Desarrollo:** Adrian Canillas, Alejandro Martínez, Alejandro Vazquez, Alexandru Luis Budurea, Daniel del Molino, Lucas Durán, Lucas Alvarez, Matei Mihai Popescu.

---

## Índice de Contenidos

1. [Introducción](#1-introducción)
   * [1.1 Propósito](#11-propósito)
   * [1.2 Alcance](#12-alcance)
   * [1.3 Definiciones, Acrónimos y Abreviaturas](#13-definiciones-acrónimos-y-abreviaturas)
   * [1.4 Referencias](#14-referencias)
   * [1.5 Resumen](#15-resumen)
2. [Descripción General](#2-descripción-general)
   * [2.1 Perspectiva del Producto](#21-perspectiva-del-producto)
   * [2.2 Funciones del Producto (Alto Nivel)](#22-funciones-del-producto-alto-nivel)
   * [2.3 Características de los Usuarios](#23-características-de-los-usuarios)
   * [2.4 Restricciones](#24-restricciones)
   * [2.5 Supuestos y Dependencias](#25-supuestos-y-dependencias)
   * [2.6 Requisitos Futuros](#26-requisitos-futuros)
3. [Requisitos Específicos](#3-requisitos-específicos)
   * [3.1 Requisitos de Interfaces Externos](#31-requisitos-de-interfaces-externos)
   * [3.2 Requisitos Funcionales](#32-requisitos-funcionales-organizados-por-módulos)
   * [3.3 Requisitos de Rendimiento](#33-requisitos-de-rendimiento)
   * [3.4 Modelo del Dominio](#34-modelo-del-dominio)
   * [3.5 Restricciones de Diseño](#35-restricciones-de-diseño)
   * [3.6 Atributos del Sistema Software](#36-atributos-del-sistema-software)
4. [Apéndices](#4-apéndices)
   * [4.1 Matriz de Trazabilidad](#41-matriz-de-trazabilidad-requisitos-funcionales-vs-casos-de-uso-y-modelo)
   * [4.2 Índice Alfabético de Términos](#42-índice-alfabético-de-términos)

---

## 1. Introducción

### 1.1 Propósito
El propósito fundamental de este documento de Especificación de Requisitos Software (SRS, *Software Requirements Specification*) es definir de manera formal, completa, no ambigua y verificable los requisitos del **Sistema de Gestión de Almacén de Colchones (SGAC)**.

La SRS establece la base contractual e ingenieril para un acuerdo explícito entre los desarrolladores y las partes interesadas sobre el comportamiento que debe tener el software. Asimismo, este documento sirve como el punto de referencia indispensable para reducir el esfuerzo de desarrollo, estimar costes, planificar el proyecto y guiar las tareas de validación y verificación de pruebas.

Esta especificación se dirige a una amplia audiencia con roles y responsabilidades diferentes respecto al ciclo de vida del software:

* **Cliente y dirección de operaciones:** Responsables de evaluar y validar que los servicios y funciones especificados cubren las necesidades operativas y de negocio del almacén.
* **Equipo de desarrollo y arquitectura:** Ingenieros encargados de usar esta especificación como base para la fase de diseño técnico, el modelado UML en la herramienta Modelio / RSA y la posterior codificación.
* **Equipo de SQA (*Software Quality Assurance*) y evaluadores:** Revisores e inspectores cuyos criterios para evaluar la calidad, realizar RTFs (Revisiones Técnicas Formales) y diseñar casos de prueba incluirán las especificaciones contenidas en este documento.
* **Usuarios finales (Jefes de compras, gestores de ventas y trabajadores del almacén):** Personas que interactuarán con el sistema de manera directa y requieren de la verificación de la usabilidad y de la adecuación de las operaciones descritas.

Como elemento de configuración software (ECS) compuesto, este documento está inmovilizado como línea base y sujeto a control formal de versiones y cambios dentro de la gestión de la configuración del software (GCS).

### 1.2 Alcance
El producto software se identifica oficialmente con el nombre de **Sistema de Gestión de Almacén de Colchones (SGAC)**.

**Funcionalidad y beneficios del sistema:**
El sistema automatizará y optimizará la gestión logística integral de un almacén especializado en productos de descanso, transformando la información de entrada en salidas estructuradas. Entre sus objetivos operativos y beneficios principales se incluyen:

1. **Control de inventario y ubicaciones:** Registro en tiempo real de las existencias físicas organizadas por sus respectivos atributos (modelo, medidas, materiales y niveles de firmeza), asignando ubicaciones precisas dentro del almacén, organizado en pasillos y estanterías.
2. **Gestión de entradas y recepción de lotes:** Registro y validación de recibos de entrada provenientes de fabricantes de colchones, etiquetado de lotes entrantes mediante códigos numéricos (EAN-13/RFID) y control de la capacidad máxima de almacenamiento.
3. **Gestión de salidas y despacho:** Procesamiento de pedidos de venta solicitados por los clientes, generación automática de hojas de extracción (*picking*) optimizadas por rutas internas de pasillos y expedición de mercancía.
4. **Trazabilidad e informes:** Seguimiento del historial de movimiento de cada lote e integración de consultas rápidas sobre existencias disponibles y reservadas.

**Exclusiones explícitas del sistema:**
Para delimitar su ámbito con precisión y evitar ambigüedades, se establecen múltiples funciones que el sistema **no** realizará:

1. No gestionará la nómina, horarios ni la administración de recursos humanos del personal asignado al almacén.
2. No realizará el seguimiento por GPS ni la navegación de flota de los vehículos de transporte fuera de las instalaciones del almacén.
3. No procesará directamente pasarelas de pago bancario en línea ni la contabilidad financiera general de la empresa.

### 1.3 Definiciones, Acrónimos y Abreviaturas
* **EAN-13:** *European Article Numbering*. Estándar de código de barras de 13 dígitos utilizado para la identificación unívoca de productos comerciales y lotes.
* **ECS:** Elemento de Configuración Software (*Software Configuration Item*). Cualquier pieza de información o artefacto creado durante el desarrollo del software (documentación, código, modelos) bajo el control de GCS.
* **GCS/SCM:** Gestión de la Configuración del Software (*Software Configuration Management*). Conjunto de disciplinas y herramientas encargadas de controlar las evoluciones y modificaciones de los ECSs.
* **IEEE:** *Institute of Electrical and Electronics Engineers*. Organización internacional autora del estándar IEEE Std. 830-1998 para la especificación de requisitos.
* **Lote:** Conjunto de unidades homogéneas de colchones (mismo modelo, medida, materiales y nivel de firmeza) recibidas en una única orden de entrada o recibo del fabricante.
* **Picking:** Proceso de preparación de pedidos que consiste en la recogida y extracción ordenada de mercancía de sus ubicaciones en las estanterías del almacén.
* **RFID:** *Radio Frequency Identification*. Tecnología de identificación remota por radiofrecuencia mediante etiquetas ópticas o electromagnéticas.
* **RSA:** *IBM Rational Software Architect*. Herramienta CASE empleada para el modelado de diagramas UML de Casos de Uso y Actividades.
* **SQA:** *Software Quality Assurance* (Garantía de Calidad del Software). Actividades planificadas y sistemáticas enfocadas a asegurar que el producto cumple los estándares de calidad.
* **SRS:** *Software Requirements Specification* (Especificación de Requisitos Software). Documento normativo formal que especifica qué debe hacer el sistema software.

### 1.4 Referencias
* **IEEE Std. 830-1998:** *IEEE Recommended Practice for Software Requirements Specifications*. Published by the IEEE Computer Society, 1998.
* **ISO/IEC/IEEE 29148:2018:** *Systems and software engineering - Life cycle processes - Requirements engineering*. ISO/IEC/IEEE, 2018.
* **Guía del Proyecto A - Ingeniería del Software I:** Cátedra de Ingeniería del Software, Universidad Complutense de Madrid, Curso Académico 2026-2027.
* **Manual de Notación UML 2.5 e IBM Rational Software Architect 10:** Documentación técnica de referencia para la especificación visual de Casos de Uso y diagramas de comportamiento.

### 1.5 Resumen
El resto de esta Especificación de Requisitos Software se organiza en tres secciones adicionales, de acuerdo con la estructura estandarizada de la norma IEEE Std. 830-1998:

* **Sección 2 (Descripción General):** Presenta el contexto global del producto, detallando la perspectiva del sistema, las interfaces externas (usuario, hardware, software y comunicaciones), las características de los tres perfiles de usuario, las restricciones de diseño y normativas, así como las dependencias de funcionamiento.
* **Sección 3 (Requisitos Específicos):** Constituye el núcleo técnico del documento. Contiene la especificación detallada de las interfaces externas, las fichas estructuradas de 15 campos en lenguaje natural estructurado para cada requisito funcional, los requisitos de rendimiento, el Modelo del Dominio con su tabla de relaciones y multiplicidades, y los atributos de calidad del software (seguridad, fiabilidad, mantenibilidad y portabilidad).
* **Sección 4 (Apéndices e Índice):** Incluye la matriz de trazabilidad entre los Casos de Uso del modelo UML y los Requisitos Funcionales especificados, junto con el índice alfabético de términos.

---

## 2. Descripción General

### 2.1 Perspectiva del Producto
El SGAC se define como una aplicación autónoma de gestión de información logística (software independiente), orientada al control operativo y administrativo de almacenes e instalaciones de distribución de productos de descanso. El sistema actúa de forma centralizada coordinando la captura de datos en planta con el procesamiento en la base de datos relacional.

* **Interfaces del sistema:** El sistema mantendrá interfaces operativas entre la capa de presentación (interfaz de usuario), la lógica de negocio central y el Sistema Gestor de Base de Datos.
* **Interfaz del usuario:** La interfaz se adaptará a los múltiples perfiles de uso del almacén:
  * *Terminales de planta:* Interfaz simplificada y fácil de usar con botones grandes y accesos directos optimizados para pantallas de baja resolución (tabletas/PDAs), que usarán los empleados del almacén.
  * *Consola administrativa:* Panel de control para supervisores y gestores, con navegación por pestañas, filtros de inventario y generador de informes, implementada como una aplicación de escritorio.
* **Dispositivos hardware:**
  * *Terminales móviles de captura de datos:* PDAs y equipos portátiles que utilizan los empleados del almacén.
  * *Lectores ópticos de códigos de barras y RFID:* Dispositivos de escaneo capaces de capturar códigos alfanuméricos EAN-13 o etiquetas electromagnéticas de radiofrecuencia adheridas a los lotes de colchones.
  * *Impresoras de etiquetas:* Equipos que crean etiquetas y se las asignan a la mercancía que entra en el almacén.
* **Interfaces software:** El SGAC interactuará con un Sistema Gestor de Base de Datos relacional (SGBD) para guardar la información sobre la mercancía y sus características.
* **Interfaces de comunicación:** Las comunicaciones entre terminales, estaciones administrativas y el servidor central se realizarán a través de la red local del almacén, haciendo uso de protocolos de red para garantizar la privacidad de las comunicaciones.
* **Memoria y almacenamiento:**
  * *Memoria primaria (RAM):* Se requiere un mínimo de RAM para que el servidor pueda procesar peticiones concurrentes.
  * *Almacenamiento secundario (Disco duro):* Espacio suficiente para la instalación del programa y la base de datos.
* **Operaciones:**
  * *Modo normal:* Operación ejecutada durante la jornada laboral para el registro de entradas, reubicaciones de mercancía dentro del almacén y generación de listas de extracción (*picking*).
  * *Modo mantenimiento y respaldos:* Creación de copias de seguridad (*backup*) automatizadas, fuera del horario operativo del almacén para evitar pérdidas de datos.
* **Requisitos de adaptación del almacén:** El almacén debe contar con cobertura inalámbrica Wi-Fi continua en todas sus zonas para evitar pérdidas de conexión en las terminales.

### 2.2 Funciones del Producto (Alto Nivel)
1. **Gestión de inventario, stock y ubicaciones:**
   * Mantenimiento del catálogo de colchones.
   * Asignación y control de ubicaciones físicas por pasillo, estantería y capacidad máxima.
   * Consulta en tiempo real de unidades almacenadas, reservadas y disponibles.
   * Registro de reubicaciones internas y bajas de productos defectuosos.
2. **Compras y recepción de fabricantes:**
   * Gestión del catálogo de proveedores y fabricantes de colchones.
   * Procesamiento de recibos de entrega desde las fábricas y recepción física de mercancía.
   * Generación e impresión de etiquetas de lote EAN-13 / RFID.
3. **Salidas, picking y despacho de pedidos:**
   * Registro y seguimiento de pedidos realizados por clientes y tiendas.
   * Generación de hojas de extracción (*picking*) optimizadas por rutas internas.
   * Confirmación de preparación de carga y emisión de notas de expedición para vehículos de reparto.

### 2.3 Características de los Usuarios
* **Trabajador del almacén:**
  * *Nivel formativo y experiencia:* Formación técnica básica o media en logística; experiencia en el manejo de terminales de lectura portátiles.
  * *Tareas habituales:* Recepción física, escaneo de etiquetas, colocación en estanterías, reubicación interna y extracción para preparación de pedidos.
  * *Necesidades:* Interfaz táctil altamente intuitiva, ágil, con menús sencillos y tolerancia a errores de escaneo.
* **Jefe del almacén / Jefe de compras:**
  * *Nivel formativo y experiencia:* Formación superior o universitaria en logística o administración; amplia experiencia en gestión de inventarios y proveedores.
  * *Tareas habituales:* Alta de proveedores, recepción de recibos, control de ocupación del almacén y supervisión de niveles de stock.
  * *Necesidades:* Herramientas avanzadas de consulta, informes sintéticos, alertas de stock mínimo y gestión de catálogos.
* **Gestor de ventas:**
  * *Nivel formativo y experiencia:* Formación administrativa comercial; manejo fluido de aplicaciones ofimáticas y de gestión empresarial.
  * *Tareas habituales:* Alta de pedidos de tiendas/clientes, seguimiento del estado de expediciones y confirmación de salidas.
  * *Necesidades:* Formularios rápidos de inserción de pedidos, seguimiento claro de órdenes y generación de listas de carga.

### 2.4 Restricciones
* **Restricciones de notación y modelado:** El sistema debe ser modelado utilizando diagramas UML 2.5 de Casos de Uso y Actividades en la herramienta seleccionada, asegurando correspondencia 1:1 con los requisitos.
* **Restricciones organizativas:** Desarrollo realizado por un equipo de 8 integrantes, lo que exige una distribución formal de tareas de análisis, especificación y SQA.
* **Restricciones legales y normativas:** Cumplimiento estricto del Reglamento General de Protección de Datos (RGPD) para la información de contacto de clientes y proveedores.

### 2.5 Supuestos y Dependencias
* **Estabilidad de la infraestructura de red:** Se asume que el almacén dispone de una red local (WLAN) con cobertura continua e ininterrumpida en todos los pasillos.
* **Estándar de etiquetado de fabricantes:** Se asume que las mercancías recibidas de proveedores incluyen códigos alfanuméricos legibles mediante lectores EAN-13 o RFID.
* **Disponibilidad del servidor de base de datos:** Se asume que el SGBD relacional estará activo y accesible durante todo el horario operativo del almacén.

### 2.6 Requisitos Futuros
* **Módulo de optimización de rutas externas:** Integración con herramientas de mapas y GPS para planificar la secuencia de reparto de los vehículos a las tiendas.
* **Portal B2B de clientes:** Portal web para que las tiendas clientes realicen pedidos directamente y consulten el stock disponible en tiempo real.
* **Monitorización ambiental:** Integración con sensores IoT en planta para el control de temperatura y humedad en el almacenamiento de componentes viscoelásticos.

---

## 3. Requisitos Específicos

### 3.1 Requisitos de Interfaces Externos
* **Interfaces de Usuarios:**
  * *Terminales de planta (PDAs / tabletas):* Interfaz simplificada con botones grandes y accesos directos optimizada para operarios de almacén en tareas de recepción de lotes, ubicación en estanterías y preparación de pedidos (*picking*).
  * *Consola administrativa:* Aplicación de escritorio con navegación por pestañas, filtros de inventario y generador de informes para supervisores, jefes de compras y gestores de ventas.
* **Interfaces de Hardware/Software:** El software operará sobre navegadores web modernos y entornos de escritorio estándar, conectándose de forma centralizada con el Sistema Gestor de Base de Datos relacional e integrándose directamente con terminales móviles de captura de datos (PDAs), lectores ópticos de códigos de barras EAN-13 y etiquetas RFID, e impresoras de etiquetas para la identificación de la mercancía entrante.

### 3.2 Requisitos Funcionales (Organizados por Módulos)

#### 3.2.1 Módulo 1: Gestión de Usuarios y Roles
* **RF-01 (Autenticación y Control de Acceso):** El sistema deberá autenticar a cada usuario mediante credenciales únicas y restringir el acceso a las funcionalidades según su rol asignado (Administrador/Supervisor, Jefe de Compras, Gestor de Ventas u Operario de Almacén).
* **RF-02 (Gestión de Cuentas):** El sistema deberá permitir al administrador registrar, modificar y desactivar perfiles de usuario dentro de la plataforma.

#### 3.2.2 Módulo 2: Gestión de Inventario y Almacenes
* **RF-03 (Gestión del Catálogo de Colchones):** El sistema deberá permitir el alta, baja y modificación de referencias de colchones, registrando sus dimensiones (largo, ancho y grosor en cm), peso, materiales, nivel de firmeza, stock mínimo y formato de transporte (enrollado al vacío o rígido).
* **RF-04 (Recepción de Lotes y Control de Ubicaciones):** El sistema deberá registrar las entradas de lotes provenientes de fabricantes mediante códigos EAN-13 / RFID, asignándoles a ubicaciones físicas concretas (pasillo y estantería) sin superar su capacidad máxima y actualizando el stock disponible en tiempo real.
* **RF-05 (Alertas de Stock Mínimo):** El sistema deberá generar una alerta automática de reposición cuando el inventario disponible de una referencia sea inferior a su umbral mínimo establecido.

#### 3.2.3 Módulo 3: Gestión de Pedidos y Envíos
* **RF-06 (Registro y Reserva de Pedidos):** El sistema deberá permitir la creación de pedidos de venta solicitados por los clientes, validando previamente la existencia de stock suficiente y bloqueando las unidades correspondientes como stock reservado.
* **RF-07 (Generación de Hojas de Picking y Etiquetado):** El sistema deberá generar automáticamente hojas de extracción (*picking*) optimizadas por rutas internas de pasillos y emitir etiquetas únicas de seguimiento para cada envío, indicando si requiere gestión adicional de retirada de colchón antiguo.
* **RF-08 (Ciclo de Vida y Estados del Envío):** El sistema deberá permitir actualizar y auditar la transición secuencial del estado de cada envío dentro del flujo interno (*Pendiente*, *Preparado*, *En muelle*, *Expedido*, *Incidencia* o *Cancelado*).

#### 3.2.4 Módulo 4: Gestión de Expediciones y Carga en Muelle
* **RF-09 (Gestión de Órdenes de Expedición):** El sistema deberá permitir agrupar pedidos preparados (*picking* completado) en órdenes de salida en muelle, verificando el volumen y peso total (colchones rígidos, enrollados al vacío y retiradas previstas) antes del despacho.
* **RF-10 (Validación de Salida y Despacho):** El sistema deberá registrar el escaneo de salida de los lotes mediante EAN-13 / RFID en muelle y actualizar el estado del envío a *Expedido*, descontando definitivamente las unidades del stock reservado.

#### 3.2.5 Módulo 5: Consultas e Informes
* **RF-11 (Trazabilidad de Lotes y Movimientos):** El sistema deberá permitir consultar en cualquier momento el historial completo de movimientos de cada lote en el almacén y el estado detallado de un pedido o envío mediante su código de seguimiento.
* **RF-12 (Generación de Reportes Logísticos):** El sistema deberá generar informes periódicos sobre existencias disponibles y reservadas, ocupación por pasillo/estantería, expediciones completadas e incidencias registradas.

### 3.3 Requisitos de Rendimiento
* **Tiempos de Respuesta:** Las operaciones críticas en planta y consulta (escaneo EAN-13/RFID, actualización de inventario y consulta de estado de envío) deberán ejecutarse en un tiempo máximo **inferior a 2 segundos**.
* **Capacidad y Concurrencia:** El sistema soportará la operación simultánea de múltiples terminales móviles de planta (PDAs) y consolas administrativas sin degradación apreciable del servicio.

### 3.4 Modelo del Dominio
* **Arquitectura Lógica (MVC):** El sistema se estructura bajo el patrón Modelo-Vista-Controlador, separando la capa de presentación (Vista), la lógica de negocio central (Controlador) y la persistencia e integridad de los datos (Modelo).
* **Normativa y Estándares:** La especificación sigue el estándar IEEE Std. 830-1998, emplea UML 2.5 mediante la herramienta IBM Rational Software Architect (RSA) para el modelado y garantiza el cumplimiento de la normativa vigente de protección de datos personales (RGPD / LOPD-GDD) respecto a la información de clientes y destinatarios.

### 3.5 Restricciones de Diseño
* **RNF-01 (Seguridad y Auditoría):** El acceso estará protegido mediante autenticación cifrada y control estricto por roles, registrando fecha, hora y usuario responsable en cada movimiento de inventario o cambio de estado de un envío.
* **RNF-02 (Fiabilidad e Integridad Transaccional):** Todas las operaciones de reserva y descuento de inventario deberán ejecutarse de forma atómica; ante cualquier fallo en la creación de un pedido o expedición, no se producirá inconsistencia ni stock negativo.
* **RNF-03 (Usabilidad y Mantenibilidad):** Las interfaces de terminales de planta contarán con botones grandes y controles accesibles para minimizar errores operativos, manteniendo una arquitectura modular desacoplada que facilite futuras ampliaciones.

### 3.6 Atributos del Sistema Software
* **Entidades Principales:** `Usuario`, `Almacen`, `Ubicacion`, `Colchon`, `Lote`, `StockUbicacion`, `Pedido`, `LineaPedido`, `Envio` y `OrdenExpedicion`, identificadas cada una mediante su clave primaria única.
* **Reglas de Integridad del Negocio:** El sistema garantizará que ningún pedido se confirme sin stock reservado disponible, que ningún lote supere la capacidad máxima de su ubicación asignada y que ningún envío avance de estado saltándose fases obligatorias de preparación y escaneo en muelle.

---

## 4. Apéndices

### 4.1 Matriz de Trazabilidad (Requisitos Funcionales vs Casos de Uso y Modelo)

| ID Requisito | Módulo Logístico | Descripción | Caso(s) de Uso Asociado(s) | Entidades del Modelo Implicadas | Regla de Negocio |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **RF-01** | Gestión de Usuarios y Roles | Autenticación y control de acceso por perfil operativo | CU-01 (Iniciar Sesión) | `Usuario` | — |
| **RF-02** | Gestión de Usuarios y Roles | Alta, modificación y baja de cuentas de usuario | CU-02 (Gestionar Usuarios) | `Usuario` | — |
| **RF-03** | Inventario y Almacenes | Gestión del catálogo de colchones (medidas, firmeza y formato) | CU-03 (Gestionar Catálogo) | `Colchon` | — |
| **RF-04** | Inventario y Almacenes | Recepción de lotes (EAN-13/RFID) y asignación a ubicación | CU-04 (Registrar Entrada Lote) | `Almacen`, `Ubicacion`, `Colchon`, `Lote`, `StockUbicacion` | RN-01 |
| **RF-05** | Inventario y Almacenes | Generación automática de alertas por stock mínimo | CU-05 (Consultar Alertas Stock) | `Colchon`, `StockUbicacion` | RN-04 |
| **RF-06** | Pedidos y Envíos | Creación de pedidos de venta y bloqueo de stock reservado | CU-06 (Registrar Pedido) | `Pedido`, `LineaPedido`, `StockUbicacion` | RN-01 |
| **RF-07** | Pedidos y Envíos | Generación de hojas de picking optimizadas y etiquetas de envío | CU-07 (Preparar Pedido / Picking) | `Pedido`, `LineaPedido`, `Ubicacion`, `Envio` | — |
| **RF-08** | Pedidos y Envíos | Control y auditoría del ciclo de vida del envío | CU-08 (Actualizar Estado Envío) | `Envio`, `Usuario` | RN-03 |
| **RF-09** | Expediciones y Muelle | Agrupación en órdenes de expedición y control de carga/volumen | CU-09 (Planificar Expedición) | `OrdenExpedicion`, `Envio`, `Colchon` | RN-02 |
| **RF-10** | Expediciones y Muelle | Escaneo de salida en muelle y descuento definitivo de stock | CU-10 (Confirmar Despacho) | `OrdenExpedicion`, `Envio`, `Lote`, `StockUbicacion` | RN-01, RN-03 |
| **RF-11** | Consultas e Informes | Consulta de historial de movimientos de lote y trazabilidad | CU-11 (Consultar Trazabilidad) | `Lote`, `Ubicacion`, `Pedido`, `Envio` | — |
| **RF-12** | Consultas e Informes | Generación de reportes de stock, ocupación e incidencias | CU-12 (Generar Informes) | `Almacen`, `StockUbicacion`, `Envio`, `OrdenExpedicion` | — |

### 4.2 Índice Alfabético de Términos
* **Almacén:** Secciones 1.2, 2.1, 3.2.2, 3.6.
* **Arquitectura MVC (Modelo-Vista-Controlador):** Secciones 3.4, 3.5.
* **Consola Administrativa:** Secciones 2.1, 3.1.
* **EAN-13 (Código de Barras):** Secciones 1.2, 1.3, 2.1, 3.1, 3.2.2, 3.2.4, 3.3.
* **Elemento de Configuración Software (ECS):** Secciones 1.1, 1.3.
* **Expedición / Orden de Expedición:** Secciones 1.2, 3.2.4, 3.6.
* **Gestión de la Configuración del Software (GCS):** Secciones 1.1, 1.3.
* **IBM Rational Software Architect (RSA):** Secciones 1.3, 1.4, 3.4.
* **IEEE Std. 830-1998:** Secciones 1.3, 1.4, 1.5, 3.4.
* **Inventario / Stock (Disponible y Reservado):** Secciones 1.2, 3.2.2, 3.2.3, 3.2.4, 3.5, 3.6.
* **Lote:** Secciones 1.2, 1.3, 2.1, 3.1, 3.2.2, 3.2.4, 3.2.5, 3.6.
* **Matriz de Trazabilidad:** Secciones 1.5,
