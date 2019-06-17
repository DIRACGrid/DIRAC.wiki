WebApp 4.0
----------

??


Configuration
-------------

The section /Registry/VOMS is never looked up, it can be removed. All your configuration should already be moved (duplicated, probably) inside /Registry/VO.

**VOMS2CSAgent**: mailFrom option is invalid, use MailFrom instead.

WorkloadManagement
------------------

There's a new service to deploy: PilotManager. Just install it using 
> dirac-admin-sysadmin-cli

and

> install service WorkloadManager/PilotManager
