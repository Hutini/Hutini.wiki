# Introducción
> _La Sección de Almacenes dependiente de la Secretaria Departamental de Administración de Finanzas Públicas del Gobierno Autónomo Departamental de Oruro a objeto de contar con informacion fiable, fidedigna y sistematizada, respecto de los movimientos de Almacenes, asume acciones considerando la necesidad de convocar a empresas legalmente establecidas a objeto de efectuar el Desarrollo de un Sistema para Almacenes idóneo y acorde a normativa vigente para el GOBIERNO AUTÓNOMO DEPARTAMENTAL DE ORURO._
# Objetivo del Proyecto
> _Desarrollar un Sistema Informático para la gestión y el manejo de materiales y suministros en los almacenes para el GAD-ORU._
# Requerimientos Generales
## Requeriemientos Funcionales
* _**Registro de productos o materiales.**_
El sistema deberá permitir la creación de códigos y descripción del material. El sistema debe permitir editar el lugar donde se encuentran los materiales lugares. El sistema debe permitir editar el almacén  donde se encuentran los materiales.
* _**Registro de proveedores.**_
El sistema deberá permitir la adición, modificación. Considerando personas naturales, datos de identificación personal. También debe considerar personas jurídicas en cuyo caso debe registrarse la persona de contacto.
* _**Ingreso de materiales.**_
El sistema deberá permitir el registro de ingreso de materiales por el total o parcial según código de producto en catálogo. El sistema debe permitir editar datos de la lista de materiales de un ingreso.
* _**Salida de materiales.**_
El sistema deberá de registrar la salida de materiales al funcionario solicitante. El sistema debe permitir editar datos de la lista de materiales de una salida. 
* **_Recuento de almacén._**
El sistema debe permitir registrar o programar la realización de un recuento físico de materiales o productos de un almacén, a un determinado usuario como supervisor para que realice tal tarea. El sistema permitirá al usuario realizar una consulta sobre el estado de saldos de las diferentes bodegas después de realizar un recuento en cada bodega.
* _**Alertas del sistema.**_
El sistema deberá de emitir alertas de stock mínimo.
* _**Control de materiales.**_
El sistema permitirá registrar control de inventario físico total o parcial, permitiendo comparar cantidad de materiales registrados en el sistema con cantidad de materiales verificados físicamente, anotando observaciones en caso de faltantes o sobrantes.
* _**Consultas y listados.**_
Estado de Saldos, permitirá al usuario realizar una consulta sobre el estado de saldos de las diferentes bodegas según vayan registrándose los ingresos y salidas del almacén.
* _**Reportes.**_
Reporte de Registros de Ingresos de Compras, donde el usuario podrá generar reportes que visualiza de manera ordenada los registros de ingresos de materiales a un almacén  o todos los almacenes en un lapso determinado de tiempo.
## Requeriemientos No Funcionales
* _**Usabilidad.**_
Ingreso rápido de datos, facilidad de uso, modo de operación homogénea y acciones en caso de error.
* _**Interfaz de usuario.**_
* _**Rendimiento.**_
Concurrencia de usuario.
* _**Soporte.**_
Navegador web soportados, sistemas operativos soportados y facilidad de configuración.
* _**Flexibilidad.**_
Configración del sistema.
* _**Seguridad.**_
Acceso al sistema, administración por roles y confidencialidad del sistema.
* _**Consideraciones de diseño.**_
Autentifiación única de usuario, arquitectura, validación, integración con dispositivos móviles, servidores y lenguaje de programación.
* _**Documentación del sistema.**_
Manual técnico de base de datos, manual de usuario, manual de administración y capacitación de usuarios.
# Usuarios
Los únicos usuarios que tendrán accesibilidad a este sistemas son los siguientes:
* _**Usuario Maestro.**_
Puede tener control total del sistema de almacenes.
* _**Usuario Administrador.**_
Tienes la opción de modificar actualizar los datos ingresados por los usuarios de almacenes, podrá validar los reportes y otra información generada.
* _**Usuario Almacenes.**_
Deberá realizar ingreso, salida movimiento préstamo de material y otros según lo indicado anteriormente.
* _**Usuario Contabilidad.**_
Podrá generar listas de los productos con detalles.