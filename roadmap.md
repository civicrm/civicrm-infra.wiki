Brainstorm of things to do:

* better backup management
 * use rdiff-backup and backupninja? (~ INFRA-18)
 * semi-related: INFRA-93 (www-prod backups)
 * monitoring of backups with Nagios
* migrate from Puppet to Ansible (semi-related: INFRA-3)
* limit access to www-prod, deploy only through 'git pull', provide sftp-only access to /files
* monitoring of specific strings on civicrm.org (c.f. email discussions).