Implement a command-line application that supports


##### 1. First run of the tool there is no selected projects

```
> sim project
{ 
  "success": false, 
  "data": "no project selected" 
}
```

##### 2. Checking the list of projects, nothing is there

```
> sim project list
{ 
  "success": true, 
  "data": []
}
```

##### 3. Adding a project

```
> sim project add patronus --location C:\inetpub\wwwroot\patronus --solution Patronus
{ 
  "success": true, 
  "data": "added" 
}
```

##### 4. Selecting the project (optional, but simplifies further syntax)

```
> sim project use patronus
{ 
  "success": true, 
  "data": "selected" 
}
```

##### 5. Checking the project status

```
> sim project
{
  "success": true, 
  "data": { 
    "name": "patronus",
    "location": "C:\inetpub\wwwroot\patronus",
    "source": {
      "solution": "C:\inetpub\wwwroot\patronus\Patronus.sln",
      "web": ""
    },
    "properties": {},
    "deployments": {
      "web": {},
      "sql": {},
      "mongo": []
    }
  }
}
```

##### 6. Defining sitecore version (as there is no "web" source project it will be generated)

```
> sim project set sitecore --version 8.1 --update 1
{ 
  "success": true, 
  "data": "saved" 
}
```

##### 7. Checking the status of project - see "properties" and "web"

```
> sim project
{
  "success": true, 
  "data": { 
    "name": "patronus",
    "location": "C:\inetpub\wwwroot\patronus",
    "source": {
      "solution": "C:\inetpub\wwwroot\patronus\Patronus.sln",
      "web": "C:\inetpub\wwwroot\patronus\Patronus.Web\Patronus.Web.csproj"
    },
    "properties": {
      "sitecore": {
        "version": "8.1",
        "update": "1",
        "hotfix": ""
      }
    },
    "deployments": {
      "web": {},
      "sql": {},
      "mongo": []
    }
  }
}
```

##### 8. Trying to deploy, but see an error as there is not local environment yet

```
> sim project deploy web local --name patronus.local --host patronus.local --location C:\inetpub\wwwroot\patronus\Website
{ 
  "success": false, 
  "data": "no local environment" 
}
```

##### 9. Checking the list of environments (empty as it is first run)

```
> sim env list
{ 
  "success": true, 
  "data": []
}
```

##### 10. Adding the local environment (it is global thing, no need to do that for every solution)

```
> sim env add local localhost --web --sql --mongo
{ 
  "success": true, 
  "data": "added"
}
```

##### 11. Checking the list of environments 

```
> sim env list
{ 
  "success": true, 
  "data": {
    "local": [ "web", "sql", "mongo" ]
  }
}
```

##### 12. Trying to deploy again, but databases must be deployed first

```
> sim project deploy web local --name patronus.local --host patronus.local --location C:\inetpub\wwwroot\patronus\Website
{ 
  "success": false, 
  "data": [
    "sql is not deployed",
    "mongo is not deployed"    
  ]
}
```

##### 13. Deploying sql databases

```
> sim project deploy sql local --location C:\inetpub\wwwroot\patronus\Databases --file Patronus.{Role} --name Patronus_{Role}
{ 
  "success": true, 
  "data": "deployed"
}
```

##### 14. Deploying mongo databases (just confiugring actually)

```
> sim project deploy mongo local --name Patronus_{Role}
{ 
  "success": true, 
  "data": "deployed"
}
```

##### 15. Deploying to local IIS and file system - it compiles the project and uses ms deploy 

```
> sim project deploy web local --name patronus --host patronus.local --location C:\inetpub\wwwroot\patronus\Website
{ 
  "success": true, 
  "data": "deployed"
}
```

##### 16. Checking status

```
> sim project
{
  "success": true, 
  "data": { 
    "name": "patronus",
    "location": "C:\inetpub\wwwroot\patronus",
    "source": {
      "solution": "C:\inetpub\wwwroot\patronus\Patronus.sln",
      "web": "C:\inetpub\wwwroot\patronus\Patronus.Web\Patronus.Web.csproj"
    },
    "properties": {
      "sitecore": {
        "version": "8.1",
        "update": "1",
        "hotfix": ""
      }
    },
    "deployments": {
      "web": {
        "local": {
          "patronus": {
            "host": "patronus.local",
            "location": "C:\inetpub\wwwroot\patronus\Website"
          }
        }
      },
      "sql": {
        "local": {
          "Patronus_Core": "C:\inetpub\wwwroot\patronus\Databases\Patronus.Core.mdf",
          "Patronus_Master": "C:\inetpub\wwwroot\patronus\Databases\Patronus.Master.mdf",
          "Patronus_Web": "C:\inetpub\wwwroot\patronus\Databases\Patronus.Web.mdf",
          "Patronus_Reporting": "C:\inetpub\wwwroot\patronus\Databases\Patronus.Reporting.mdf",
        }
      },
      "mongo": [
        "Patronus_analytics",
        "Patronus_tracking.live",
        "Patronus_tracking.history",
        "Patronus_tracking.contact"
      ]
    }
  }
}

```

##### 16. Checking status (partial)

```
> sim project --query "data.deployments"
{
  "web": {
    "local": {
      "patronus": {
        "host": "patronus.local",
        "location": "C:\inetpub\wwwroot\patronus\Website"
      }
    }
  },
  "sql": {
    "local": {
      "Patronus_Core": "C:\inetpub\wwwroot\patronus\Databases\Patronus.Core.mdf",
      "Patronus_Master": "C:\inetpub\wwwroot\patronus\Databases\Patronus.Master.mdf",
      "Patronus_Web": "C:\inetpub\wwwroot\patronus\Databases\Patronus.Web.mdf",
      "Patronus_Reporting": "C:\inetpub\wwwroot\patronus\Databases\Patronus.Reporting.mdf",
    }
  },
  "mongo": [
    "Patronus_analytics",
    "Patronus_tracking.live",
    "Patronus_tracking.history",
    "Patronus_tracking.contact"
  ]
}
```

##### 17. Adding the local environment (it is global thing, no need to do that for every solution)

```
> sim env add testing 10.0.0.16 --web
{ 
  "success": true, 
  "data": "added"
}
```

##### 18. Checking the list of environments 

```
> sim env list
{ 
  "success": true, 
  "data": {
    "local": [ "web", "sql", "mongo" ],
    "testing": [ "web" ]
  }
}
```

##### 19. Deploying to testing

```
> sim project deploy web testing --name patronus --host patronus.testing --location C:\inetpub\wwwroot\patronus\Website
{ 
  "success": true, 
  "data": "deployed"
}
```

##### 20. Checking status (partial)

```
> sim project --query "data.deployments.web"
{
  "local": {
    "patronus": {
      "host": "patronus.local",
      "location": "C:\inetpub\wwwroot\patronus\Website"
    }
  },
  "testing": {
    "patronus": {
      "host": "patronus.testing",
      "location": "C:\inetpub\wwwroot\patronus\Website"
    }
  }
}
```
