# Proyecto_Estacionamiento_BD_MSSQL

Repositorio oficial para el esquema y scripts de la base de datos del **Sistema de Gestión de Estacionamientos**.

Este proyecto gestiona la persistencia de datos para el control de plazas, turnos de playeros, cobro de tarifas y gestión de abonados.

## 🛠 Tecnología
* **Motor de Base de Datos:** Microsoft SQL Server (MSSQL)
* **Lenguaje:** T-SQL

## 📊 Diagrama Entidad-Relación (DER)

La estructura de la base de datos está diseñada para mantener la integridad referencial entre las sedes (estacionamientos), el personal y las operaciones diarias.

![Diagrama de la Base de Datos](./Estacionamiento%20project-DER.png)
*(Asegúrate de que el archivo .png esté en la raíz del repositorio con este nombre)*

## 🗂 Estructura de la Base de Datos

El modelo de datos se divide en los siguientes módulos lógicos:

### 1. Gestión de Sedes y Plazas
Tablas encargadas de la configuración física del negocio.
* **`Estacionamiento`**: Entidad central. Contiene la configuración de la sede (nombre, dirección, horarios de atención, tarifas base).
* **`Plaza`**: Representa los espacios físicos individuales. Controla el número, tipo (coche/moto/camioneta) y disponibilidad en tiempo real.

### 2. Usuarios y Roles
Gestión de acceso y jerarquías.
* **`Usuario`**: Tabla padre que almacena credenciales (Legajo, DNI, Contraseña) y datos personales.
* **`Dueño`**: Extensión de usuario para propietarios de estacionamientos.
* **`Playero`**: Extensión de usuario para el personal operativo. Se vincula a un estacionamiento específico.

### 3. Operatoria Diaria (Core)
El flujo principal de trabajo del sistema.
* **`Turno`**: Registro de la jornada laboral del playero (inicio, fin) y control de caja (monto inicial, final y total recaudado).
* **`Vehiculo`**: Registro de automóviles identificados por patente y categoría.
* **`Ocupacion`**: Tabla transaccional más importante. Registra cada ingreso y egreso, vinculando una `Plaza`, un `Vehiculo` y calculando los tiempos.

### 4. Facturación y Tarifas
Lógica de cobro.
* **`Tarifa`** y **`Tipos_Tarifa`**: Definen los costos según la categoría del vehículo y el tiempo transcurrido (hora, día, etc.).
* **`Pago_Ocupacion`**: Detalle del cobro realizado a clientes ocasionales.
* **`Metodos_De_Pago`**: Catálogo de formas de pago aceptadas.

### 5. Módulo de Abonados (Suscripciones)
Para clientes frecuentes con pago mensual.
* **`Abono`**: Contrato mensual vinculado a un estacionamiento.
* **`Titular_Abono`**: Datos fiscales y de contacto del cliente abonado.
* **`Vehiculo_Abonado`**: Vehículos autorizados bajo un abono.
* **`Pagos_Abonados`**: Registro histórico de los pagos de las suscripciones.

## 🚀 Instalación y Despliegue

1. Clonar el repositorio.
2. Abrir SQL Server Management Studio (SSMS).
3. Ejecutar el script `create_database.sql` para generar la estructura.
4. (Opcional) Ejecutar `seed_data.sql` para cargar datos de prueba (tipos de tarifas, plazas, etc.).

---
**Proyecto Estacionamiento** - 2025
