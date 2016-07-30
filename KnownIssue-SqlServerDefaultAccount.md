[← Troubleshooting](Troubleshooting)

# Known Issue - SQL Server 2012 default user account is not supported

Unlike previous versions SQL Server 2012 by default uses virtual user account called `NT SERVICE\MSSQLSERVER` which is not supported by SIM. 

## Solution

It is recommended to change user account to NETWORK SERVICE according to the [MSDN article](http://technet.microsoft.com/en-us/library/ms345578.aspx). After changing the user account you need to click the Grant button again.

![Clipboarder.2014.11.17.png](https://bitbucket.org/repo/o5LRpy/images/91449432-Clipboarder.2014.11.17.png)

Also check [this solution](http://stackoverflow.com/questions/23533060/sitecore-sim-installation-permission-error/23625765#answer-38549587) from stackoverflow.