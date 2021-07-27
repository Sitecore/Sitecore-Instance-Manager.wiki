[← Troubleshooting](Troubleshooting)

# Known Issue - SQL Server 2012 or 2014 default user account is not supported

Unlike previous versions SQL Server 2012 and later by default uses virtual user account called `NT SERVICE\MSSQLSERVER` which is not supported by .NET and therefore by SIM. 

## Solution

It is recommended to change user account to NETWORK SERVICE according to the [MSDN article](http://technet.microsoft.com/en-us/library/ms345578.aspx). After changing the user account you need to click the Grant button again.

![network service](https://cloud.githubusercontent.com/assets/2854666/19254639/ff310abe-8f98-11e6-9903-73a0fcfbd743.jpg)

Also check [this solution](http://stackoverflow.com/questions/23533060/sitecore-sim-installation-permission-error/23625765#answer-38549587) from stackoverflow.