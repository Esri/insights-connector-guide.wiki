# Gewähren der Berechtigung "Grant delegation" für den Windows-Domänenbenutzer

Für [Datenbankverbindungen](https://doc.arcgis.com/de/insights/latest/get-started/create-a-database-connection.htm) mit Microsoft SQL Server-Datenbanken gibt es zwei mögliche Authentifizierungsmethoden: Die SQL Server-Authentifizierung und die Windows-Authentifizierung. Bei der SQL Server- Authentifizierung wird ein SQL Server-Benutzername und -Kennwort für die Authentifizierung verwendet. Die Windows- Authentifizierung verwendet ein lokales Windows-Benutzerkonto oder ein vertrauenswürdiges Domänenkonto.

Bevor mithilfe der Betriebssystem-Authentifizierung eine Datenbankverbindung erstellt werden kann, müssen die folgenden Voraussetzungen erfüllt sein:

* Ihre Insights-Bereitstellung muss auf Insights 2020.2 oder höher aktualisiert werden.
* Dem Domänenbenutzer muss vom Domänenadministrator die Berechtigung "Grant delegation" gewährt werden.
* ArcGIS Enterprise muss für die [Verwendung der integrierten Windows-Authentifizierung](https://enterprise.arcgis.com/de/portal/latest/administer/windows/use-integrated-windows-authentication-with-your-portal.htm) konfiguriert werden (nur für Insights in ArcGIS Enterprise erforderlich).

Der Domänenadministrator muss dem Domänenbenutzer die Berechtigung "Grant delegation" gewähren. Das Konto des Domänenbenutzers wird verwendet, um eine Vertrauensstellung an andere Domänenbenutzer zu delegieren.

Führen Sie die folgenden Schritte aus, um einem Domänenbenutzer die Berechtigung "Grant delegation" zu gewähren:

1. Wählen Sie ein Domänenkonto aus, für das die Berechtigung "Grant delegation" gewährt werden sollen.
 
   Es empfiehlt sich, ein Domänenkonto mit einem Kennwort anzugeben, das nicht abläuft.

2. Erstellen Sie einen [Service Principal Name (SPN)](https://links.esri.com/microsoft-spn) auf dem ArcGIS Server-Computer, indem Sie den folgenden Befehl ausführen: `setspn -s http/ <computerName> <userName>`

   Dabei gilt:

   * `<computerName>` ist der vollständig qualifizierte Domänenname (Fully Qualified Domain Name, FQDN) des ArcGIS Server-Computers (zum Beispiel `servername.domain.com`)
   * `<userName>` ist der mit der Berechtigung "Grant delegation" erstellte Name des Domänenbenutzers.

   Notieren Sie sich den SPN für später.

3. Bearbeiten Sie im aktiven Verzeichnis auf dem ArcGIS Server-Computer die Eigenschaften, um dem Benutzer zu vertrauen, SQL Server-Services (MSSQLSvc) in der Domäne zu delegieren, auf die die Benutzer Zugriff haben sollen.

   Die folgenden Eigenschaften sind erforderlich:

   * **Benutzer bei Delegierungen angegebener Dienste vertrauen**
   * **Beliebiges Authentifizierungsprotokoll verwenden**

4. Erstellen Sie eine Schlüsseltabelle für die identifizierte Benutzerdomäne.

   Um eine Schlüsseltabelle zu erstellen, muss der Domänenadministrator die folgenden [ktpass-Befehle](https://links.esri.com/microsoft-ktpass) ausführen:

   `ktpass /out <krb5.keytab file location> /princ <SPN> /mapuser <delegationUsername> /pass <delegationPassword> /crypto all /ptype KRB5_NT_PRINCIPAL /mapop set`

   Dabei gilt:

   * `<SPN>` ist der im vorherigen Schritt erstellte SPN.
   * `<delegationUsername>` ist der Benutzername des ausgewählten Delegierungskontos.
   * `<delegationPassword>` ist das Kennwort für das ausgewählte Delegierungskonto.

   Verwenden Sie den folgenden Code-Block als Beispiel:

   `ktpass /out C:\Windows\krb5.keytab /princ http/computer.example.com@EXAMPLE.COM /mapuser delegationUserName /pass pa$$word /crypto all /ptype KRB5_NT_PRINCIPAL /mapop set`

5. Stellen Sie sicher, dass der Speicherort der Schlüsseltabelle in der Kerberos-Konfigurationsdatei angegeben ist. Die Kerberos-Konfigurationsdatei muss sich in einem der folgenden Pfade befinden:

   * Windows: `C:\Windows\krb5.ini`
   * Linux: `/etc/krb5.conf`

   Geben Sie den Speicherort der Schlüsseltabellendatei in der krb5.ini- oder der krb5.conf-Datei im folgenden Format in einer Zeile an:

   * Windows: `default_keytab_name = file: C:\Windows\krb5.keytab`
   * Linux: `default_keytab_name=file:/etc/krb5.keytab`

> <p>Hinweis:<br>Wenn keine Kerberos-Konfigurationsdatei vorhanden ist, kann eine vom Domänenadministrator erstellt werden. Weitere Informationen finden Sie unter [Erstellen einer Kerberos-Konfigurationsdatei](https://links.esri.com/create-kerberos-config-file).</p>