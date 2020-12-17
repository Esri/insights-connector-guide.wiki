# Предоставление полномочий пользователю домена Windows

[Подключения баз данных](https://doc.arcgis.com/ru/insights/latest/get-started/create-a-database-connection.htm) к базам данных Microsoft SQL Server имеют два возможных метода аутентификации: аутентификация SQL Server и аутентификация Windows. Аутентификация SQL Server использует для аутентификации имя пользователя SQL Server и пароль. Аутентификация Windows использует локальную учетную запись пользователя Windows или учетную запись доверенного домена.

Прежде чем аутентификация ОС сможет использоваться для создания подключения к базе данных требуется выполнить следующие условия:

* Развертывание Insights должно быть обновлено до Insights 2020.2 или более новой версии.
* Пользователю домена должны быть предоставлены полномочия администратором домена.
* ArcGIS Enterprise должен быть настроен на [использование интегрированной аутентификации Windows](https://enterprise.arcgis.com/ru/portal/latest/administer/windows/use-integrated-windows-authentication-with-your-portal.htm) (требуется только для Insights in ArcGIS Enterprise).

Администратор домена должен предоставить полномочия пользователю домена. Учетная запись пользователя домена используется для предоставления доверия другим пользователям домена.

Чтобы предоставить полномочия пользователю домена выполните следующие действия:

1. Выберите учетную запись домена, для которой необходимо предоставить полномочия.

   Рекомендуется использовать учетную запись домена с паролем, срок действия которого не истекает.

2. Создайте [Service Principal Name (SPN)](https://links.esri.com/microsoft-spn) на компьютере ArcGIS Server, используя следующую команду: `setspn -s http/ <computerName> <userName>`

   , где:

   * `<computerName>` это полное доменное имя (FQDN) компьютера ArcGIS Server (например, servername.domain.com)
   * `<userName>` это доменное имя пользователя, созданное с правами делегирования.

   Обратите внимание на SPN для последующих шагов.

3. В активном каталоге на компьютере ArcGIS Server измените свойства, чтобы доверить пользователю делегирование сервисов SQL Server (MSSQLSvc) в домене, доступ к которым требуется пользователям.

   Необходимо использовать следующие свойства:

   * **Доверять пользователю только делегирование определенных сервисов**
   * **Используйте любой протокол аутентификации**

4. Создайте keytab-файл для идентифицированного домена пользователя.

   Чтобы создать keytab-файл, администратор домена должен запустить следующие [команды ktpass](https://links.esri.com/microsoft-ktpass):

   `ktpass /out <krb5.keytab file location> /princ <SPN> /mapuser <delegationUsername> /pass <delegationPassword> /crypto all /ptype KRB5_NT_PRINCIPAL /mapop set`

   , где:

   * <SPN> - SPN, созданный в предыдущем шаге.
   * <delegationUsername> - имя пользователя выбранной учетной записи делегирования.
   * <delegationPassword> - пароль выбранной учетной записи делегирования

   Используйте следующий блок кода для примера:

   `ktpass /out C:\Windows\krb5.keytab /princ http/computer.example.com@EXAMPLE.COM /mapuser delegationUserName /pass pa$$word /crypto all /ptype KRB5_NT_PRINCIPAL /mapop set`

5. Убедитесь, что расположение keytab-файла указано в файле конфигурации Kerberos. Конфигурационный файл Kerberos должен располагаться по одному из следующих путей:

   * Windows: `C:\Windows\krb5.ini`
   * Linux: `/etc/krb5.conf`

   Приведите местоположение keytab-файла в файле krb5.ini или krb5.conf в строке, используя следующий формат:

   * Windows: `default_keytab_name = file: C:\Windows\krb5.keytab`
   * Linux: `default_keytab_name=file:/etc/krb5.keytab`

> Примечание:<br>Если конфигурация Kerberos не существует, она может быть создана администратором домена. Более подробно см. [Создание файла конфигурации Kerberos](https://links.esri.com/create-kerberos-config-file).