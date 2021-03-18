## python3 clients

python3 clients are now fully supported ... []

## StatesMonitoringAgent -> StatesAccountingAgent

The agent `WorkloadManagement/StatesMonitoringAgent` has been removed.

## Removed SystemLogging

Following PR https://github.com/DIRACGrid/DIRAC/pull/4303, the following services and agents have been removed:

- service `Framework/SystemLogging`
- service `Framework/SystemLoggingReport`
- agent `Framework/ErrorMessageMonitor`
- agent `Framework/SystemLoggingDBCleaner`
- agent `Framework/TopErrorMessageReporter`

And the SystemLogging DB can be removed: `DROP DATABASE SystemLoggingDB`

Users are encouraged to use the ES stack for logs aggregation like described in dirac.readthedocs.io/en/latest/AdministratorGuide/ServerInstallations/centralizedLogging.html