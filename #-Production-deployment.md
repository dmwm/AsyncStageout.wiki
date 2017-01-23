Here the schema of the current deployment:

# vocms0108
- /data/srv/asyncstageout2/current   -> binded to couchdb2/asodb1 (active)
- /data/srv/asyncstageout/current  -> binded to couchdb2/asodb3 (draining)

# vocms031
- /data/srv/asyncstageout2/current   -> binded to couchdb2/asodb2 (active)
- /data/srv/asyncstageout/current  -> binded to couchdb2/asodb4 (draining)

config files can be found in ./config/asyncstageout/config.py , just increment all the fields of AsyncTransfer with poll interval to decrease the dns pressure. Ther restart AsyncTransfer component as described: https://twiki.cern.ch/twiki/bin/view/CMSPublic/AsoDeployment#Start_stop_a_single_AsyncStageOu

Monitoring pages:
asodb2(left),asodb1(right):
https://meter.cern.ch/public/_plugin/kibana/#/dashboard/temp/CMS::ASOMetrics 

asodb3(left),asodb4(right):
https://meter.cern.ch/public/_plugin/kibana/#/dashboard/temp/AVjbFXrOQ5CsA_RCKjED
