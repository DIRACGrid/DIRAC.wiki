## General

The concept of "Setup" is in the process of disappearing. The concept (which is explained in https://dirac.readthedocs.io/en/latest/AdministratorGuide/Introduction/diraccomponents.html) has a long history and effectively enabled the possibility to use one single machine as a server for multiple setups/installations (e.g. production and testing setups on the same node). This possibility is recognized now as being not useful. Therefore, this functionality is being removed. 

### DISET -> JSON encoding

In `v9`, the default encoding is `JSON`, which has been in preparation for long. You may end up having issues in particular if you have dictionaries indexed by integers, which are converted into strings. To help you test your extensions, `DIRAC_DEBUG_DENCODE_CALLSTACK` will print out any such situation. Note that this already works in `v8`

## Core/Framework

* 1024-bit proxies no longer work. ProxyDB should be cleared of 1024 bit proxies before updating to minimise the problems.

* PR https://github.com/DIRACGrid/DIRAC/pull/6466 removes environment variable DIRAC_USE_JSON_DECODE and flips the default of DIRAC_USE_JSON_ENCODE. Most probably nothing has to be done, unless you've overwritten these values in the past.

* PR https://github.com/DIRACGrid/DIRAC/pull/6561 effectively makes centralized logging obligatory by swapping the default of the EnableSecurityLogging flag. Make sure to follow [instructions](https://dirac.readthedocs.io/en/latest/AdministratorGuide/ServerInstallations/centralizedLogging.html#logstash-and-elk-configurations)

* PR https://github.com/DIRACGrid/DIRAC/pull/6600 simplifies InstalledComponentDB. Apply the following:

```sql
use InstalledComponentsDB
ALTER TABLE `HostLogging` DROP COLUMN `Setup`;
```

* PR https://github.com/DIRACGrid/DIRAC/pull/6605 removes Framework/CAUpdateAgent. So, remove it using the `dirac-admin-sysadmin-cli` if you have it installed

* PR https://github.com/DIRACGrid/DIRAC/pull/7442 removes the NotificationDB. Very likely you never used its tables, but please check if you have something stored in it. Then:

```sql
DROP DATABASE NotificationDB;
```

## Configuration

PR https://github.com/DIRACGrid/DIRAC/pull/7671 removes the concepts of Setup and System instances. The code of the components is updated not to use it any more. However, the Configuration should be also updated in order to drop unnecessary information and simplify the schema of the Systems section. The update of the configuration is performed with the [convert_nosetup.py](https://gist.github.com/atsareg/080682ed97f329e65c2458e99eca89e5) script. After the upgrade of the DIRAC installation to 9.0, run this script with the dirac_admin privileges and restart all the services.   

Other script to remove the `Setup` from `Operations`: https://github.com/DIRACGrid/DIRAC/pull/7218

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

## Monitoring

Install the new Monitoring/WebApp service. Usual `dirac-admin-cli` procedure

## Remove of DIRACSetup and OwnerDN in WMS and Transformations, plus several other simplifications and changes

Following changes in PRs including:
- https://github.com/DIRACGrid/DIRAC/pull/6164
- https://github.com/DIRACGrid/DIRAC/pull/6566
- https://github.com/DIRACGrid/DIRAC/pull/7157
- https://github.com/DIRACGrid/DIRAC/pull/7124
- https://github.com/DIRACGrid/DIRAC/pull/7110

1. Stop pilots submission, e.g. by stopping the SiteDirector agent(s)
2. Stop job and PilotManager registration and jobs matching, e.g. by stopping the JobManager, PilotManager, Matcher service(s)
3. Stop transformations submission, e.g. by stopping the TransformationManager service(s)
4. Alter the following tables:

```sql
GRANT CREATE TEMPORARY TABLES ON *.* TO 'Dirac'@'%';
use JobDB;
ALTER TABLE `Jobs` ADD COLUMN `VO` VARCHAR(64);
DROP TABLE IF EXISTS `JobsHistorySummary`;
CREATE TABLE `JobsHistorySummary` (
  `ID` INT AUTO_INCREMENT PRIMARY KEY,
  `Status` VARCHAR(32),
  `Site` VARCHAR(100),
  `Owner` VARCHAR(32),
  `OwnerGroup` VARCHAR(128),
  `VO` VARCHAR(64),
  `JobGroup` VARCHAR(32),
  `JobType` VARCHAR(32),
  `ApplicationStatus` VARCHAR(255),
  `MinorStatus` VARCHAR(128),
  `JobCount` INT,
  RescheduleSum INT,
  UNIQUE KEY uq_summary (
    `Status`,
    `Site`,
    `Owner`,
    `OwnerGroup`(32),
    `VO`,
    `JobGroup`,
    `JobType`,
    `ApplicationStatus`(128),
    `MinorStatus`
  )
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

use PilotAgentsDB;
CREATE TABLE `PilotsHistorySummary` (
  `GridSite` VARCHAR(128),
  `ComputingElement` VARCHAR(128),
  `GridType` VARCHAR(128),
  `Status` VARCHAR(32),
  `VO` VARCHAR(64),
  `PilotCount` INT,
  PRIMARY KEY (`GridSite`,`ComputingElement`,`GridType`,`Status`, `VO`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

use TaskQueueDB;
ALTER TABLE `tq_TaskQueues` ADD COLUMN `Owner` VARCHAR(255) NOT NULL;
ALTER TABLE `tq_TaskQueues` ADD COLUMN VO VARCHAR(64);

use SandboxMetadataDB;
ALTER TABLE `sb_Owners` ADD COLUMN `VO` VARCHAR(64);

use TransformationDB;
ALTER TABLE `Transformations` ADD COLUMN `Author` VARCHAR(255) NOT NULL;
ALTER TABLE `Transformations` MODIFY COLUMN `AuthorDN` VARCHAR(255) DEFAULT NULL;
```

5. Save the following [script](https://gist.github.com/fstagni/5d1d52f7185fc0d2adfb197a5c921b2a) in a (whatever, e.g. in `/opt/dirac`) directory of a DIRAC server machine:

Then run it with `python script_name.py -o /DIRAC/Security/UseServerCertificate=yes`

5. Restart the JobManager, PilotManager and Matcher service(s) 
6. Restart the TransformationManager service(s)
7. Restart the SiteDirector(s)

7. Further DB changes can take place now:
```sql
use JobDB;
ALTER TABLE `Jobs` DROP COLUMN `DIRACSetup`;
ALTER TABLE `Jobs` DROP COLUMN `OwnerDN`;
ALTER TABLE `Jobs` DROP COLUMN `JobSplitType`;
ALTER TABLE `Jobs` DROP COLUMN `MasterJobID`;
ALTER TABLE `Jobs` DROP COLUMN `ApplicationNumStatus`;
ALTER TABLE `Jobs` DROP COLUMN `SystemPriority`;
ALTER TABLE `Jobs` DROP COLUMN `DeletedFlag`;
ALTER TABLE `Jobs` DROP COLUMN `KilledFlag`;
ALTER TABLE `Jobs` DROP COLUMN `FailedFlag`;
ALTER TABLE `Jobs` DROP COLUMN `ISandboxReadyFlag`;
ALTER TABLE `Jobs` DROP COLUMN `OSandboxReadyFlag`;
ALTER TABLE `Jobs` DROP COLUMN `RetrievedFlag`;
DROP TABLE `SiteMask`
DROP TABLE `SiteMaskLogging`
use PilotAgentsDB;
ALTER TABLE `PilotAgents` DROP COLUMN `GridRequirements`;
ALTER TABLE `PilotAgents` DROP COLUMN `OwnerDN`;
ALTER TABLE `PilotAgents` DROP COLUMN `ParentID`;
ALTER TABLE `PilotAgents` DROP COLUMN `TaskQueueID`;
ALTER TABLE `PilotAgents` DROP COLUMN `OwnerGroup`;
ALTER TABLE `PilotAgents` DROP COLUMN `Broker`;
ALTER TABLE `PilotAgents` DROP COLUMN `OutputReady`;
use TaskQueueDB;
ALTER TABLE `tq_TaskQueues` DROP COLUMN `Setup`;
ALTER TABLE `tq_TaskQueues` DROP COLUMN `OwnerDN`;
DROP TABLE `tq_TQToSubmitPools`;
use SandboxMetadataDB;
ALTER TABLE `sb_EntityMapping` DROP COLUMN `EntitySetup`;
ALTER TABLE `sb_Owners` DROP COLUMN `OwnerDN`;
use ProxyDB;
DROP TABLE ProxyDB_Proxies;
DROP TABLE ProxyDB_Tokens;
```

## Workload Management System

### SandboxStore

PR https://github.com/DIRACGrid/DIRAC/pull/7439 removes the possibility to use external StorageElements as SandboxStore. Most probably you have nothing to do.

### Pilot

You can add the command `RegisterPilot` in the list of commands run by the Pilot (this is already the default, and it only applies if you were previously running with a non-default list of commands)

## Transformations

With the changes to the permission enforcement for the Transformation one has to make sure that the Hosts running TransformationSystem Agents have the ProductionManagement property.
The same is true for a shifterProxy and groups that are used for Transformations

### Added index

Following https://github.com/DIRACGrid/DIRAC/issues/7335

```sql
ALTER TABLE `Transformations` ADD INDEX `status_index` (`Status`), ADD INDEX `type_index` (`Type`), ALGORITHM=INPLACE;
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

### Remove OptimizerModule

PR https://github.com/DIRACGrid/DIRAC/pull/7710 removes the old OptimizerModule. Chances are you have nothing to do, but in case your extension use it, move its corresponding optimizers to the Executor framework.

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

## RSS

Following changes in PR https://github.com/DIRACGrid/DIRAC/pull/7762, RSS is now mandatory. If RSS is not yet active for you, **BEFORE** installing Dirac v9, you need to activate it by following instructions at https://dirac.readthedocs.io/en/latest/AdministratorGuide/Systems/ResourceStatus/install.html


## Resources

`ARC` and `ARC6` have been removed and should be replaced with `AREX`.
1. From a DIRAC client, execute the following command to get the port used by the CE to provide the AREX interface:

```bash
$ arcinfo -c <ce name>
Computing service: arc (production)
  Information endpoint: ldap://<ce name>:2135/Mds-Vo-Name=local,o=grid (org.nordugrid.ldapng)
  Information endpoint: ldap://<ce name>:2135/o=glue (org.nordugrid.ldapglue2)
  Information endpoint: https://<ce name>:443/arex (org.nordugrid.arcrest) <------------ get the port used here
  Information endpoint: https://<ce name>:443/arex (org.ogf.glue.emies.resourceinfo)
  Submission endpoint: https://<ce name>:443/arex (status: ok, interface: org.nordugrid.arcrest)
  Submission endpoint: https://<ce name>:443/arex (status: ok, interface: org.ogf.glue.emies.activitycreation)
  Submission endpoint: gsiftp://<ce name>:2811/jobs (status: ok, interface: org.nordugrid.gridftpjob)
```

2. Simply replace `CEType=ARC` or `ARC6` with `CEType=AREX` in the configuration
3. If the port is not `443` (the default one), then you also need to add the following option to your configuration:

```bash
Port = <AREX port>
```


### StorageManagement

Not related to v9, but to the update to MySQL 8.4 (from https://github.com/DIRACGrid/DIRAC/pull/8039):

```
USE StorageManagementDB;
ALTER TABLE Tasks DROP PRIMARY KEY, ADD PRIMARY KEY (`TaskID`);
ALTER TABLE CacheReplicas DROP PRIMARY KEY, ADD PRIMARY KEY (`ReplicaID`);
```

# DiracX


[ref1](https://github.com/DIRACGrid/diracx/issues/331)


Generate a [Legacy Exchange key](https://diracx.diracgrid.org/en/latest/admin/how-to/rotate-a-secret/#legacy-exchange-secret) and write the API key as `DiracX/LegacyExchangeApiKey`


Create a new root section in your CS
```
DiracX
{
    DisabledVOs = <vo1>, <vo2>
    LegacyExchangeApiKey = blablabla
}
```
