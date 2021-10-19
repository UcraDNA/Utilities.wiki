# Utilities
## - Install Dotnet Global
 dotnet tool install --global dotnet-ef
## -LunchSettings
    "RidderSettingsDebbugger": {
      "commandName": "Project",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      },
      "applicationUrl": "http://localhost:5000"
    }
## -Connection Strings
    "DefaultDatabase.local3": "Server=.\\SQLEXPRESS; Database=CLAIMS_ART; Trusted_Connection=True;",
    "DefaultDatabase.local4": "Server=(local);Database=CLAIMS_ART;Trusted_Connection=True;MultipleActiveResultSets=true;Application Name=ClaimsServiceART"