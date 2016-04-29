# NextGen 

aka SIM 2

### Description

Implement a system to set up an control scaled Sitecore solution: several Sitecore instances deployed to different servers acting with different roles.

### Requirements

1. GIT-like Command-Line interface talking to public API
2. JSON Manifest-driven system (one command creates/modifies manifest, another processes manifest)
3. Different options for cross-server communication: via SQL Server, via "polling" HTTP (agent-to-controller), via "pushing" HTTP (controller-to-host)

### SETUP

```bat
C:\> sim setup      
     --wwwroot C:\inetpub\wwwroot 
     --repository C:\Sitecore\Repository\8.0      
     --license C:\Sitecore\license.xml
		 
Default profile has been created.

C:\> sim setup-add-iis      
     --name local 
     --address localhost
		 
local IIS server is added.

C:\> sim setup-add-iis      
     --name test1 
     --address psstest1dk1.dk.sitecore.net      
     --username titan\usr 
     --password 12345
		 
test1 IIS server is added.

C:\> sim setup-add-iis      
     --name test2 
     --address psstest2dk1.dk.sitecore.net      
     --username titan\usr 
     --password 12345
		 
test1 IIS server is added.

C:\> sim setup-add-iis      
     --name test3      
     --address psstest3dk1.dk.sitecore.net      
     --username titan\usr      
     --password 12345
		 
test1 IIS server is added.

C:\> sim setup-add-sql      
     --name local 
     --address localhost\SQLEXPRESS      
     --username sa 
     --password 12345
		 
test1 SQL server is added.

C:\> sim setup-add-sql      
     --name test1 
     --address psstest1dk1.dk.sitecore.net\MSSQL      
     --username sa 
     --password 12345
		 
test1 SQL server is added.

C:\> sim setup-add-mongo      
     --name local 
     --address localhost
		 
local MongoDB server is added.

C:\> sim setup-add-mongo 
     --name test1 
     --address psstest1dk1.dk.sitecore.net
		 
test1 MongoDB server is added.
```

### DEPLOY SOLUTION

```bat
C:\Sitecore\Projects> mkdir MyProj

C:\Sitecore\Projects> cd MyProj

C:\Sitecore\Projects\MyProj> sim init

Sitecore solution has been created. 

C:\Sitecore\Projects\MyProj> sim install      
     --platform 8.1
		 
Sitecore 8.1 Update-2 has been noted.

C:\Sitecore\Projects\MyProj> sim install      
     --module Web Forms for Marketers
		 
Web Forms for Marketers 8.1 Update-1 (latest compatible) has been noted.

C:\Sitecore\Projects\MyProj> sim install      
     --module ExM
		 
Email Experience Manager 3.3 Initial Release (latest compatible) has been noted.

C:\Sitecore\Projects\MyProj> sim add-node      
     --name edit 
     --server local 
     --wwwroot website.edit      
     --data data.edit 
     --host edit.myproj.local 
     --role all-in-one
		 
myproj.edit node (all-in-one; local; website.edit; data.edit) has been noted.

C:\Sitecore\Projects\MyProj> sim add-node      
     --name www1 
     --server test2 
     --wwwroot D:\inetpub\wwwroot\myproj.www1      
     --data /App_Data 
     --host www1.myproj.local 
     --role delivery
		 
myproj.www1 node (all-in-one; test2; D:\inetpub\wwwroot\myproj.www1; /App_Data) has been noted.

C:\Sitecore\Projects\MyProj> sim add-node 
     --name www2 
     --server test3 
     --wwwroot D:\inetpub\wwwroot\myproj.www1 
     --data /App_Data 
     --host www2.myproj.local 
     --role delivery
		 
myproj.www1 node (all-in-one; test3; D:\inetpub\wwwroot\myproj.www2; /App_Data) has been noted.

C:\Sitecore\Projects\MyProj> sim map-sql 
     --db core 
     --server test1
		 
core SQL database is mapped with test1 SQL server.

C:\Sitecore\Projects\MyProj> sim map-sql 
     --db master 
     --server local
		 
master SQL database is mapped with local SQL server.

C:\Sitecore\Projects\MyProj> sim map-sql 
     --db web 
     --server test1
		 
web SQL database is mapped with test1 SQL server.

C:\Sitecore\Projects\MyProj> sim map-sql 
     --db session 
     --server test1
		 
session SQL database is mapped with test1 SQL server.

C:\Sitecore\Projects\MyProj> sim map-sql 
     --db exm.dispatch 
     --server test1
		 
session SQL database is mapped with test1 SQL server.

C:\Sitecore\Projects\MyProj> sim map-mongo 
     --db analytics 
     --server test1
		 
session SQL database is mapped with test1 MongoDB server.

C:\Sitecore\Projects\MyProj> sim map-mongo 
     --db tracking.live 
     --server test1
		 
session SQL database is mapped with test1 MongoDB server.

C:\Sitecore\Projects\MyProj> sim map-mongo 
     --db tracking.contact 
     --server test1
		 
session SQL database is mapped with test1 MongoDB server.

C:\Sitecore\Projects\MyProj> sim map-mongo 
     --db tracking.history 
     --server local
		 
session SQL database is mapped with test1 MongoDB server.

C:\Sitecore\Projects\MyProj>.sim

{
	"platform": {
		"version": "8.0 Update-1",
		"modules": {
			"Web Forms for Marketers": "8.1 Update-1",
			"Email Experience Manager": "3.3 Initial Release"
		}
	},
	"nodes": {
		"edit": {
			"server": "local",
			"host": "edit.myproj.local",
			"wwwroot": "website.edit",
			"data": "data.edit",
			"role": "all-in-one"
		},
		"www1": {
			"server": "test2",
			"host": "www1.myproj.local",
			"wwwroot": "D:\inetpub\wwwroot\myproj.www1",
			"data": "/App_Data",
			"role": "delivery"
		},
		"www1": {
			"server": "test3",
			"host": "www2.myproj.local",
			"wwwroot": "D:\inetpub\wwwroot\myproj.www2",
			"data": "/App_Data",
			"role": "delivery"
		}
	},
	"databases": {
		"sql": {
			"core": "test1",
			"master": "local",
			"web": "test1",
			"reporting": "test1",
			"exm.dispatch": "test1",
		},
		"mongo": {
			"analytics": "test1",
			"tracking.live": "local",
			"tracking.contact": "test1",
			"tracking.history": "local",
		},
	}
}

C:\Sitecore\Projects\MyProj> sim deploy

Solution has succesfully deployed.
```