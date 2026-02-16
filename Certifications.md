# DIRAC and DiracX "certifications" setup

We maintain a "real life" "certification" setup where allowed team members can interact with the Grid. This allows to exercise and test all aspects of a DIRAC/DiracX setup, including:
- jobs and pilots submission
- transformations submission
- data management operations

The setup is there to allow developers to test pull requests before merging them. This document summarizes how the setup is made, and how to use it.

## Setup

TLDR: DIRAC is installed in a el9 machine, DiracX runs on k8, all DBs provided by CERN

### MySQL: 
host: dbod-dcertif.cern.ch:5501 
host monitoring: https://dbod.web.cern.ch/instance.zul?instance=dcertif

**ES**:  https://es-dirac-certification.cern.ch/ (includes logs and wmshistory dashboards) [conf](https://gitlab.cern.ch/it-elasticsearch-project/endpoint-dirac-certification1-settings)

**MQ**: 


* puppet module: https://gitlab.cern.ch/ai/it-puppet-module-dirac
* puppet hostgroup conf: https://gitlab.cern.ch/ai/it-puppet-hostgroup-volhcb

You need to follow [this](https://configtraining.web.cern.ch/configtraining/introduction/permissions.html) to have access

**box**: lbcertifdirac70.cern.ch [monitoring](https://monit-grafana.cern.ch/d/000000116/host-metrics?orgId=1&var-environment=All&var-hostgroup=volhcb%2Fdirac%2Fdiraccertifmaster&var-hostgroup=volhcb%2Fdirac%2Fdiraccertifoauth&var-hostname=lbcertifdirac70.cern.ch&var-availability_zone=All&var-rp=one_week&var-bin=$__auto_interval_bin)
* CC7
* hostgroup: volhcb/dirac/diraccertifmaster



**installed**: DIRAC + WebApp

**Setup**: DIRAC-Certification

**VOs**: dteam, gridpp

