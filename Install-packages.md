You can install custom packages or packages related to Sitecore modules using SIM:
![Install Packages](https://user-images.githubusercontent.com/20965100/111779364-b6626e80-88be-11eb-95e1-664059fa816c.png)

Using this feature you can install packages located under the 'Local Repository' folder defined in Settings.
![Install Packages](https://user-images.githubusercontent.com/20965100/111783082-7f8e5780-88c2-11eb-9bd1-1ea11494313f.png)

![Install Packages](https://user-images.githubusercontent.com/20965100/111783204-a5b3f780-88c2-11eb-81dc-f9dbd5fa3123.png)

![Install Packages](https://user-images.githubusercontent.com/20965100/111783287-bb292180-88c2-11eb-90c1-d0bb7d2f125a.png)

Under the hood a slightly different API is used to access different Sitecore versions in order to install a package:
* For 8.2 and earlier, no authentication is needed.
* For 9.0, authentication is implemented using Sitecore Services Client and .ASPXAUTH cookie. **Please note** that these services require an SSL/TLS connection, so a valid certificate and SSL binding for a Sitecore site where a package should be installed is needed to be set up.
* For 9.1 and later, authentication is implemented using Sitecore Identity Server and Bearer token.

If SIM is unable to get authentication cookie, the following message will be displayed:

![Authentication cookie](https://user-images.githubusercontent.com/20965100/111781994-2a057b00-88c1-11eb-98ac-e2219ee5ab9a.png)

In this case, you should enter other credentials to repeat the action, for example, as follows:

![Credentials](https://user-images.githubusercontent.com/20965100/114354757-51293280-9b77-11eb-86ff-48cdd777f9a3.png)

If SIM is unable to get authentication Bearer token, the following message will be displayed:

![Bearer token](https://user-images.githubusercontent.com/20965100/114354441-eaa41480-9b76-11eb-87cb-36d854584044.png)

In this case, you should enter other Sitecore Identity Server URI and/or credentials to repeat the action, for example, as follows:

![Credentials](https://user-images.githubusercontent.com/20965100/114354661-335bcd80-9b77-11eb-8aff-ff8d7246ab74.png)