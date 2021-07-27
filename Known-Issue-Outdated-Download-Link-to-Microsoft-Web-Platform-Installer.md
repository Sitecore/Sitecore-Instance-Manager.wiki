[← Troubleshooting](Troubleshooting)

# Known Issue - Outdated download link to Microsoft Web Platform Installer

The following known issue may occur when installing Sitecore 9.1.0 rev. 001564 - Sitecore 10.1.0 rev. 005207:

[https://sitecore.service-now.com/kb?id=kb_article_view&sysparm_article=KB1000626](https://sitecore.service-now.com/kb?id=kb_article_view&sysparm_article=KB1000626)

## Solution

Update the 'Prerequisites.json' file in the installation package located under SIM local repository in the following way:
1. Find the 'WebPlatformDownload' section.

Replace the existing download URL in the 'DefaultValue' line:

        "WebPlatformDownload": {
            "Type": "String",
            "Description": "Download location of Microsoft Web Platform Installer 5.0",
            "DefaultValue": "https://download.microsoft.com/download/C/F/F/CFF3A0B8-99D4-41A2-AE1A-496C08BEB904/WebPlatformInstaller_amd64_en-US.msi"
        }

with the following URL:

        "WebPlatformDownload": {
            "Type": "String",
            "Description": "Download location of Microsoft Web Platform Installer 5.0",
            "DefaultValue": "https://go.microsoft.com/fwlink/?LinkId=287166"
        }

2. Save the changes.

3. Start installation again and select 'Yes' when the dialog box about overwriting existing path of unpacked installation package occurs.