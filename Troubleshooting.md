[← Documentation](Documentation)

# Troubleshooting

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