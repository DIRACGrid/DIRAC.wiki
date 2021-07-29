## Python3

- **clients**: Python3 clients are now fully supported, and they should be considered the default way of installing DIRAC clients
- **server**: Python3 servers have been extensively tested. The suggestion is that DIRAC servers should be moved, one at a time, from python2 to python3, while running DIRAC 7.3

## StatesMonitoringAgent -> StatesAccountingAgent

The agent `WorkloadManagement/StatesMonitoringAgent` has been removed (follow-up of this [change in v7r2](https://github.com/DIRACGrid/DIRAC/wiki/DIRAC-v7r2#statesmonitoringagent---statesaccountingagent))

## Removed SystemLogging

Following PR https://github.com/DIRACGrid/DIRAC/pull/4303, the following services and agents have been removed:

- service `Framework/SystemLogging`
- service `Framework/SystemLoggingReport`
- agent `Framework/ErrorMessageMonitor`
- agent `Framework/SystemLoggingDBCleaner`
- agent `Framework/TopErrorMessageReporter`

And the SystemLogging DB can be removed: `DROP DATABASE SystemLoggingDB`

Users are encouraged to use the ES stack for logs aggregation like described in dirac.readthedocs.io/en/latest/AdministratorGuide/ServerInstallations/centralizedLogging.html

## Python 3 based server installations

TODO(cburr): This needs to be finished but I'll add notes to make sure they don't get forgotten

### bashrc

Server `bashrc` files should be updated to be compatible with both the Python 2 and Python 3 based installations.
TODO: Explain how

After this change is made the system administrator tools can be used to updated a host to either a Python 2 or Python 3 based installation. TODO: Explain how

### WebApp

After updating add the `/WebApp/StaticResourceLinkDir` option to the `dirac.cfg` so Python 3 based webapps can be installed.

## Database changes

Extend Extension column in InstalledComponentsDB to be String(512)