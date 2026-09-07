DIRAC v9.1
===

DIRAC v9.1 main features include:
- complete removal  support for python2 pilot
- possibility to specify a global index prefix for OpenSearch indices
- added DiracTime utility
- RSS simplifications
- security and performance improvements


Migration from v9.0 to v9.1
===

**Note** Always upgrade from the last release of v9.0.X to the last release of v9.1.X

## Database changes

from #8473:
```sql
USE ResourceManagementDB; DROP TABLE AccountingCache;
```

from #8642 and #8643, #8446:

```sql
USE JobDB; ALTER TABLE `Jobs` ADD INDEX `JobName` (`JobName`), ALGORITHM=INPLACE, LOCK=NONE;
USE PilotAgentsDB; ALTER Table `PilotAgents` ADD INDEX `idx_dest_queue_status` (`DestinationSite`,`Queue`,`Status`), ALGORITHM=INPLACE, LOCK=NONE;
ALTER TABLE tq_TQToBannedSites ADD PRIMARY KEY (TQId, Value), DROP INDEX TaskIndex;
ALTER TABLE tq_TQToGridCEs ADD PRIMARY KEY (TQId, Value), DROP INDEX TaskIndex;
ALTER TABLE tq_TQToGridMiddlewares ADD PRIMARY KEY (TQId, Value), DROP INDEX TaskIndex;
ALTER TABLE tq_TQToJobTypes ADD PRIMARY KEY (TQId, Value), DROP INDEX TaskIndex;
ALTER TABLE tq_TQToPlatforms ADD PRIMARY KEY (TQId, Value), DROP INDEX TaskIndex;
ALTER TABLE tq_TQToSites ADD PRIMARY KEY (TQId, Value), DROP INDEX TaskIndex;
ALTER TABLE tq_TQToTags ADD PRIMARY KEY (TQId, Value), DROP INDEX TaskIndex;
USE ResourceStatusDB; DROP TABLE `NodeHistory`; DROP TABLE `NodeLog`; DROP TABLE `NodeStatus`;
```

from #8714:

```sql
CREATE INDEX idx_request_status_notbefore_lastupdate ON Request (Status, NotBefore, LastUpdate) ALGORITHM=INPLACE LOCK=NONE;
```

## CS changes

- Remove CS entry `/Operations/<>/ResourceStatus/StatusTypes`



# Specific notes on DIRAC v9

Time management within allocations has been fixed ([a83fa25](https://github.com/DIRACGrid/DIRAC/commit/a83fa25d4a21c90a3811fce5425bd508034bfc58)). Please double check your `CPUTime` values in your JDLs (expressed in DB12.seconds) as well as in your CEs configuration (expressed in minutes) as you might get payloads running out of time if they are not correct.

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

