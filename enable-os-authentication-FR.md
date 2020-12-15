# Activer l’authentification du système d’exploitation

> <p>Remarque:<br>L’authentification du système d’exploitation est actuellement disponible sur les systèmes d’exploitation Windows. L’authentification du système d’exploitation n’est pas disponible dans Insights desktop pour macOS.</p>

[Les connexions](https://doc.arcgis.com/fr/insights/latest/get-started/create-a-database-connection.htm) aux bases de données Microsoft SQL Server offrent deux méthodes d’authentification possibles : l’authentification SQL Server et l’authentification Windows. L’authentification SQL Server nécessite un nom d’utilisateur et un mot de passe SQL Server. L’authentification Windows utilise un compte d’utilisateur Windows local ou un compte de domaine de confiance.

SQL Server s’appuie sur Windows pour authentifier les comptes d’utilisateurs Windows.

Les conditions suivantes sont requises pour utiliser l’authentification du système d’exploitation afin de créer une connexion à une base de données :

* Votre déploiement de Insights doit être mis à jour vers Insights 2020.2 ou version ultérieure. Pour Insights in ArcGIS Enterprise, la mise à niveau doit inclure les [étapes supplémentaires](https://doc.arcgis.com/fr/insights/latest/get-started/install-insights.htm#ESRI_SECTION2_3872EDDC891E4414953E71B9B7C1E4FA) pour autoriser l’authentification du système d’exploitation ou les connexions aux bases de données si vous procédez à la mise à jour depuis Insights 2020.1 ou version antérieure.

* L’utilisateur du domaine doit bénéficier d’une [délégation accordée](#grant-delegation-to-the-Windows-domain-user) par l’administrateur du domaine.

* ArcGIS Enterprise doit être configuré pour [utiliser l’authentification Windows intégrée](https://enterprise.arcgis.com/fr/portal/latest/administer/windows/use-integrated-windows-authentication-with-your-portal.htm) (obligatoire uniquement pour Insights in ArcGIS Enterprise).

## <a name="grant-delegation-to-the-Windows-domain-user"></a>Accorder une délégation à un utilisateur du domaine Windows

L’administrateur de domaine doit accorder une délégation à un utilisateur du domaine. Le compte d’utilisateur de domaine sert à déléguer la responsabilité à d’autres utilisateurs du domaine.

Procédez comme suit pour accorder une délégation à un utilisateur du domaine :

1. Choisissez le compte de domaine pour lequel accorder la délégation.

   Nous vous conseillons d’utiliser un compte de domaine dont le mot de passe n’expire pas.

2. Créez un Nom de principal du service (SPN) sur l’ordinateur ArcGIS Server à l’aide de la commande suivante : `setspn -s http/ <computerName> <userName>`

   où :

   * `<computerName>` est le nom de domaine complet de la machine ArcGIS Server (par exemple, servername.domain.com)

   * `<userName>` est le nom d’utilisateur de domaine créé avec des autorisations de délégation.

   Notez le SPN, car vous en aurez besoin lors des étapes suivantes.

3. Dans le magasin Active Directory sur l’ordinateur ArcGIS Server, modifiez les propriétés pour approuver l’utilisateur pour la délégation des services SQL Server (MSSQLSvc) dans le domaine réservé aux utilisateurs.

   Les propriétés suivantes doivent être utilisées :

   * **N’approuver cet utilisateur que pour la délégation aux services spécifiés**

   * **Utiliser tout protocole d’authentification**

4. Créez un fichier keytab pour le domaine d’utilisateur identifié.

   Pour créer un fichier keytab, l’administrateur du domaine doit exécuter les commandes ktpass suivantes :

   `ktpass /out <krb5.keytab file location> /princ <SPN> /mapuser <delegationUsername> /pass <delegationPassword> /crypto all /ptype KRB5_NT_PRINCIPAL /mapop set`

   où :

   * `<SPN>` est le SPN créé au cours de l’étape précédente.

   * `<delegationUsername>` est le nom d’utilisateur du compte de délégation choisi.

   * `<delegationPassword>` est le mot de passe du compte de délégation choisi.

   Utilisez le bloc de code suivant en guise d’exemple :

   `ktpass /out C:\Windows\krb5.keytab /princ http/computer.example.com@EXAMPLE.COM /mapuser delegationUserName /pass pa$$word /crypto all /ptype KRB5_NT_PRINCIPAL /mapop set`

5. Assurez-vous que l’emplacement du fichier keytab est indiqué dans le fichier de configuration Kerberos. Le fichier de configuration Kerberos doit se trouver sur l’un des chemins d’accès suivants :

   * Windows  : C:\Windows\krb5.ini

   * Linux  : /etc/krb5.conf

   Spécifiez l’emplacement du fichier keytab dans le fichier krb5.ini ou le fichier krb5.conf sur une ligne, en respectant le format suivant :

   * Windows : default_keytab_name = file: C:\Windows\krb5.keytab

   * Linux : default_keytab_name=file:/etc/krb5.keytab

> <p>Remarque:<br>Si aucun fichier de configuration Kerberos n’existe, l’administrateur du domaine peut en créer un. Pour plus d’informations, reportez-vous à la rubrique Création d’un fichier de configuration Kerberos.</p>