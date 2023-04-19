# Utilities

## -Install Dotnet Global
    dotnet tool install --global dotnet-ef
## -LaunchSettings
    "RidderSettingsDebbugger": {
      "commandName": "Project",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      },
      "applicationUrl": "http://localhost:5000"
    }
## -Connection Strings
    "DefaultDatabase.local3": "Server=.\\SQLEXPRESS; Database=DatabaseName; Trusted_Connection=True;",
    "DefaultDatabase.local4": "Server=(local);Database=DatabaseName;Trusted_Connection=True;MultipleActiveResultSets=true;Application Name=SolutionName"

## Reseed ID
    DBCC CHECKIDENT ('[TestTable]', RESEED, 0);

## Migrations
     dotnet ef migrations add MigrationName
     dotnet ef migrations remove MigrationName or nothing to remove last migration
     dotnet ef migrations script MigrationName  -o archivoNombre.sql
     dotnet ef migrations script MigrationName  -o archivoNombre.sql --idempotent // verifica primero que esa migracion no este aplicada


## Cake Publish
    dotnet cake --target=publicar

## Cake Run 
    dotnet cake


