**[In preparation]**
***


**ResourceStatusSystem**
========================

The CacheFeederAgent should be restarted first, and this will populate correctly the DBs. (should I stop the others first?

The SpaceTokenOccupancy policy does not exist anymore: the new policy FreeDiskSpacePolicy replace it, and it's valid for all the StorageElement types (srm, xroot, dips, ...) provided that StorageElement(seName).getOccupancy() returns correct results.


**DataManagementSystem**
========================

New FTS3 system
---------------

A new system (Agent & Service) meant to replace the old one and ann new feature is available. However, both systems cannot co-exist. Please refer to the documentation on how to do the switch over http://dirac.readthedocs.io/en/latest/AdministratorGuide/Systems/DataManagement/fts3.html

**WorkloadManagementSystem**
============================

Pilots Logging service:
=======================

The v6r20 release introduces a new OPTIONAL feature: the pilots logging service. The pilots logging service is very well documented in the official DIRAC documentation, so please refer to that. Operationally, if you want to enable it, you will need an MQ system like RabbitMQ, and to do the following steps:

Define the new DB PilotsLoggingDB:
----------------------------------
The new DB PilotsLoggingDB should be defined, then the tables in the databases should be created by the PilotsLogging service 

Add new service:
----------------
new PilotsLogging service (via sysadmin-cli):
`install service  WorkloadManagement PilotsLogging`


Other changes:
--------------

The PilotRequirements table from PilotAgentsDB can be removed:

`USE PilotAgentsDB;`
`DROP TABLE IF EXISTS PilotRequirements;`

Resources
=========

Computing Elements
------------------

The Singularity Computing Element has been added within 
https://github.com/DIRACGrid/DIRAC/pull/3476
