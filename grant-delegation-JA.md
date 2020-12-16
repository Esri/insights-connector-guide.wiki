# Windows ドメイン ユーザーへの委任付与

Microsoft SQL Server データセットへの[データベース接続](https://doc.arcgis.com/ja/insights/latest/get-started/create-a-database-connection.htm)では、SQL Server 認証と Windows 認証の 2 つの認証方法を使用できます。SQL Server 認証は、SQL Server ユーザー名とパスワードを使用して認証します。Windows 認証は、ローカル Windows ユーザー アカウントまたは信頼されたドメイン アカウントを使用します。

OS 認証を使用してデータベース接続を作成するには、次の前提条件が必要です。

* Insights 環境は、Insights 2020.2 以降に更新する必要があります。
* ドメイン管理者は、ドメイン ユーザーに委任を付与する必要があります。
* [統合 Windows 認証を使用](https://enterprise.arcgis.com/ja/portal/latest/administer/windows/use-integrated-windows-authentication-with-your-portal.htm)するように ArcGIS Enterprise を構成する必要があります (Insights in ArcGIS Enterprise でのみ必要)。

ドメイン管理者は、ドメイン ユーザーに委任を付与する必要があります。ドメイン ユーザーのアカウントを使用して、他のドメイン ユーザーへの信頼を委任することができます。

ドメイン ユーザーに委任を付与するには、次の手順に従います。

1. 委任を付与するドメイン アカウントを選択します。

   有効期限のないパスワードでドメイン アカウントを使用することをお勧めします。

2. 次のコマンドを使用して、ArcGIS Server コンピューター上に[サービス プリンシパル名 (SPN)](https://links.esri.com/microsoft-spn) を作成します。`setspn -s http/ <computerName> <userName>`

   ここで、

   * `<computerName>` は、ArcGIS Server コンピューターの完全修飾ドメイン名 (FQDN) です (例: `servername.domain.com`)
   * `<userName>` は委任許可を有するドメイン ユーザー名です。

   後の手順のために SPN をメモします。

3. ArcGIS Server コンピューター上のアクティブなディレクトリでプロパティを編集し、ユーザーを信頼して、ユーザーにアクセスさせるドメインの SQL Server サービス (MSSQLSvc) を委任します。

   次のプロパティを使用する必要があります。

   * **ユーザーへの信頼は、指定されたサービスへの委任のみについて実施**
   * **いずれかの認証プロトコルを使用**

4. 特定されたユーザー ドメインに対してキー タブを作成。

   キー タブを作成するには、ドメイン管理者は次の [ktpass コマンド](https://links.esri.com/microsoft-ktpass) を実行する必要があります。

   `ktpass /out <krb5.keytab file location> /princ <SPN> /mapuser <delegationUsername> /pass <delegationPassword> /crypto all /ptype KRB5_NT_PRINCIPAL /mapop set`

   ここで、

   * `<SPN>` は、前の手順で作成した SPN です。
   * `<delegationUsername>` は、選択した委任アカウントのユーザー名です。
   * `<delegationPassword>` は、選択した委任アカウントのパスワードです。

   例として、次のコード ブロックを使用します。

   `ktpass /out C:\Windows\krb5.keytab /princ http/computer.example.com@EXAMPLE.COM /mapuser delegationUserName /pass pa$$word /crypto all /ptype KRB5_NT_PRINCIPAL /mapop set`

5. キー タブの場所が Kerberos 構成ファイル内に指定されていることを確認します。Kerberos 構成ファイルは、次のいずれかのパスに配置されている必要があります。

   * Windows: `C:\Windows\krb5.ini`
   * Linux: `/etc/krb5.conf`

   次のフォーマットを使用して、krb5.ini または krb5.conf ファイルの列内のキー タブ ファイルの場所をリスト表示します。

   * Windows: `default_keytab_name = file: C:\Windows\krb5.keytab`
   * Linux: `default_keytab_name=file:/etc/krb5.keytab`

> メモ:<br>Kerberos 構成が存在しない場合は、ドメイン管理者が作成できます。詳細については、「[Kerberos 構成ファイルの作成](https://links.esri.com/create-kerberos-config-file)」をご参照ください。