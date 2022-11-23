
## Core/Framework

* 1024-bit proxies no longer work. ProxyDB should be cleared of 1024 bit proxies before updating to minimise the problems.

* PR https://github.com/DIRACGrid/DIRAC/pull/6466 removes environment variable DIRAC_USE_JSON_DECODE and flips the default of DIRAC_USE_JSON_ENCODE. Most probably nothing has to be done, unless you've overwritten these values in the past.

* PR https://github.com/DIRACGrid/DIRAC/pull/6561 effectively makes centralized logging obligatory by swapping the default of the EnableSecurityLogging flag. Make sure to follow instruction in []

## WMS

### Remove of DIRACSetup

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

### Remove VMDIRAC

VMDIRAC has been removed from the release.

1. Stop agent(s) WorkloadManagement/CloudDirector and service(s) WorkloadManagement/VirtualMachineManager, either directly from the machine where they are running:
```
runsvctrl d /opt/dirac/startup/WorkloadManagement_CloudDirector
runsvctrl d /opt/dirac/startup/WorkloadManagement_WorkloadManagement
```
or better using the `dirac-admin-sysadmin-cli` CLI.


2. Remove VirtualMachineDB
```sql
DROP DATABASE VirtualMachineDB;
```

3. uninstall VirtualMachineManager and CloudDirector. Use the `dirac-admin-sysadmin-cli` CLI.
4. remove any credentials you might have used from the server


## RMS

### Remove of DIRACSetup


Following changes in PR https://github.com/DIRACGrid/DIRAC/pull/6419

1. Stop submission of requests, e.g. by stopping the ReqManager service(s)
2. Alter the following table:
```sql
use ReqDB;
ALTER TABLE `Requests` DROP COLUMN `DIRACSetup`;
```
3. Restart the ReqManager service(s)