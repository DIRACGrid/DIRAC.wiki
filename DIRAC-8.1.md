## General

The concept of "Setup" is in the process of disappearing. The concept (which is explained in https://dirac.readthedocs.io/en/latest/AdministratorGuide/Introduction/diraccomponents.html) has a long history and effectively enabled the possibility to use one single machine as a server for multiple setups/installations (e.g. production and testing setups on the same node). This possibility is recognized now as being not useful. Therefore, this functionality is being removed. 

## Core/Framework

* 1024-bit proxies no longer work. ProxyDB should be cleared of 1024 bit proxies before updating to minimise the problems.

* PR https://github.com/DIRACGrid/DIRAC/pull/6466 removes environment variable DIRAC_USE_JSON_DECODE and flips the default of DIRAC_USE_JSON_ENCODE. Most probably nothing has to be done, unless you've overwritten these values in the past.

* PR https://github.com/DIRACGrid/DIRAC/pull/6561 effectively makes centralized logging obligatory by swapping the default of the EnableSecurityLogging flag. Make sure to follow instruction in []

* PR https://github.com/DIRACGrid/DIRAC/pull/6600 simplifies InstalledComponentDB. Apply the following:

```sql
use InstalledComponentsDB
ALTER TABLE `HostLogging` DROP COLUMN `Setup`;
```

* PR https://github.com/DIRACGrid/DIRAC/pull/6605 removes Framework/CAUpdateAgent. So, remove it using the `dirac-admin-sysadmin-cli` if you have it installed

## Accounting

PR https://github.com/DIRACGrid/DIRAC/pull/6565/ makes several simplifications to the Accounting system, and removes the concept of "Setup". This concept has always been reflected in the MySQL database table names, which need to be updated. In order to do so:

1. Stop inserting of records, e.g. by stopping the Accounting/DataStore service(s)
2. You will have several tables for which the name has to be altered. The following selection will print out the SQL command that you will need to issue to have things done (beware to replace "DIRAC-Certification" with the name of your setup).

```sql
SET group_concat_max_len=5000;SELECT group_concat(v.name separator '; ')
 FROM (
     SELECT concat('RENAME TABLE `', t.table_name, '` TO `', replace(t.table_name, '_DIRAC-Certification_', '_'), '`') name
     FROM information_schema.tables t
     WHERE table_name like '%_DIRAC-Certification_%'
 ) v;
```
(you might need to run the above more than once).

And then:
```sql
DELETE FROM `ac_catalog_Types` where name LIKE 'DIRAC-Certification%'
```
(again, replace `'DIRAC-Certification%'` with the name of your setup).



3. Restart the DataStore service(s)

## Transformations

With the changes to the permission enforcement for the Transformation one has to make sure that the Hosts running TransformationSystem Agents have the ProductionManagement property.
The same is true for a shifterProxy and groups that are used for Transformations

## Remove of DIRACSetup and OwnerDN in WMS and Transformations

Following changes in PRs https://github.com/DIRACGrid/DIRAC/pull/6164, https://github.com/DIRACGrid/DIRAC/pull/6566, https://github.com/DIRACGrid/DIRAC/pull/7157, https://github.com/DIRACGrid/DIRAC/pull/7124:

1. Stop job submission, e.g. by stopping the JobManager service(s)
2. Stop pilots submission, e.g. by stopping the SiteDirector agent(s)
3. Stop transformations submission, e.g. by stopping the TransformationManager service(s)
4. Alter the following tables:

```sql
use JobDB;
ALTER TABLE `Jobs` DROP COLUMN `DIRACSetup`;
ALTER TABLE `Jobs` DROP COLUMN `OwnerDN`;
use PilotAgentsDB;
ALTER TABLE `PilotAgents` DROP COLUMN `GridRequirements`;
ALTER TABLE `PilotAgents` DROP COLUMN `OwnerDN`;
ALTER TABLE `PilotAgents` DROP COLUMN `ParentID`;
use SandboxMetadataDB;
ALTER TABLE `sb_EntityMapping` DROP COLUMN `EntitySetup`;
ALTER TABLE `sb_Owners` DROP COLUMN `OwnerDN`;
use TaskQueueDB;
ALTER TABLE `tq_TaskQueues` DROP COLUMN `Setup`;
ALTER TABLE `tq_TaskQueues` ADD COLUMN `Owner` VARCHAR(255) NOT NULL;
ALTER TABLE `tq_TaskQueues` MODIFY COLUMN `OwnerDN` VARCHAR(255);
use TransformationDB;
ALTER TABLE `Transformations` ADD COLUMN `Author` VARCHAR(255) NOT NULL;
ALTER TABLE `Transformations` MODIFY COLUMN `AuthorDN` VARCHAR(255) DEFAULT NULL;
```

5. Save the following script in a (whatever, e.g. in `/opt/dirac`) directory of a DIRAC server machine:

```python
from DIRAC.Core.Base.Script import parseCommandLine
parseCommandLine()

from DIRAC.ConfigurationSystem.Client.Helpers.Registry import getUsernameForDN
from DIRAC.TransformationSystem.DB.TransformationDB import TransformationDB
from DIRAC.WorkloadManagementSystem.DB.TaskQueueDB import TaskQueueDB

tqDB = TaskQueueDB()
tsDB = TransformationDB()

dnToOwner = {}

# queries

# TaskQueues
res = tqDB._query("SELECT DISTINCT OwnerDN from `tq_TaskQueues`")
if not res["OK"]:
    print(f"ERROR -- {res['Message']}")
    exit(1)

tqOwnerDNs = []
if not res["Value"]:
    print("Nothing to update in tq_TaskQueues")
else:
    tqOwnerDNs = [t[0] for t in res["Value"]]

# Transformations
res = tsDB._query("SELECT DISTINCT AuthorDN from `Transformations`")
if not res["OK"]:
    print(f"ERROR -- {res['Message']}")
    exit(1)

tsOwnerDNs = []
if not res["Value"]:
    print("Nothing to update in Transformations")
else:
    tsOwnerDNs = [t[0] for t in res["Value"]]

# get the owners
for ownerDN in set(tqOwnerDNs).union(tsOwnerDNs):
    res = getUsernameForDN(ownerDN)
    if not res["OK"]:
        print(f"ERROR -- {res['Message']}")
        if res["Message"].startswith("No username found for dn"):
            owner = "unknown"
        else:
            exit(1)
    else:
        owner = res["Value"]
    dnToOwner[ownerDN] = owner

# updates
for ownerDN, owner in dnToOwner.items():
    # TaskQueues
    query = f"UPDATE `tq_TaskQueues` SET Owner = '{owner}' WHERE OwnerDN = '{ownerDN}'"
    res = tqDB._query(query)
    if not res["OK"]:
        print(f"ERROR -- {res['Message']}")
        exit(1)
    # Transformations
    query = f"UPDATE `Transformations` SET Author = '{owner}' WHERE AuthorDN = '{ownerDN}'"
    res = tsDB._query(query)
    if not res["OK"]:
        print(f"ERROR -- {res['Message']}")
        exit(1)
    # PilotAgents

print("Done!")

```

Then run with `python script_name.py -o /DIRAC/Security/UseServerCertificate=yes`

5. Restart the JobManager service(s)
6. Restart the TransformationManager service(s)

And also (this table should be empty by now):
```sql
use TaskQueueDB;
DROP TABLE `tq_TQToSubmitPools`
```

### Make TaskQueueDB VO-aware

TODO from https://github.com/DIRACGrid/DIRAC/pull/7190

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


### Enable remote pilot logging

PR https://github.com/DIRACGrid/DIRAC/pull/6208 introduces a possibility to store pilot log files to remote storage. It is foreseen to use a plugin for this purpose. The PR contains a `FileCacheLoggingPlugin` which sends the logs to a SE.

* Install `WorkloadManagement/TornadoPilotLoggingHandler` service
* Install `WorkloadManagement/PilotLoggingAgent` agent

Configuration:
Configuration is done in a VO by VO basis, in a VO-specific Pilot section in `Operations`. `Defaults` section can be used as usual to set up initial settings for all VOs.  
* Enable remote login in the Pilot section of a VO: `RemoteLogging = True`
* Set the service URL: `RemoteLoggerURL = https://dirac.host.name:8444/WorkloadManagement/TornadoPilotLogging`
* Set the upload SE, e.g.: `UploadSE = UKI-LT2-IC-HEP-disk`
* Uploading is done by a Shifter called `DataManager`, so a shifter of this name should be defined in a shifter section of the VO
* Set the upload path a VO can write to, e.g.: `UploadPath = /gridpp/pilotlogs`

The `TornadoPilotLoggingHandler` service requires a plugin name to be specified under `Services/TornadoPilotLogging`:
*  `LoggingPlugin = FileCacheLoggingPlugin`

## ProductionsManagement

### DB changes

Following changes in PR https://github.com/DIRACGrid/DIRAC/pull/7162

1. Stop submission of productions, e.g. by stopping the ProductionManager service(s)
2. Alter the following table:
```sql
use ProductionDB;
ALTER TABLE `Productions` ADD COLUMN `Author` VARCHAR(255) NOT NULL;
ALTER TABLE `Productions` MODIFY COLUMN `AuthorDN` VARCHAR(255) DEFAULT NULL;
```
3. Restart the ProductionManager service(s)

## RMS

### DB changes


Following changes in PR https://github.com/DIRACGrid/DIRAC/pull/6419 and https://github.com/DIRACGrid/DIRAC/pull/6653

1. Stop submission of requests, e.g. by stopping the ReqManager service(s)
2. Alter the following table:
```sql
use ReqDB;
ALTER TABLE `Request` DROP COLUMN `DIRACSetup`;
ALTER TABLE `Request` ADD COLUMN `Owner` VARCHAR(255);
```
3. Restart the ReqManager service(s)


