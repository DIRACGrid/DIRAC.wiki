DIRAC v9.1
===

DIRAC v9.1 main features include:
- complete removal  support for python2 pilot
- possibility to specify a global index prefix for OpenSearch indices
- added DiracTime utility
- RSS simplifications
- security and performance improvements


[v9.1.1]

CHANGE: (#8473) MySQL -- USE ResourceManagementDB; DROP TABLE AccountingCache;
CHANGE: (#8473) CS -- remove CS entry /Operations/<>/ResourceStatus/StatusTypes

[v9.1.0]

CHANGE: (#8463) USE JobDB; ALTER TABLE `Jobs` ADD INDEX `JobName` (`JobName`), ALGORITHM=INPLACE, LOCK=NONE;
CHANGE: (#8463) USE PilotAgentsDB; ALTER Table `PilotAgents` ADD INDEX `idx_dest_queue_status` (`DestinationSite`,`Queue`,`Status`), ALGORITHM=INPLACE, LOCK=NONE;
CHANGE: (#8462) ALTER TABLE tq_TQToBannedSites ADD PRIMARY KEY (TQId, Value), DROP INDEX TaskIndex;
CHANGE: (#8462) ALTER TABLE tq_TQToGridCEs ADD PRIMARY KEY (TQId, Value), DROP INDEX TaskIndex;
CHANGE: (#8462) ALTER TABLE tq_TQToGridMiddlewares ADD PRIMARY KEY (TQId, Value), DROP INDEX TaskIndex;
CHANGE: (#8462) ALTER TABLE tq_TQToJobTypes ADD PRIMARY KEY (TQId, Value), DROP INDEX TaskIndex;
CHANGE: (#8462) ALTER TABLE tq_TQToPlatforms ADD PRIMARY KEY (TQId, Value), DROP INDEX TaskIndex;
CHANGE: (#8462) ALTER TABLE tq_TQToSites ADD PRIMARY KEY (TQId, Value), DROP INDEX TaskIndex;
CHANGE: (#8462) ALTER TABLE tq_TQToTags ADD PRIMARY KEY (TQId, Value), DROP INDEX TaskIndex;
CHANGE: (#8446) USE ResourceStatusDB; DROP TABLE `NodeHistory`; DROP TABLE `NodeLog`; DROP TABLE `NodeStatus`;



# Specific notes on DIRAC v9

Time management within allocations has been fixed ([a83fa25](https://github.com/DIRACGrid/DIRAC/commit/a83fa25d4a21c90a3811fce5425bd508034bfc58)). Please double check your `CPUTime` values in your JDLs (expressed in DB12.seconds) as well as in your CEs configuration (expressed in minutes) as you might get payloads running out of time if they are not correct.

Migration from v9.0 to v9.1
===
### skeleton document for migration

What follows is a skeleton of migration. We suggest to copy/paste/edit what is below, adapting it to your installation. It contains few sections, starting from "PRE".

## PRE
### Things that have to be done in v9.0, before you even start considering a migration
- [ ] Update to the latest v9.0.X release

## the day before the update
- [ ] 

# RMS

Following #8714 a new index needs to be added to the `RequestDB`

```sql
CREATE INDEX idx_request_status_notbefore_lastupdate ON Request (Status, NotBefore, LastUpdate) ALGORITHM=INPLACE LOCK=NONE;
```

