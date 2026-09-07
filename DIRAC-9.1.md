DIRAC v9.1
===

DIRAC v9.1 is ...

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
- [ ] Install the latest DIRAC v9.0



# RMS

Following #8714 a new index needs to be added to the `RequestDB`

```sql
CREATE INDEX idx_request_status_notbefore_lastupdate ON Request (Status, NotBefore, LastUpdate) ALGORITHM=INPLACE LOCK=NONE;
```

