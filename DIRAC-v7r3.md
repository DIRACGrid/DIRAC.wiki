## Python3

### Python 3 based **client** installations

Python3 DIRAC clients are now fully supported, and they should be considered the default way of installing DIRAC clients (see [instructions](https://dirac.readthedocs.io/en/latest/UserGuide/GettingStarted/InstallingClient/index.html)).

SiteDirectors are now [by default](https://dirac.readthedocs.io/en/latest/AdministratorGuide/Systems/WorkloadManagement/Pilots/index.html?highlight=Python3%20pilots#python3-and-pilots) installing python3 clients.

### Python 3 based **server** installations

Python3 servers have been extensively tested. The suggestion is that DIRAC servers should be moved, one at a time, from python2 to python3, while running DIRAC 7.3 (v7r3)

TODO(cburr): This needs to be finished but I'll add notes to make sure they don't get forgotten


### bashrc

Server `bashrc` files should be updated to be compatible with both the Python 2 and Python 3 based installations.
TODO: Explain how

After this change is made the system administrator tools can be used to update a host to either a Python 2 or Python 3 based installation. TODO: Explain how

### WebApp

After updating add the `/WebApp/StaticResourceLinkDir` option to the `dirac.cfg` so Python 3 based webapps can be installed.

## VMDIRAC merged into DIRAC

The VMDIRAC extension (https://github.com/DIRACGrid/VMDIRAC) has been merged into DIRAC (and its web page, into WebAppDIRAC): https://dirac.readthedocs.io/en/latest/AdministratorGuide/Systems/WorkloadManagement/VMDIRAC.html

If you have been using before VMDIRAC, you should at a minimum update the DIRAC configuration to take into account that the VMDIRAC extension is not anymore needed.

## Framework

### Removed SystemLogging

Following [this PR](https://github.com/DIRACGrid/DIRAC/pull/4303), the following services and agents have been removed:

- service `Framework/SystemLogging`
- service `Framework/SystemLoggingReport`
- agent `Framework/ErrorMessageMonitor`
- agent `Framework/SystemLoggingDBCleaner`
- agent `Framework/TopErrorMessageReporter`

And the SystemLogging DB can be removed: `DROP DATABASE SystemLoggingDB`

Users are encouraged to use the ES stack for logs aggregation like described in this [documentation](dirac.readthedocs.io/en/latest/AdministratorGuide/ServerInstallations/centralizedLogging.html)

### Database changes

Extend `Extension` column in `InstalledComponentsDB` to be `String(512)`

### PathFinder

Note that the PathFinder methods API has been modified as follows. The main change in API is that the system name and component name are no longer transmitted by tuple, instead the second argument you can insert the name of the component:
```
PathFinder.getComponentSection('Framework/ProxyManager')
```
OR
```
PathFinder.getComponentSection('Framework', 'ProxyManager')
```

| method name 	| before 	| now 	|
|---	|---	|---	|
| divideFullName 	| entityName 	| entityName,<br>componentName=None 	|
| getComponentSection 	| componentName,<br>componentTuple=False,<br>setup=False,<br>componentCategory="Services" 	| system,<br>component=False,<br>setup=False,<br>componentCategory="Services" 	|
| getSystemSection 	| serviceName,<br>serviceTuple=False,<br>instance=False,<br>setup=False 	| system,<br>instance=False,<br>setup=False 	|
| getSystemInstance 	| systemName,<br>setup=False 	| system,<br>setup=False 	|
| getServiceSection 	| serviceName,<br>serviceTuple=False,<br>setup=False 	| system,<br>serviceName=False,<br>setup=False 	|
| getExecutorSection 	| executorName,<br>executorTuple=False,<br>setup=False 	| system,<br>executorName=None,<br>component=False,<br>setup=False 	|
| getAgentSection 	| serviceName,<br>serviceTuple=False,<br>setup=False 	| system,<br>agentName=None,<br>component=False,<br>setup=False 	|
| getDatabaseSection 	| dbName,<br>dbTuple=False,<br>setup=False 	| system,<br>dbName=False,<br>setup=False 	|
| getSystemURLSection 	| serviceName,<br>serviceTuple=False,<br>setup=False 	| system,<br>setup=False 	|
| getServiceURL 	| serviceName,<br>serviceTuple=False,<br>setup=False 	| system,<br>service=None,<br>setup=False 	|
| getServiceFailoverURL 	| serviceName,<br>serviceTuple=False,<br>setup=False 	| system,<br>service=None,<br>setup=False 	|
| getGatewayURLs 	| serviceName="" 	| system="",<br>service=None 	|


## WorkloadManagementSystem

### StatesMonitoringAgent -> StatesAccountingAgent

The agent `WorkloadManagement/StatesMonitoringAgent` has been removed (follow-up of this [change in v7r2](https://github.com/DIRACGrid/DIRAC/wiki/DIRAC-v7r2#statesmonitoringagent---statesaccountingagent))


### New agent TaskQueuesAgent

The agent `WorkloadManagement/TaskQueuesAgent` has to be installed (following this [PR](https://github.com/DIRACGrid/DIRAC/pull/5214))


### 3 new HTTPs based services

[This PR](https://github.com/DIRACGrid/DIRAC/pull/5214) introduced 3 new, optional HTTPs services: `JobManager, JobMonitor, JobStateUpdate`. Do consider use them.
