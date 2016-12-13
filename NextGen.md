# NextGen 

aka SIM 2

### Description

Implement a system to set up scaled Sitecore solution: several Sitecore instances deployed to different servers acting with different roles.

### Requirements

1. GIT-like Command-Line interface talking to public API
2. JSON Manifest-driven system (one command creates/modifies manifest, another processes manifest)

### SETUP

```bat
C:\> sim setup      
     --defaultLocation C:\inetpub\wwwroot 
     --license C:\Sitecore\license.xml
     
Default profile has been created.

C:\> sim server-add
     --name local 
     --address localhost
     
local server (IIS) is added.

C:\> sim server-add
     --name srv1 
     --address srv1.cloudapp.azure.net
     --username srv1\usr1
     --password 12345
     
srv1 server (IIS) is added.

C:\> sim server-add
     --name test2 
     --address srv2.cloudapp.azure.net
     --username srv2\usr1
     --password 12345
     
srv2 server (IIS) is added.

C:\> sim server-add
     --name test3      
     --address srv3.cloudapp.azure.net
     --username srv3\usr1     
     --password 12345
     
srv3 server (IIS) is added.

C:\> sim sql-add
     --name local
     --address localhost\SQLEXPRESS      
     --username sa 
     --password 12345
     
local SQL server is added.

C:\> sim sql-add
     --name sql1
     --address sql1.cloudapp.azure.net
     --username sa
     --password 12345
     
sql1 SQL server is added.

C:\> sim mongo-add
     --name local
     --address localhost
     
local MongoDB server is added.

C:\> sim mongo-add 
     --name mongo1
     --address mongo1.cloudapp.azure.net
     
mongo1 MongoDB server is added.
```

### CREATE SOLUTION

```bat
C:\> mkdir MyProj

C:\> cd MyProj

C:\MyProj> sim init

Sitecore solution has been created. 

C:\MyProj> sim platform-set 
           --version 8.2.0
     
Sitecore 8.2.0 has been noted.

C:\MyProj> sim module-add 
           --name EXM --version 3.4.0

Email Experience Manager 3.4.0 has been noted.

C:\MyProj> sim instance-add
           --name myproj.edit 
           --server local 
           --webroot website.edit      
           --dataFolder /App_Data
           --hosts edit.myproj.uat 
     
myproj.edit instance (all-in-one; local; website.edit; data.edit) has been noted.

C:\MyProj> sim instance-add      
           --name myproj.www1 
           --server srv1 
           --webroot D:\inetpub\wwwroot\myproj.www1      
           --dataFolder /App_Data 
           --hosts www1.myproj.uat 
           --role delivery
     
myproj.www1 instance (all-in-one; srv1; D:\inetpub\wwwroot\myproj.www1; /App_Data) has been noted.

C:\MyProj> sim instance-add 
           --name myproj.www2 
           --server srv2 
           --webroot D:\inetpub\wwwroot\myproj.www2
           --dataFolder /App_Data 
           --hosts www2.myproj.uat 
           --role delivery
     
myproj.www2 instance (all-in-one; srv2; D:\inetpub\wwwroot\myproj.www2; /App_Data) has been noted.

C:\MyProj> sim map-sql
     --db core 
     --sql sql1
     
core connection string is mapped with sql1 SQL Server.

C:\MyProj> sim map-sql 
     --db master 
     --sql local
     
master connection string is mapped with local SQL Server.

C:\MyProj> sim map-sql 
     --db web 
     --sql sql1
     
web connection string is mapped with sql1 SQL Server.

C:\MyProj> sim map-sql 
     --db session 
     --sql sql1
     
session connection string is mapped with sql1 SQL Server.

C:\MyProj> sim map-sql 
     --db exm.dispatch 
     --sql sql1
     
session connection string is mapped with sql1 SQL Server.

C:\MyProj> sim map-mongo 
     --db analytics 
     --mongo mongo1
     
session connection string is mapped with mongo1 MongoDB server.

C:\MyProj> sim map-mongo 
     --db tracking.live 
     --mongo mongo1
     
tracking.live connection string is mapped with mongo1 MongoDB server.

C:\MyProj> sim map-mongo 
     --db tracking.contact 
     --mongo mongo1
     
tracking.contact connection string is mapped with mongo1 MongoDB server.

C:\MyProj> sim map-mongo 
     --db tracking.history 
     --mongo local
     
tracking.history connection string is mapped with local MongoDB server.

C:\MyProj>.sim

{
  "platform": {
    "version": "8.2.0",    
  },
  "modules": {
    "EXM": {
      "version": "3.4.0"
    }
  },
  "instances": {
    "edit": {
      "server": "local",
      "host": "edit.myproj.uat",
      "wwwroot": "website.edit",
      "data": "data.edit",
      "role": "all-in-one"
    },
    "www1": {
      "server": "srv1",
      "host": "www1.myproj.uat",
      "wwwroot": "D:\inetpub\wwwroot\myproj.www1",
      "data": "/App_Data",
      "role": "delivery"
    },
    "www2": {
      "server": "srv2",
      "host": "www2.myproj.uat",
      "wwwroot": "D:\inetpub\wwwroot\myproj.www2",
      "data": "/App_Data",
      "role": "delivery"
    }
  },
  "databases": {
    "core": {
      "sql": "sql1"
    },
    "master": {
      "sql": "local"
    },
    "web": {
      "sql": "sql1"
    },
    "reporting": {
      "sql": "sql1"
    },
    "exm.dispatch": {
      "sql": "sql1"
    },
    "analytics": {
      "mongo": "mongo1"
    },
    "tracking.live": {
      "mongo": "mongo1"
    },
    "tracking.contact": {
      "mongo": "mongo1"
    },
    "tracking.history": {
      "mongo": "local"
    },
  }
}

```
### DEPLOY SOLUTION

```bat

C:\MyProj> sim deploy

Solution has succesfully deployed.
```