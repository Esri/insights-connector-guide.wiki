# Delegowanie uprawnień na użytkownika domeny Windows

W przypadku [połączeń z bazą danych](https://doc.arcgis.com/pl/insights/latest/get-started/create-a-database-connection.htm) Microsoft SQL Server możliwe są dwie metody uwierzytelniania: uwierzytelnianie SQL Server i uwierzytelnianie Windows. W uwierzytelnianiu SQL Server używane są nazwa użytkownika i hasło SQL Server. W uwierzytelnianiu Windows używane jest lokalne konto użytkownika Windows lub konto w domenie zaufanej.

Aby możliwe było użycie uwierzytelniania systemu operacyjnego do tworzenia połączeń z bazą danych, muszą być spełnione następujące wymagania wstępne:

* Wdrożenie aplikacji Insights należy zaktualizować do wersji Insights 2020.2 lub nowszej.
* Administrator domeny musi delegować uprawnienia na użytkownika domeny.
* W oprogramowaniu ArcGIS Enterprise musi być skonfigurowane [korzystanie ze zintegrowanego uwierzytelniania systemu Windows](https://enterprise.arcgis.com/pl/portal/latest/administer/windows/use-integrated-windows-authentication-with-your-portal.htm) (wymagane tylko w przypadku aplikacji Insights in ArcGIS Enterprise).

Administrator domeny musi delegować uprawnienia na użytkownika domeny. Konto użytkownika domeny jest używane do delegowania zaufania na innych użytkowników domeny.

Aby delegować uprawnienia na użytkownika domeny, wykonaj następujące czynności:

1. Wybierz konto domeny, na które chcesz delegować uprawnienia.

   Najlepszą praktyką jest użycie konta domeny z hasłem, które nie traci ważności.

2. Utwórz [nazwę główną usługi (SPN)](https://links.esri.com/microsoft-spn) na komputerze serwera ArcGIS Server, wykonując następujące polecenie: `setspn -s http/ <computerName> <userName>`

   gdzie:

   * `<computerName>` jest w pełni kwalifikowaną nazwą domeny (FQDN) z komputera ArcGIS Server (na przykład servername.domain.com)
   * `<userName>` jest nazwą użytkownika domeny utworzonego z uprawnieniami do delegowania.

   Zanotuj nazwę SPN na potrzeby kolejnych etapów.

3. W aktywnym katalogu komputera ArcGIS Server zmodyfikuj właściwości w taki sposób, aby ufać użytkownikowi, który deleguje uprawnienia do usługi SQL Server (MSSQLSvc) w domenie, do której mają mieć dostęp użytkownicy.

   Należy użyć następujących właściwości:

   * **Ufaj uprawnieniom delegowanym przez użytkownika tylko do podanych usług**
   * **Użyj dowolnego protokołu uwierzytelniania**

4. Utwórz tabelę kluczy dla zidentyfikowanej domeny użytkownika.

   Aby utworzyć tabelę kluczy, administrator domeny musi wykonać następujące [polecenia ktpass](https://links.esri.com/microsoft-ktpass):

   `ktpass /out <krb5.keytab file location> /princ <SPN> /mapuser <delegationUsername> /pass <delegationPassword> /crypto all /ptype KRB5_NT_PRINCIPAL /mapop set`

   gdzie:

   * `<SPN>` jest nazwą SPN utworzoną w poprzednim etapie.
   * `<delegationUsername>` jest nazwą użytkownika wybranego konta delegowania uprawnień.
   * `<delegationPassword>` jest hasłem dla wybranego konta delegowania uprawnień

   Użyj następującego bloku kodu jako przykładu:

   `ktpass /out C:\Windows\krb5.keytab /princ http/computer.example.com@EXAMPLE.COM /mapuser delegationUserName /pass pa$$word /crypto all /ptype KRB5_NT_PRINCIPAL /mapop set`

5. Sprawdź, czy lokalizacja tabeli kluczy została podana w pliku konfiguracyjnym protokołu Kerberos. Plik konfiguracyjny protokołu Kerberos musi znajdować się w jednej z następujących ścieżek:

   * Windows: `C:\Windows\krb5.ini`
   * Linux: `/etc/krb5.conf`

   Wpisz w wierszu lokalizację pliku tabeli kluczy w pliku krb5.ini lub krb5.conf, stosując następujący format:

   * Windows: `default_keytab_name = file: C:\Windows\krb5.keytab`
   * Linux: `default_keytab_name=file:/etc/krb5.keytab`

> Notatka:<br>Jeśli konfiguracja protokołu Kerberos nie istnieje, może ją utworzyć administrator domeny. Więcej informacji na ten temat zawiera sekcja [Tworzenie pliku konfiguracyjnego protokołu Kerberos](https://links.esri.com/create-kerberos-config-file).