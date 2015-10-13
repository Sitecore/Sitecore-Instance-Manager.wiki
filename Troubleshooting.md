[← Documentation](Documentation)

# Troubleshooting

Before troubleshooting SIM please make sure that you can install Sitecore using executable installer or manually from zip and make Sitecore boot correctly from the same folder were you (would) ask SIM to install an instance to.

## Installation

* If you see 'permissions are not set' error during installation, please make sure that SQL Server user account you use has full permissions for creating/deleting databases in the specified folder.

## Known issues 

1. [Integrated Security is not supported](KnownIssue-IntegratedSecurity)
1. [HTTPS or IP-based bindings are not supported](KnownIssue-IpBindings)
1. [SQL Server 2012 default user account is not supported](KnownIssue-SqlServerDefaultAccount)
1. Deleting an instance may fail if Sitecore .exe installer was not ever used. Workaround: install [https://bitbucket.org/alienlab/sitecore-instance-manager/downloads/SitecoreCMS.reg](SitecoreCMS.reg)
1. "You probably don't have necessary permissions set. Please try to click 'Grant' button before you proceed" this error may occur if the selected connection string does not have permissions for creating/deleting databases. 

## Typical problems

1. [Installation fails while Attaching databases processor](Troubleshooting-AttachingDatabases)
1. [Refresh failed ... The type initializer for 'SIM.Products.Product' threw an exception.](Troubleshooting-RefreshFailed)
1. [Deleting databases fails on Sitecore 7.5+](Troubleshooting-DeleteMongoFailed)
1. `Retrieving the COM class factory for component with CLSID {2B72133B-3F5B-4602-8952-803546CE3344} failed due to the following error: 80040154 Class not registered` error may occur if IIS is not installed. 