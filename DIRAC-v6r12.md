The main point of this version is ... [DFC stuff]

# Changes for the DFC

As visible in https://github.com/DIRACGrid/DIRAC/pull/1983, some fixes and improvements of the DFC requires the tables to be INNODB. It is thus necessary to update your DB so that all the tables use that engine (ALTER TABLE myTable ENGINE = INNODB;)

# Changes for RequestManagementDB
As committed within https://github.com/DIRACGrid/DIRAC/pull/1950 there is a new field in the DowntimeCache table: `'GOCDBServiceType' : 'VARCHAR(32) NOT NULL'`
