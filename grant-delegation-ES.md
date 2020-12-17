# Otorgar delegación al usuario de dominio de Windows

Las [conexiones de base de datos](https://doc.arcgis.com/es/insights/latest/get-started/create-a-database-connection.htm) a bases de datos de Microsoft SQL Server tienen dos métodos de autenticación posibles: autenticación de SQL Server y autenticación de Windows. La autenticación de SQL Server utiliza un nombre de usuario y contraseña de SQL Server para la autenticación. La autenticación de Windows utiliza una cuenta de usuario de Windows local o una cuenta de dominio de confianza.

Se requieren estos requisitos previos antes de poder utilizar la autenticación de SO para crear una conexión de base de datos:

* Su implementación de Insights debe estar actualizada a Insights 2020.2 o posterior. 
* El usuario de dominio debe contar con una delegación otorgada por el administrador del dominio.
* ArcGIS Enterprise se debe configurar para [utilizar la Autenticación integrada de Windows](https://enterprise.arcgis.com/es/portal/latest/administer/windows/use-integrated-windows-authentication-with-your-portal.htm) (se requiere solo para Insights in ArcGIS Enterprise).

El administrador del dominio debe otorgar delegación a un usuario de dominio. La cuenta del usuario de dominio se utiliza para delegar confianza en otros usuarios de dominio.

Siga estos pasos para otorgar delegación a un usuario de dominio:

1. Elija una cuenta de dominio en la que otorgar delegación.

   La práctica recomendada es utilizar una cuenta de dominio con una contraseña que no caduque.

2. Cree un [Nombre de entidad de seguridad de servicio (SPN)](https://links.esri.com/microsoft-spn) en el equipo ArcGIS Server con este comando: `setspn -s http/ <computerName> <userName>`

   donde:

   * `<computerName>` es el nombre de dominio totalmente calificado (FQDN) del equipo ArcGIS Server (por ejemplo, servername.domain.com)
   * `<userName>` es el nombre de usuario de dominio creado con permisos de delegación.

   Observe el SPN para ver los pasos posteriores.

3. En el directorio activo en el equipo de ArcGIS Server, edite las propiedades para confiar en el usuario para delegar servicios de SQL Server (MSSQLSvc) en el dominio al que desea que accedan los usuarios.

   Se deben utilizar las siguientes propiedades:

   * **Confiar en el usuario solo para la delegación de servicios especificados**
   * **Usar cualquier protocolo de autenticación**

4. Cree una pestaña clave para el dominio de usuario identificado.

   Para crear una pestaña clave, el administrador del dominio debe ejecutar los siguientes [comandos ktpass](https://links.esri.com/microsoft-ktpass):

   `ktpass /out <krb5.keytab file location> /princ <SPN> /mapuser <delegationUsername> /pass <delegationPassword> /crypto all /ptype KRB5_NT_PRINCIPAL /mapop set`

   donde:

   * `<SPN>` es el SPN creado en el paso anterior.
   * `<delegationUsername>` es el nombre de usuario de la cuenta de delegación elegida.
   * `<delegationPassword>` es la contraseña de la cuenta de delegación elegida.

   Utilice el siguiente bloque de código a modo de ejemplo:

   `ktpass /out C:\Windows\krb5.keytab /princ http/computer.example.com@EXAMPLE.COM /mapuser delegationUserName /pass pa$$word /crypto all /ptype KRB5_NT_PRINCIPAL /mapop set`

5. Asegúrese de que la ubicación de la pestaña clave se especifique en el archivo de configuración Kerberos. El archivo de configuración Kerberos debe estar ubicado en una de las siguientes rutas:

   * Windows: `C:\Windows\krb5.ini`
   * Linux: `/etc/krb5.conf`

   Enumere la ubicación del archivo de pestaña clave en el archivo krb5.ini o krb5.conf en una línea con este formato:

   * Windows: `default_keytab_name = file: C:\Windows\krb5.keytab`
   * Linux: `default_keytab_name=file:/etc/krb5.keytab`

> Nota:<br>Si no existe la configuración Kerberos, el administrador del dominio puede crear una. Para obtener más información, consulte [Crear un archivo de configuración Kerberos](https://links.esri.com/create-kerberos-config-file).