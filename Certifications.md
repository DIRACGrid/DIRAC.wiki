# DIRAC and DiracX "certifications" setup

We maintain a "real life" "certification" setup where allowed team members can interact with the Grid. This allows to exercise and test all aspects of a DIRAC/DiracX setup, including:
- jobs and pilots submission
- transformations submission
- data management operations

The setup is there to allow developers to test pull requests before merging them. This document summarizes how the setup is made, and how to use it.

## Setup

**TLDR**: DIRAC is installed in a el9 machine, DiracX runs on k8, all DBs provided by CERN

#### MySQL (maintaned by CERN [dbod service](https://dbod-user-guide.web.cern.ch) : https://dbod.web.cern.ch/pages/instance/dcertif)
- host: dbod-dcertif.cern.ch:5501
- instance [monitoring](https://monit-grafana.cern.ch/d/lOvHqqiIk/mysql-monitoring?orgId=75&var-instance=dcertif&var-server=dbod-gc007.cern.ch)

#### OpenSearch (maintained by CERN https://monit.docs.cern.ch)
- host: os-dirac-certification.cern.ch/os
- webapp: https://os-dirac-certification.cern.ch/dashboards/app/home#/
- instance [monitoring](https://monit-grafana.cern.ch/d/c3b868f4-99a3-4a0b-98e1-af5c8bd6a291/cluster-metrics?orgId=43&var-datasource=fc720e8f-e24b-484f-b10a-29b3ccaee2c4&var-cluster=dirac-certification1&var-node=All&var-bundle=prod2&var-breaker=All)

#### MQ
- host: 

#### DIRAC deployment
- host: lbcertifdirac70.cern.ch (hosting all DIRAC services, including WebAppDIRAC)
- VOs: 
  - dteam (https://dteam-auth.cern.ch)
  - gridpp (https://iam-preprod.grid.hep.ph.ic.ac.uk/)
  - diracx_admin (for diracx)
- webapp: https://lbcertifdirac70.cern.ch/DIRAC/
- openstack provided: https://openstack.cern.ch/project/e4b4a7e3-fcf5-4734-960e-e03b5f2cfcc6/
- host [monitoring](https://monit-grafana.cern.ch/d/bf5zhkbhdssg0b/host-metrics?orgId=46&var-environment=All&var-hostgroup=volhcb%2Fdirac%2Fdiraccertifmaster&var-hostname=lbcertifdirac70.cern.ch&var-availability_zone=All&var-rp=one_week&var-bin=$__auto_interval_bin)
- Managed via puppet (hostgroup: volhcb/dirac/diraccertifmaster), for which you need to follow [this](https://configtraining.web.cern.ch/configtraining/introduction/permissions.html) to have access:
  - puppet module: https://gitlab.cern.ch/ai/it-puppet-module-dirac
  - puppet hostgroup conf: https://gitlab.cern.ch/ai/it-puppet-hostgroup-volhcb


#### DiracX deployment (hosted at [CERN openshift](https://paas.cern.ch/k8s/cluster/projects/diracx-cert))
- url: https://diracx-cert.app.cern.ch/
- APIs docs: https://diracx-cert.app.cern.ch/api/docs


## How to use the setup
- Be a member of either dteam or gridpp VO. Then ask @fstagni or @aldbr to allow you in.
- Install the version of the software that you want to test (see below for detailed instructions).
- Drop a message in https://mattermost.web.cern.ch/diracx/channels/developments-and-certifications about it.
- Find instructions on how to run the tests in the cards at https://github.com/orgs/DIRACGrid/projects/9. For example follow https://github.com/orgs/DIRACGrid/projects/9?pane=issue&itemId=55571614 for submitting user jobs.
- When you are done, notify again the mattermost channel.

#### How to install non-released versions of Dirac/X/web whatever

- DIRAC:
  - general [instructions](https://dirac.diracgrid.org/en/latest/AdministratorGuide/HowTo/SystemAdministratorInterface.html)

- WebAppDIRAC:
  - general [instructions](https://dirac.diracgrid.org/en/integration/DeveloperGuide/WebAppDIRAC/InstallWebAppDIRAC/index.html)

- Pilot branch:
  - Set pilotRepoBranch as explained [here](https://dirac.diracgrid.org/en/integration/AdministratorGuide/Systems/WorkloadManagement/Pilots/Pilots3.html#pilots-bootstrapping)

- DIRAC branch installed by the Pilot:
  - general [instructions](https://dirac.diracgrid.org/en/integration/AdministratorGuide/Systems/WorkloadManagement/Pilots/index.html#debugging)

- For DiracX and diracx-web
  - general [instructions](https://diracx.diracgrid.org/en/latest/admin/how-to/debugging/)
