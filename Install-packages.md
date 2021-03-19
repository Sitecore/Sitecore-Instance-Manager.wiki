You can install custom packages or packages related to Sitecore modules using SIM:
![Install Packages](https://user-images.githubusercontent.com/20965100/111779364-b6626e80-88be-11eb-95e1-664059fa816c.png)

Under the hood a slightly different API is used to access different Sitecore versions in order to install a package:
* For 8.2 and earlier, no authentication is needed.
* For 9.0, authentication is implemented using Sitecore Services Client and .ASPXAUTH cookie.
* For 9.1 and later, authentication is implemented using Sitecore Identity Server and Bearer token.

If SIM is unable to get authentication cookie, the following message will be displayed:
![Authentication cookie](https://user-images.githubusercontent.com/20965100/111781994-2a057b00-88c1-11eb-98ac-e2219ee5ab9a.png)

In this case, you can try to use other credentials:

![Credentials](https://user-images.githubusercontent.com/20965100/111782109-515c4800-88c1-11eb-81dd-83a72c5b2399.png)