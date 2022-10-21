### TODO

1024-bit proxies no longer work. ProxyDB should be cleared of 1024 bit proxies before updating to minimise the problems.


## WMS

Following changes in PR https://github.com/DIRACGrid/DIRAC/pull/6164 :

1. Stop job submission, e.g. by stopping the JobManager service(s)
2. Alter the following tables:
```sql
use JobDB;
ALTER TABLE `Jobs` DROP COLUMN `DIRACSetup`;
use SandboxMetadataDB;
ALTER TABLE `sb_EntityMapping` DROP COLUMN `EntitySetup`;
use TaskQueueDB;
ALTER TABLE `tq_TaskQueues` DROP COLUMN `Setup`;
```
3. Restart the JobManager service(s)

And also (this table should be empty by now):
```sql
use TaskQueueDB;
DROP TABLE `tq_TQToSubmitPools`
```
## VMDIRAC
VMDIRAC has been removed from the release.

0. Stop CloudDirector and VirtualMachineManager VirtualMachineManager  
`runsvctrl d /opt/dirac/startup/WorkloadManagement_CloudDirectorCert/`  
`runsvctrl e /opt/dirac/startup/WorkloadManagement_CloudDirectorCert/`  

etc.

1. Remove VirtualMachineDB
```sql
DROP DATABASE VirtualMachineDB;
```

2. uninstall VirtualMachineManager and CloudDirector
3. remove any credentials you might have used from the server