# 向 Windows 域用户授予委托

Microsoft SQL Server 数据库的[数据库连接](https://doc.arcgis.com/zh-cn/insights/latest/get-started/create-a-database-connection.htm)有两种可能的身份验证方法：SQL Server 身份验证和 Windows 身份验证。SQL Server 身份验证使用 SQL Server 用户名和密码进行验证。Windows 则使用本地 Windows 用户帐户和受信任的域帐户。

必须满足以下先决条件，才能使用 OS 身份验证创建数据库连接：

* 您的 Insights 部署必须更新为 Insights 2020.2 或更高版本。
* 域用户必须由域管理员授予委托。
* [使用集成的 Windows 身份验证](https://enterprise.arcgis.com/zh-cn/portal/latest/administer/windows/use-integrated-windows-authentication-with-your-portal.htm)必须配置 ArcGIS Enterprise（仅 Insights in ArcGIS Enterprise 需要）。

域管理员必须将委托授予域用户。可以使用域用户的帐户授予其他域用户信任。

使用以下步骤将委托授予域用户：

1. 选择要授予委托的域帐户。

   最好使用具有未过期密码的域帐户。

2. 在 ArcGIS Server 计算机上使用以下命令创建[服务主名称 (SPN)](https://links.esri.com/microsoft-spn)：`setspn -s http/ <computerName> <userName>`

   其中：

   * `<computerName>` 是 ArcGIS Server 计算机中的完全限定域名 (FQDN)（例如，servername.domain.com）
   * `<userName>` 是使用委托权限创建的域用户名。

   请记录 SPN，以便后续步骤中使用。

3. 在 ArcGIS Server 计算机的活动目录中，编辑属性信任用户，以在您希望用户访问的域中委托 SQL Server 服务 (MSSQLSvc)。

   必须使用以下属性：

   * **信任用户以仅委托指定服务**
   * **使用任意身份验证协议**

4. 为标识的用户域创建一个密钥表。

   要创建密钥表，域管理员必须运行以下 [ktpass 命令](https://links.esri.com/microsoft-ktpass)：

   `ktpass /out <krb5.keytab file location> /princ <SPN> /mapuser <delegationUsername> /pass <delegationPassword> /crypto all /ptype KRB5_NT_PRINCIPAL /mapop set`

   其中：

   * `<SPN>` 是上一步中创建的 SPN。
   * `<delegationUsername>` 是所选委托帐户的用户名。
   * `<delegationPassword>` 是所选委托帐户的密码

   使用以下代码块作为示例：

   `ktpass /out C:\Windows\krb5.keytab /princ http/computer.example.com@EXAMPLE.COM /mapuser delegationUserName /pass pa$$word /crypto all /ptype KRB5_NT_PRINCIPAL /mapop set`

5. 确保在 Kerberos 配置文件中指定密钥表位置。Kerberos 配置文件必须位于以下路径之一：

   * Windows：`C:\Windows\krb5.ini`
   * Linux：`/etc/krb5.conf`

   使用以下格式在 krb5.ini 或 krb5.conf 文件的一行中列出密钥表文件位置：

   * Windows：`default_keytab_name = file: C:\Windows\krb5.keytab`
   * Linux：`default_keytab_name=file:/etc/krb5.keytab`

> 注:<br>如果 Kerberos 配置不存在，则可以由域管理员创建一个配置。有关详细信息，请参阅[创建 Kerberos 配置文件](https://links.esri.com/create-kerberos-config-file)。