Implement a command-line application that supports


##### 1. First run of the tool there is no selected projects

```
> sim project
{ 
  "success": false, 
  "elapsed": "00:00:00.325",
  "data": "no project selected" 
}
```

##### 2. Checking the list of projects, nothing is there

```
> sim project list
{ 
  "success": true, 
  "elapsed": "00:00:00.325",
  "data": []
}
```

##### 3. Adding a project

```
> sim project add mysite --location C:\inetpub\wwwroot\mysite --solution MySite
{ 
  "success": true, 
  "elapsed": "00:00:00.325",
  "data": "added" 
}
```

##### 4. Selecting the project (optional, but simplifies further syntax)

```
> sim project use mysite
{ 
  "success": true, 
  "elapsed": "00:00:00.325",
  "data": "selected" 
}
```

##### 5. Checking the project status

```
> sim project
{
  "success": true, 
  "elapsed": "00:00:00.325",
  "data": { 
    "name": "mysite",
    "location": "C:\inetpub\wwwroot\mysite",
    "source": {
      "solution": "C:\inetpub\wwwroot\mysite\MySite.sln",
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
  "elapsed": "00:00:00.325", 
  "data": "saved" 
}
```

##### 7. Checking the status of project - see "properties" and "web"

```
> sim project
{
  "success": true, 
  "elapsed": "00:00:00.325",
  "data": { 
    "name": "mysite",
    "location": "C:\inetpub\wwwroot\mysite",
    "source": {
      "solution": "C:\inetpub\wwwroot\mysite\MySite.sln",
      "web": "C:\inetpub\wwwroot\mysite\MySite.Web\MySite.Web.csproj"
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
> sim project deploy web local --name mysite.local --host mysite.local --location C:\inetpub\wwwroot\mysite\Website
{ 
  "success": false, 
  "elapsed": "00:00:00.325",
  "data": "no local environment" 
}
```

##### 9. Checking the list of environments (empty as it is first run)

```
> sim env list
{ 
  "success": true, 
  "elapsed": "00:00:00.325",
  "data": []
}
```

##### 10. Adding the local environment (it is global thing, no need to do that for every solution)

```
> sim env add local localhost --web --sql --mongo
{ 
  "success": true, 
  "elapsed": "00:00:00.325",
  "data": "added"
}
```

##### 11. Checking the list of environments 

```
> sim env list
{ 
  "success": true, 
  "elapsed": "00:00:00.325",
  "data": {
    "local": [ "web", "sql", "mongo" ]
  }
}
```

##### 12. Trying to deploy again, but databases must be deployed first

```
> sim project deploy web local --name mysite.local --host mysite.local --location C:\inetpub\wwwroot\mysite\Website
{ 
  "success": false, 
  "elapsed": "00:00:00.325",
  "data": [
    "sql is not deployed",
    "mongo is not deployed"    
  ]
}
```

##### 13. Deploying default sql databases

```
> sim project deploy sql local --defaults --name MySite_{Role} --file MySite.{Role} --location C:\inetpub\wwwroot\mysite\Databases
{ 
  "success": true, 
  "elapsed": "00:00:10.325",
  "data": "deployed"
}
```

##### 14. Deploying default mongo databases (just confiugring actually)

```
> sim project deploy mongo local --defaults --name MySite_{Role}
{ 
  "success": true, 
  "elapsed": "00:00:06.325",
  "data": "deployed"
}
```

##### 15. Deploying to local IIS and file system - it compiles the project and uses ms deploy 

```
> sim project deploy web local --name mysite --host mysite.local --location C:\inetpub\wwwroot\mysite\Website
{ 
  "success": true, 
  "elapsed": "00:01:00.525",
  "data": "deployed"
}
```

##### 16. Checking status

