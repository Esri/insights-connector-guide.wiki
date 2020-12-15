# Habilitar autenticação de SO

> <p>Anotação:<br>A autenticação do SO está atualmente disponível em sistemas operacionaisWindows. A autenticação do SO não está disponível no Insights desktop para macOS.</p>

[Conexões de banco de dados](https://doc.arcgis.com/pt-br/insights/latest/get-started/create-a-database-connection.htm) para bancos de dados Microsoft SQL Server têm dois métodos de autenticação possíveis: SQL Server autenticação e Windows autenticação. SQL Server a autenticação utiliza um SQL Server nome do usuário e senha para autenticar. Windows a autenticação utiliza uma conta de usuário local Windows ou conta de domínio confiável.

SQL Server conta com Windows para autenticar as contas de usuário Windows.

Os seguintes pré-requisitos são necessários antes que a autenticação do SO possa ser usada para criar uma conexão com o banco de dados:

* Sua implantação do Insights deve ser atualizada para Insights 2020.2 ou posterior. Para Insights in ArcGIS Enterprise, a atualização deve incluir as [etapas adicionais](https://doc.arcgis.com/pt-br/insights/latest/get-started/install-insights.htm#ESRI_SECTION2_3872EDDC891E4414953E71B9B7C1E4FA) para permitir a autenticação do sistema operacional para conexões do banco de dados se você estiver atualizando de Insights 2020.1 ou anterior.
* O usuário de domínio deve ter a [delegação concedida](#grant-delegation-to-the-Windows-domain-user) pelo administrador de domínio.
* ArcGIS Enterprise deve ser configurado [utilize Autenticação Windows Integrada](https://enterprise.arcgis.com/pt-br/portal/latest/administer/windows/use-integrated-windows-authentication-with-your-portal.htm) (exigido somente para Insights in ArcGIS Enterprise).

## <a name="grant-delegation-to-the-Windows-domain-user"></a>Conceda a delegação para o usuário de domínio Windows

O administrador do domínio deve conceder a delegação a um usuário do domínio. A conta do usuário do domínio é usada para delegar confiança a outros usuários do domínio.

Use as etapas a seguir para conceder delegação a um usuário do domínio:

1. Escolha uma conta de domínio para conceder delegação.

   É uma prática recomendada usar uma conta de domínio com uma senha que não expire.

2. Crie um Nome de Serviço Principal (SPN) na máquina ArcGIS Server utilizando o comando seguinte: `setspn -s http/ <computerName> <userName>`

   Onde:

   * `<computerName>` é o nome de domínio completamente qualificado (FQDN) da máquina ArcGIS Server (por exemplo, servername.domain.com)

   * `<userName>` é o nome de usuário do domínio criado com permissões de delegação.
   
   Note o SPN das etapas posteriores.

3. No diretório ativo da máquina ArcGIS Server, edite as propriedades para confiar no usuário para delegar serviços SQL Server (MSSQLSvc) no domínio que você deseja que os usuários acessem.

   As propriedades seguintes devem ser utilizadas:

   * **Confie no usuário para delegação apenas aos serviços especificados**
  
   * **Utilize qualquer protocolo de autenticação**

4. Crie uma guia chave do domínio de usuário identificado.

   Para criar uma guia chave, o administrador do domínio deve executar os seguintes [comandos ktpass](https://links.esri.com/microsoft-ktpass):

   `ktpass /out <krb5.keytab file location> /princ <SPN> /mapuser <delegationUsername> /pass <delegationPassword> /crypto all /ptype KRB5_NT_PRINCIPAL /mapop set`

   Onde:
 
   * `<SPN>` é o SPN criado na etapa anterior.

   * `<delegationUsername>` é o nome de usuário da conta de delegação escolhida.

   * `<delegationPassword>` é a senha da conta de delegação escolhida

   Utilize o seguinte bloco de código como exemplo:

   `ktpass /out C:\Windows\krb5.keytab /princ http/computer.example.com@EXAMPLE.COM /mapuser delegationUserName /pass pa$$word /crypto all /ptype KRB5_NT_PRINCIPAL /mapop set`

5. Verifique se o local da guia chave está especificado no arquivo de configuração Kerberos. O arquivo de configuração Kerberos deve estar localizado em um dos seguintes caminhos:

   * Windows: C:\Windows\krb5.ini

   * Linux: /etc/krb5.conf

   Liste a localização do arquivo de guia chave no krb5.ini ou arquivo krb5.conf em uma linha utilizando o formato seguinte:

   * Windows: default_keytab_name = file: C:\Windows\krb5.keytab

   * Linux: default_keytab_name=file:/etc/krb5.keytab

   > <p>Anotação:<br>Se a configuração de Kerberos não sair, uma pode ser criada pelo administrador do domínio. Para mais informações, consulte [Criando um arquivo de configuração de Kerberos](https://links.esri.com/create-kerberos-config-file).</p>