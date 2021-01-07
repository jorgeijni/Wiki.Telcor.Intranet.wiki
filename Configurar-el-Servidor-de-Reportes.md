# Configuracion del Reporting en Produccion 

El Servicio de Reporting Service contiene las siguientes variables de configuracion en la appsettings.json

## DisabledUrlPermit:
Determina si el servicio de autentificacion permitira que se hagan peticiones de cualquier origen. No es una buena idea desactivarla, pero en ambientes de desarrollo y prueba quizas seria conveniente.

## ClientUrlPermit:
Listado de clientes IP desde donde se podran realizar peticiones al servicio.

## BoldReportApiKey
Codigo de la licencia comunitaria del visor de Bold Reports

## ReportServerUrl
Esta es la direccion del servidor de reportes, la ruta podria ser https://IP:PORT/reportserver

## ReportDirectory
Esta es el directorio en donde se encuentra ubicados los reportes en el servidor, esto es un directorio logico no fisico. Por defecto el sistema usa el nombre de INTRANET.

## SecurityIntegrated
Determina si se esta utilizando seguridad integrada o no, si el parametro es verdadero debera proporcionar un nombre de usuario de windows, asi como su clave y el nombre del equipo o dominio. En caso de ser falso el servicio intentara autentificarse con el nombre y clave del usuario de su equipo windows.

## WinReportUser
Nombre del usuario windows con el que se autentificara en el servidor de reportes, es importante aclarar que dicho usuario debe tambien estar registrado y configurado con los permisos necesarios en el servidor de reportes. Para hacer esto entre al administrador de reportes y registre dicho usuario.

## WinReportPassword
Clave del usuario de Microsoft Windows, en donde se encuentra instalado el servidor de reportes.

## WinReportDomain
Nombre del equipo windows o dominio en donde se encuentra instalado el servidor de reportes.

## RefreshLogonDatabase
Este valor puede ser verdadero o falso. En caso de ser verdadero debera porpocionar la IP del servidor, nombre de la base de datos y las credenciales y le estariamos indicando que nosotros vamos a proporcionar el acceso directo de la conexcion a la base de datos. En caso de ser falso, eso significa que el usuario windows con el que esta intentado autenticarse debe estar configurado en el Pool del IIS del Servicio de Reportes, y dicho usuario tambien tendra que estar configuracion con permisos de lectura en la base de datos. Para configurar el Servicio de Autentificacion con una cuenta distinta debera configurarse en el AppicationPool del IIS.

## ServerIPDatabase
Nombre o IP del servidor de la base de datos

## ServerDatabase
Nombre de la base de datos

## RefreshLogonDataSource
Determina que el DataSource se estara validando con nuevas credenciales, si es verdadero proporcionamos el nombre del SharedDatasource y las credenciales de acceso a la base de datos. En caso de ser falso el sistema utilizara el predeterminado en el reporte, pero dicho usuario debe estar configurado en el Pool del IIs en el servicio de Reportes y ademas debe ser un usuario registrado en la base de datos con permisos de solo lectura.

## SharedDataSource
Nombre del SharedDatasource del Reporte, el valor predeterminado es INTRANET. No deberia cambiarse salvo que modifique en todos los reportes el nombre del shared data source.

## DataUser
Nombre de un usuario valido en el servidor de base de datos.

## DataPassword
Clave de un usuario valido en el servidor de base de datos