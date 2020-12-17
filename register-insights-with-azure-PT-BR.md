# Registre ArcGIS Insights com Microsoft Azure

Antes de você poder criar uma conexão para Microsoft OneDrive e Microsoft SharePoint, seu administrador Microsoft 365 deve registrar Insights com Microsoft Azure. Após o Insights ser registrado no Azure, você pode criar conexões em ambos OneDrive e SharePoint.

1. Abra Azure ([https://portal.azure.com/#home](https://portal.azure.com/#home)).

2. Em **Serviços Azure**, clique em **Registros de aplicativo**. Se você não visualizar **Registros de aplicativo**, utilize a barra de pesquisa para localizar o serviço.

3. Clique em **Novo registro**.

4. Insira uma nome para seu aplicativo e clique em **Registrar**.

5. Na página **Registros de aplicativo**, clique no nome de exibição do aplicativo que você registrou.

6. Na guia de visão geral, copie o valor do **ID de Aplicativo (cliente)**.

   Você precisará do ID posteriormente quando você criar a conexão para OneDrive e SharePoint do Insights.

7. Clique na guia **Autenticação**.

8. Na caixa de diálogo **Web**, em **Redirecionar URIs**, clique em **Adicionar URI**.

9. Insira a URI da sua organizaçãoInsights:

   * Para Insights in ArcGIS Online, insira `https://insights.arcgis.com/msal-callback.html`.
   * Para Insights in ArcGIS Enterprise, insira a URL da sua organização, seguido por `/msal-callback.html`, por exemplo, `https://webadaptorhost.domain.com/portal/apps/insights/msal-callback.html`.

10. Em **Concessão implícita**, assegure que **Tokens de acesso** e **Tokens de ID** sejam selecionados.

   Insights está agora registrado com seu aplicativo OneDrive. Junto com o valor **ID do (cliente) Aplicativo**, você também precisará de seu nome de organização para criar uma conexão OneDrive.

11. Clique na guia **Permissões de API**.

12. Clique em **Adicionar uma permissão**. Na janela **Solicitar permissões de API**, selecione **SharePoint**.

13. Em **Que tipo de permissões seu aplicativo requer?**, selecione **Permissões delegadas**.

14. Em **AllSites**, selecione **AllSites.Read**. Em **MyFiles**, Selecione **MyFiles.Read**.

15. Feche a janela **Solicite permissões de API**.

16. Clique em **Conceder consentimento do administrador** do usuário. Clique em **Sim** para verificar se você deseja conceder permissões à conta.

17. Clique em seu nome do usuário para exibir suas informações de registro.

   As informações da conta são exibidas no formato `username@organizationname.com`.

18. Copie o nome da organização da sua referência ao criar a conexão no Insights.

Para mais informações sobre permissões de API, consulte [Gerenciar o registro do aplicativo e a permissão da API para notificações do Microsoft Graph](https://links.esri.com/microsoft-graphs).