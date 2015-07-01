# DIRAC v6r14 release

The main new features included in the release are:

  * Support for the RFC proxies
  * Interpretation of the VOMS info without external voms-proxy-init command
  * New FileCatalog Security Policy based on rules
  * New implementation of the ARC Computing Element
  * New Transformation plugins 
   

New script dirac-populate-component-db was first introduced with v6r13, but due to few issues, the suggestion was to NOT use it until v6r14 is actually used. It allows to populate the newly introduced monitoring system with all the currently installed components in DIRAC. This script should be used only once, after installing the monitoring service, as it will create duplicate entries in the monitoring system after every use.