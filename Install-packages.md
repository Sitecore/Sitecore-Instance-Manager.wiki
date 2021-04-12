You can install custom packages or packages related to Sitecore modules using SIM:
![Install Packages](https://user-images.githubusercontent.com/20965100/111779364-b6626e80-88be-11eb-95e1-664059fa816c.png)

Using this feature you can install packages located under the 'Local Repository' folder defined in Settings.
![Install Packages](https://user-images.githubusercontent.com/20965100/111783082-7f8e5780-88c2-11eb-9bd1-1ea11494313f.png)

![Install Packages](https://user-images.githubusercontent.com/20965100/111783204-a5b3f780-88c2-11eb-81dc-f9dbd5fa3123.png)

![Install Packages](https://user-images.githubusercontent.com/20965100/111783287-bb292180-88c2-11eb-90c1-d0bb7d2f125a.png)

Under the hood a slightly different API is used to access different Sitecore versions in order to install a package:
* For 8.2 and earlier, no authentication is needed.
* For 9.0, authentication is implemented using Sitecore Services Client and .ASPXAUTH cookie.
* For 9.1 and later, authentication is implemented using Sitecore Identity Server and Bearer token.

If SIM is unable to get authentication cookie, the following message will be displayed:
![Authentication cookie](https://user-images.githubusercontent.com/20965100/111781994-2a057b00-88c1-11eb-98ac-e2219ee5ab9a.png)

In this case, you should enter other credentials to repeat the action:

![Credentials](https://user-images.githubusercontent.com/20965100/111782109-515c4800-88c1-11eb-81dd-83a72c5b2399.png)

If SIM is unable to get authentication Bearer token, the following message will be displayed:
![Bearer token](https://user-images.githubusercontent.com/20965100/114353729-08bd4500-9b76-11eb-9723-0db8901b4a10.png)

In this case, you should enter other Sitecore Identity Server URI and/or credentials to repeat the action:

![Credentials](https://user-images.githubusercontent.com/20965100/111782518-c465be80-88c1-11eb-92e5-1e027d4e3974.png)