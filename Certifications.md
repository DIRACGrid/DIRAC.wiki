* puppet module: https://gitlab.cern.ch/ai/it-puppet-module-dirac
* puppet hostgroup conf: https://gitlab.cern.ch/ai/it-puppet-hostgroup-volhcb

You need to follow [this](https://configtraining.web.cern.ch/configtraining/introduction/permissions.html) to have access

## Regular certification hackathons (VOMS)

**box**: lbcertifdirac70.cern.ch [monitoring](https://monit-grafana.cern.ch/d/000000116/host-metrics?orgId=1&var-environment=All&var-hostgroup=volhcb%2Fdirac%2Fdiraccertifmaster&var-hostgroup=volhcb%2Fdirac%2Fdiraccertifoauth&var-hostname=lbcertifdirac70.cern.ch&var-availability_zone=All&var-rp=one_week&var-bin=$__auto_interval_bin)
* CC7
* hostgroup: volhcb/dirac/diraccertifmaster

**MySQL**: dbod-dcertif.cern.ch:5501 [monitoring](https://dbod.web.cern.ch/instance.zul?instance=dcertif)

**ES**:  https://es-dirac-certification.cern.ch/ (includes logs and wmshistory dashboards) [conf](https://gitlab.cern.ch/it-elasticsearch-project/endpoint-dirac-certification1-settings)

**MQ**: 

**installed**: DIRAC + WebApp

**Setup**: DIRAC-Certification

**VOs**: dteam, gridpp



## OAuth certification hackathons

**box**: lbcertifdiracoauth.cern.ch [monitoring](https://monit-grafana.cern.ch/d/000000116/host-metrics?orgId=1&var-environment=All&var-hostgroup=volhcb%2Fdirac%2Fdiraccertifoauth&var-hostname=lbcertifdiracoauth.cern.ch&var-availability_zone=All&var-rp=one_week&var-bin=$__auto_interval_bin)
* CC7
* hostgroup: volhcb/dirac/diraccertifoauth
* puppet conf: https://judy.cern.ch/hosts/lbcertifdiracoauth.cern.ch

**MySQL**: dbod-oauthcertif.cern.ch:5502 [monitoring](https://dbod.web.cern.ch/instance.zul?instance=oauthcertif)

**ES**: no (but es-lhcb-dirac7.cern.ch could possibly be used, but not for logs aggregation) 

**MQ**: no

**installed**: DIRAC + WebApp

**Setup**: 
