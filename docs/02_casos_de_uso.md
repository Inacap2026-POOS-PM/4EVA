# Casos de uso — Viajes Aventura

## 1. Actores

Un actor representa un rol que interactúa con el sistema, no el nombre de una persona.

| Actor | Qué viene a hacer |
|---|---|
| Administrador | Administrar destinos y paquetes, revisar reservas, consultar historiales y revisar eventos de seguridad. |
| Ejecutivo de ventas | Consultar destinos y paquetes, registrar clientes y gestionar reservas para los clientes. |
| Cliente | Registrarse, iniciar sesión, consultar paquetes disponibles, reservar y revisar su historial. |

## 2. Casos de uso

| ID | Caso de uso | Actor(es) | Descripción breve |
|---|---|---|---|
| CU-01 | Registrar destino | Administrador | Ingresa los datos de un nuevo destino turístico. |
| CU-02 | Modificar destino | Administrador | Actualiza la información de un destino registrado. |
| CU-03 | Eliminar destino | Administrador | Solicita eliminar un destino, sujeto a las validaciones de asociaciones. |
| CU-04 | Listar y consultar destinos | Administrador, Ejecutivo de ventas, Cliente | Consulta los destinos y su disponibilidad. |
| CU-05 | Crear paquete turístico | Administrador | Crea un paquete y selecciona los destinos que lo componen. |
| CU-06 | Configurar paquete | Administrador | Define fechas, cupos y costo del paquete. |
| CU-07 | Consultar disponibilidad | Administrador, Ejecutivo de ventas, Cliente | Consulta si un paquete tiene fechas y cupos disponibles. |
| CU-08 | Calcular costo del paquete | Administrador, Ejecutivo de ventas, Cliente | Consulta el costo calculado según los destinos y reglas definidas. |
| CU-09 | Registrar cliente | Ejecutivo de ventas, Cliente | Crea una cuenta de cliente con los datos requeridos. |
| CU-10 | Iniciar sesión | Administrador, Ejecutivo de ventas, Cliente | Valida las credenciales para permitir el acceso. |
| CU-11 | Realizar reserva | Ejecutivo de ventas, Cliente | Selecciona un paquete disponible y solicita una reserva. La reserva queda almacenada con sus datos asociados. |
| CU-12 | Consultar historial de reservas | Administrador, Ejecutivo de ventas, Cliente | Consulta las reservas de acuerdo con los permisos del rol. |
| CU-13 | Validar datos ingresados | Administrador, Ejecutivo de ventas, Cliente | El sistema comprueba los datos antes de procesarlos o guardarlos. |
| CU-14 | Proteger datos y credenciales | Administrador, Ejecutivo de ventas, Cliente | El sistema protege credenciales y restringe las funciones según autenticación y rol. |
| CU-15 | Consultar eventos de seguridad | Administrador | Revisa los eventos relevantes registrados para auditoría básica. |

## 3. Diagrama

![Diagrama de casos de uso](img/casos_de_uso.png)

El diagrama muestra los actores y sus interacciones principales con el sistema. Las validaciones y la protección de credenciales son comportamientos transversales que se aplican durante los casos de uso correspondientes; por eso no se representan como una relación `include` obligatoria en todos los casos.

## 4. Trazabilidad

| Caso de uso | Actor | RF que cubre |
|---|---|---|
| CU-01 Registrar destino | Administrador | RF-01 |
| CU-02 Modificar destino | Administrador | RF-02 |
| CU-03 Eliminar destino | Administrador | RF-03 |
| CU-04 Listar y consultar destinos | Administrador, Ejecutivo de ventas, Cliente | RF-04 |
| CU-05 Crear paquete turístico | Administrador | RF-05 |
| CU-06 Configurar paquete | Administrador | RF-06 |
| CU-07 Consultar disponibilidad | Administrador, Ejecutivo de ventas, Cliente | RF-07 |
| CU-08 Calcular costo del paquete | Administrador, Ejecutivo de ventas, Cliente | RF-08 |
| CU-09 Registrar cliente | Ejecutivo de ventas, Cliente | RF-09 |
| CU-10 Iniciar sesión | Administrador, Ejecutivo de ventas, Cliente | RF-10 |
| CU-11 Realizar reserva | Ejecutivo de ventas, Cliente | RF-11, RF-12 |
| CU-12 Consultar historial de reservas | Administrador, Ejecutivo de ventas, Cliente | RF-13 |
| CU-13 Validar datos ingresados | Administrador, Ejecutivo de ventas, Cliente | RF-14 |
| CU-14 Proteger datos y credenciales | Administrador, Ejecutivo de ventas, Cliente | RF-15 |
| CU-15 Consultar eventos de seguridad | Administrador | RF-16 |

**Nota:** RF-12 se cubre dentro de CU-11 porque guardar la reserva en la base de datos es parte del flujo de realizar una reserva, no una acción que el cliente ejecute por separado.
