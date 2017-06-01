[In preparation]

WorkloadManagementSystem
========================

Service:
--------
new PilotsLogging service:
`install service  WorkloadManagement PilotsLogging (via sysadmin-cli)`

DB:
----
The new DB PilotsLoggingDB should be defined, then the tables in the databases should be created by the PilotsLogging service 

The PilotRequirements table from PilotAgentsDB can be removed:

`USE PilotAgentsDB;`
`DROP TABLE IF EXISTS PilotRequirements;`


