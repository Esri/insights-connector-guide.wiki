# Windows 도메인 사용자에게 위임 권한 부여

Microsoft SQL Server 데이터베이스에 [데이터베이스를 연결](https://doc.arcgis.com/ko/insights/latest/get-started/create-a-database-connection.htm)하는 데는 SQL Server 인증과 Windows 인증이라는 두 가지 인증 방법이 있습니다. SQL Server 인증은 SQL Server 사용자 이름과 비밀번호를 사용하여 인증합니다. Windows 인증은 로컬 Windows 사용자 계정 또는 신뢰할 수 있는 도메인 계정을 사용합니다.

OS 인증을 사용하여 데이터베이스 연결을 생성하려면 다음 전제 조건이 필요합니다.

* Insights 배포를 Insights 2020.2 이후 버전으로 업데이트해야 합니다.
* 도메인 관리자는 도메인 사용자에게 위임 권한을 부여해야 합니다.
* ArcGIS Enterprise는 [Windows 통합 인증을 사용](https://enterprise.arcgis.com/ko/portal/latest/administer/windows/use-integrated-windows-authentication-with-your-portal.htm)하도록 구성되어야 합니다(Insights in ArcGIS Enterprise에만 필요).

도메인 관리자는 도메인 사용자에게 위임 권한을 부여해야 합니다. 도메인 사용자 계정은 다른 도메인 사용자에게 신뢰를 위임하는 데 사용됩니다.

다음 단계에 따라 도메인 사용자에게 위임 권한을 부여합니다.

1. 위임 권한을 부여할 도메인 계정을 선택합니다.

   비밀번호가 만료되지 않은 도메인 계정을 사용하는 것이 좋습니다.

2. 다음 명령을 사용하여 [서비스 사용자 이름(SPN)](https://links.esri.com/microsoft-spn)을 ArcGIS Server 머신에 생성합니다. `setspn -s http/ <computerName> <userName>`

   여기서 각 항목 정보는 다음과 같습니다.

   * `<computerName>`은 ArcGIS Server 머신의 정규화된 도메인 이름(FQDN)입니다(예시: `servername.domain.com`).
   * `<userName>`은 위임 권한으로 작성된 도메인 사용자 이름입니다.

   이후 단계를 위해 SPN을 기록해 두세요.

3. 사용자가 접속할 도메인에서 ArcGIS Server 서비스(MSSQLSvc)를 위임할 사용자를 신뢰하도록 SQL Server 머신의 액티브 디렉터리 내 등록정보를 편집합니다.

   다음 등록정보를 사용해야 합니다.

   * **지정된 서비스의 위임에 대한 사용자 신뢰**
   * **모든 인증 프로토콜 사용**

4. 식별된 사용자 도메인에 대한 키 탭을 생성합니다.

   키 탭을 생성하려면 도메인 관리자가 다음 [ktpass 명령](https://links.esri.com/microsoft-ktpass)을 실행해야 합니다.

   `ktpass /out <krb5.keytab file location> /princ <SPN> /mapuser <delegationUsername> /pass <delegationPassword> /crypto all /ptype KRB5_NT_PRINCIPAL /mapop set`

   여기서 각 항목 정보는 다음과 같습니다.

   * `<SPN>`은 이전 단계에서 생성된 SPN입니다.
   * `<delegationUsername>`는 선택한 위임 계정의 사용자 이름입니다.
   * `<delegationPassword>`는 선택한 위임 계정의 비밀번호입니다.

   다음 코드 블록을 예시로 사용합니다.

   `ktpass /out C:\Windows\krb5.keytab /princ http/computer.example.com@EXAMPLE.COM /mapuser delegationUserName /pass pa$$word /crypto all /ptype KRB5_NT_PRINCIPAL /mapop set`

5. Kerberos 구성 파일에 키 탭 위치가 지정되어 있는지 확인합니다. Kerberos 구성 파일은 다음 경로 중 하나에 있어야 합니다.

   * Windows: `C:\Windows\krb5.ini`
   * Linux: `/etc/krb5.conf`

   krb5.ini 또는 krb5.conf 파일의 키 탭 파일 위치를 다음 형식으로 한 줄에 나열합니다.

   * Windows: `default_keytab_name = file: C:\Windows\krb5.keytab`
   * Linux: `default_keytab_name=file:/etc/krb5.keytab`

> 비고:<br>Kerberos 구성이 종료되지 않으면 도메인 관리자가 구성을 생성할 수 있습니다. 자세한 내용은 [Kerberos 구성 파일 생성](https://links.esri.com/create-kerberos-config-file)을 참고하세요.