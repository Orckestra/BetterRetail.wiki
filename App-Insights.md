To get detailed execution logs and usage statistics, you can connect the RefApp to Azure App Insights. General information about AppInsights you can read [here](https://docs.microsoft.com/en-us/azure/azure-monitor/app/app-insights-overview).

#### Connecting the RefApp to Azure App Insights

If the website is deployed as an Azure App Service, you can turn on AppInsights directly inside the Azure portal.

For other types of deployments - you will need to use the AppInsights Instrumentation key. The steps are:

1. Go to the [Azure Portal](https://portal.azure.com/), reach out to your certain AppInsights service, and check the key on the main Overview Page of such service.
![image](https://user-images.githubusercontent.com/57723696/147671292-1940a612-b3a8-49a7-a1a1-cb196e9d3bd1.png)

2. After you have the AppInsights Instrumentation Key (GUID value), you have to set it up for RefApp. You can choose any of the possible options:
- to specify it in the `web.config` of the deployed website. Go to the RefApp deployment folder, open the web.config file, open the path **configuration/appSettings** and for the key `APPINSIGHTS_INSTRUMENTATIONKEY` set up the GUID of the Instrumentation key.
- to specify it for the environment if it is expected to use this AppInsights Instrumentation key all the time. To do this on the developer station, run the `cmd` with administrator rights, and execute the command `rundll32.exe sysdm.cpl,EditEnvironmentVariables`. The window with current environment variables will open. In this window, add a new system variable with the name `AppSettings_APPINSIGHTS_INSTRUMENTATIONKEY` and a value of the Instrumentation key. 

  ![image](https://user-images.githubusercontent.com/57723696/147671460-7469ef57-48a7-49d1-b487-1c6de95e7052.png).

  After this, go back to the `cmd` window and run the command `iisreset` to affect the changes. The IIS service will be restarted.
	
3. At this point, the App Insights should already be connected to the website. Visit the website via browser, and within a few minutes the website related operations should appear in App Insights.

#### RefApp-specific logs on App Insights

In addition to the default website request logging that App Insights provides the RefApp has a few customizations:

- Exceptions in C1 functions are logged in "failures" section of in App Insights

  On the `Dependencies` tab the information about C1 functions' executions will appear. 
In the `Failures` section, on `Dependencies` tab, it will be possible to see the failed C1 Functions 
![image](https://user-images.githubusercontent.com/57723696/147672007-69a6a6e2-5f4a-4caa-abbd-6e82099d6d3d.png)
If you look into samples and open some, it is possible to see a very detailed log with information, where the function failed, what exception appeared, and the details of this exception.
![image](https://user-images.githubusercontent.com/57723696/147672113-79f80d94-b66f-48ce-a052-9eff8b25d8ad.png)

- To improve the readability of the statistics, the HTTP calls to API controls have their "operation name" in App Insights changed. The overridden operation name has format "`WFE{Variation} {ControllerName}.{MethodName}`". For example, if a controller named `ControllerA` is called to use the API method named `MethodX` on the RefApp website with the CM variation, the operation name will be displayed as "`WFECM ControllerA.MethodX`".

	
  In the `Performance` section of the AppInsights service, on the `Operations` tab, it will be possible to see the operations with the new formatting. 
Also, it is possible to filter by the `WFE` role to see only the RefApp logs. ![image](https://user-images.githubusercontent.com/57723696/147671714-5374c65b-a03d-49b9-9444-27e9aebdf57e.png) 
