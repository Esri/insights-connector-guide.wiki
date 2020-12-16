# Concedere delega all'utente di dominio Windows

[Le connessioni di database](https://doc.arcgis.com/it/insights/latest/get-started/create-a-database-connection.htm) a database Microsoft SQL Server presentano due possibili metodi di autenticazione: autenticazione SQL Server e autenticazione Windows. L'autenticazione di SQL Server utilizza un nome utente SQL Server e una password per l'autenticazione. L'autenticazione di Windows utilizza un account utente Windows locale o un account di dominio attendibile.

I seguenti prerequisiti sono necessari prima di poter utilizzare l'autenticazione del sistema operativo per creare una connessione al database:

* L'installazione di Insights deve essere aggiornata a Insights 2020.2 o versioni successive.
* L'utente di dominio deve disporre di delega concessa dall'amministrazione del dominio.
* ArcGIS Enterprise deve essere configurato per [utilizzare Autenticazione integrata di Windows](https://enterprise.arcgis.com/it/portal/latest/administer/windows/use-integrated-windows-authentication-with-your-portal.htm) (richiesto solo per Insights in ArcGIS Enterprise).

L'amministratore del dominio deve concedere la delega a un utente del dominio. L'account dell'utente di dominio viene utilizzato per delegare l'attendibilità ad altri utenti del dominio.

Attenersi alla seguente procedura per concedere la delega a un utente del dominio:

1. Scegliere un account di dominio a cui concedere la delega.

   Si consiglia di utilizzare un account di dominio con una password senza scadenza.

2. Creare un [Service Principal Name (SPN)](https://links.esri.com/microsoft-spn) sul computer ArcGIS Server utilizzando il seguente comando: `setspn -s http/ <computerName> <userName>`

   dove:

   * `<computerName>` è il nome di dominio completo (FQDN) del computer ArcGIS Server (ad esempio, servername.domain.com)
   * `<userName>` è il nome utente di dominio creato con autorizzazioni di delega.

   Annotare l'SPN per le procedure successive.

3. Nella directory attiva sul computer ArcGIS Server, modificare le proprietà per rendere attendibile l'utente cui delegare i servizi SQL Server (MSSQLSvc) nel dominio a cui si desidera che gli utenti accedano.

   Devono essere utilizzate le seguenti proprietà:

   * **Rendere attendibile l'utente per la delega solo ai servizi specificati:**
   * **Usare qualsiasi protocollo di autenticazione**

4. Creare una scheda chiave per il dominio utente identificato.

   Per creare una scheda chiave, l'amministratore del dominio deve eseguire i seguenti [comandi ktpass](https://links.esri.com/microsoft-ktpass):

   `ktpass /out <krb5.keytab file location> /princ <SPN> /mapuser <delegationUsername> /pass <delegationPassword> /crypto all /ptype KRB5_NT_PRINCIPAL /mapop set`

   dove:

   * `<SPN>` è l'SPN creato nel passaggio precedente.
   * `<delegationUsername>` è il nome utente dell'account di delega prescelto.
   * `<delegationPassword>` è la password dell'account di delega prescelto

   Utilizzare il seguente codice di blocco come esempio:

   `ktpass /out C:\Windows\krb5.keytab /princ http/computer.example.com@EXAMPLE.COM /mapuser delegationUserName /pass pa$$word /crypto all /ptype KRB5_NT_PRINCIPAL /mapop set`

5. Assicurarsi che il percorso della scheda chiave sia specificato nel file di configurazione Kerberos. Il file di configurazione Kerberos deve trovarsi in uno dei seguenti percorsi:

   * Windows: `C:\Windows\krb5.ini`
   * Linux: `/etc/krb5.conf`

   Elencare il percorso file della scheda chiave nel file krb5.ini o krb5.conf in una riga utilizzando il seguente formato:

   * Windows: `default_keytab_name = file: C:\Windows\krb5.keytab`
   * Linux: `default_keytab_name=file:/etc/krb5.keytab`

> Nota:<br>Se la configurazione Kerberos non esiste, l'amministratore del dominio può crearne una. Per ulteriori informazioni, consultare [Creare un file di configurazione Kerberos](https://links.esri.com/create-kerberos-config-file).