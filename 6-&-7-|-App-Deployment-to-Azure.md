These commands create a app service plan and a webapp in azure:
* az appservice plan create --name myAppServicePlan --resource-group cloudburst-rg --sku B2 --is-linux
* az webapp create --resource-group cloudburst-rg --plan myAppServicePlan --name CloudburstComposeApp --multicontainer-config-type compose --multicontainer-config-file docker-compose.webapp.yml

Up next the ACR is added to the Azure Deployment Center. The webapp is now online: https://cloudburstcomposeapp.azurewebsites.net
