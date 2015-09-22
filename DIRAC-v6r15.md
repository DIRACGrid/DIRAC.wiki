# DIRAC v6r15 release

The main new feature in v6r15 release

* New class for handling errors in S_ERROR() return structure
* Changes in the File Catalog client to have all the methods defined locally
* Changes FileCatalog container class for simplifications 
* Updates in the File Catalog: recursive operations, dynamic module loading and others
* Changes in the DIRAC installation tools to allow installation from CVMFS if available
* RSS updates adding the CE availability policies
* Pilot logging subsystem using messaging
* The Module DIRAC.Core.Security.File was renamed DIRAC.Core.Security.ProxyFile

## DMS

Important change: The values for registration and third party protocols have to be moved from Resources to Operation, and new lists are needed :
```
DataManagement/RegistrationProtocols # Comes from Resources/FileCatalogs
DataManagement/ThirdPartyProtocols # Comes from Resources/FileCatalogs
DataManagement/AccessProtocols
DataManagement/WriteProtocols
```

For the extensions, the Resource Helpers getRegistrationProtocols and getThirdPartyProtocols are replaced with methods (same name) in the DMSHelpers class