```
> sim project
{
  "success": true, 
  "data": { 
    "name": "mysite",
    "location": "C:\inetpub\wwwroot\mysite",
    "source": {
      "solution": "C:\inetpub\wwwroot\mysite\MySite.sln",
      "web": "C:\inetpub\wwwroot\mysite\MySite.Web\MySite.Web.csproj"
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
          "mysite": {
            "host": "mysite.local",
            "location": "C:\inetpub\wwwroot\mysite\Website"
          }
        }
      },
      "sql": {
        "local": {
          "MySite_Core": "C:\inetpub\wwwroot\mysite\Databases\MySite.Core.mdf",
          "MySite_Master": "C:\inetpub\wwwroot\mysite\Databases\MySite.Master.mdf",
          "MySite_Web": "C:\inetpub\wwwroot\mysite\Databases\MySite.Web.mdf",
          "MySite_Reporting": "C:\inetpub\wwwroot\mysite\Databases\MySite.Reporting.mdf",
        }
      },
      "mongo": [
        "MySite_analytics",
        "MySite_tracking.live",
        "MySite_tracking.history",
        "MySite_tracking.contact"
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
      "mysite": {
        "host": "mysite.local",
        "location": "C:\inetpub\wwwroot\mysite\Website"
      }
    }
  },
  "sql": {
    "local": {
      "MySite_Core": "C:\inetpub\wwwroot\mysite\Databases\MySite.Core.mdf",
      "MySite_Master": "C:\inetpub\wwwroot\mysite\Databases\MySite.Master.mdf",
      "MySite_Web": "C:\inetpub\wwwroot\mysite\Databases\MySite.Web.mdf",
      "MySite_Reporting": "C:\inetpub\wwwroot\mysite\Databases\MySite.Reporting.mdf",
    }
  },
  "mongo": [
    "MySite_analytics",
    "MySite_tracking.live",
    "MySite_tracking.history",
    "MySite_tracking.contact"
  ]
}
```

##### 17. Adding the local environment (it is global thing, no need to do that for every solution)

```
> sim env add testing 10.0.0.16 --web
{ 
  "success": true, 
  "elapsed": "00:00:00.325",
  "data": "added"
}
```

##### 18. Checking the list of environments 

```
> sim env list
{ 
  "success": true, 
  "elapsed": "00:00:00.325",
  "data": {
    "local": [ "web", "sql", "mongo" ],
    "testing": [ "web" ]
  }
}
```

##### 19. Deploying to testing

```
> sim project deploy web testing --name mysite --host mysite.testing --location C:\inetpub\wwwroot\mysite\Website
{ 
  "success": true, 
  "elapsed": "00:02:00.325",
  "data": "deployed"
}
```

##### 20. Checking status (partial)

```
> sim project --query "data.deployments.web"
{
  "local": {
    "mysite": {
      "host": "mysite.local",
      "location": "C:\inetpub\wwwroot\mysite\Website"
    }
  },
  "testing": {
    "mysite": {
      "host": "mysite.testing",
      "location": "C:\inetpub\wwwroot\mysite\Website"
    }
  }
}
```

##### 21. Adding the dbs environment 

```
> sim env add dbs 10.0.0.22 --sql --mongo
{ 
  "success": true, 
  "elapsed": "00:00:00.325",
  "data": "added"
}
```

##### 22. Checking the list of environments 

```
> sim env list
{ 
  "success": true, 
  "elapsed": "00:00:00.325",
  "data": {
    "local": [ "web", "sql", "mongo" ],
    "testing": [ "web" ],
    "dbs": [ "sql", "mongo" ]
  }
}
```

##### 23. Transferring databases to dbs 

The following commands not only move databases, but also update ConnectionStrings.config files of both mysite.local and mysite.testing instances

```
> sim project deploy sql --move local dbs
{ 
  "success": true, 
  "elapsed": "00:10:12.123",
  "data": "deployed"
}

> sim project deploy mongo --move local dbs
{ 
  "success": true, 
  "elapsed": "00:01:12.123",
  "data": "deployed"
}
```

##### 24. Checking status (partial)

```
> sim project --query "data.deployments.sql"
{
  "local: {},
  "dbs": {
    "MySite_Core": "C:\inetpub\wwwroot\mysite\Databases\MySite.Core.mdf",
    "MySite_Master": "C:\inetpub\wwwroot\mysite\Databases\MySite.Master.mdf",
    "MySite_Web": "C:\inetpub\wwwroot\mysite\Databases\MySite.Web.mdf",
    "MySite_Reporting": "C:\inetpub\wwwroot\mysite\Databases\MySite.Reporting.mdf",
  }
}
```

##### 25. Making a backup of databases

```
> sim project backup sql dbs --message "Deployed" --file MySite.{Role}-deployed --location C:\inetpub\wwwroot\mysite\backup\databases
{
  "success": true,
  "elapsed": "00:00:12.123",
  "data": "done"
}
```

##### 26. Restoring master database from backup

Restore database operation recycles application pools of all instances that use the given instance

```
> sim project restore sql dbs --name MySite_Master --source C:\inetpub\wwwroot\mysite\backup\databases\MySite.{Role}-deployed.bak
{
  "success": true,
  "elapsed": "00:01:12.123",
  "data": "restored"
}
```




