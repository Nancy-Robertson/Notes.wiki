# Maintenance
[Backup procedure](https://docs.mailcow.email/backup_restore/b_n_r-backup/)

[Update procedure](https://docs.mailcow.email/maintenance/update/)

# Background
https://docs.mailcow.email/

On Debian, disable default web server
```bash
sudo systemctl disable apache2 && sudo systemctl stop apache2
```
https://contabo.com/blog/how-to-setup-your-own-mailserver-with-mailcow/

https://www.reddit.com/r/archlinux/comments/9wrpsj/recommendations_for_background_imap_sync/

https://isync.sourceforge.io/

https://imapsync.lamiral.info/

https://kevin.deldycke.com/2012/gmail-backup-mbsync

Collection of experiences with self-hosting mail systems : https://www.reddit.com/r/selfhosted/comments/t76q5u/selhosted_mailservers_mailcow_mailinabox_mailu/

Cookbook and review of Mailcow:
https://brianroyce.com/mailcow-is-awesome-especially-the-dockerized-install/

spam management with mailcow on a live domain: https://blog.slowb.ro/mailcow-email-migration-from-postfix-dovecot-spamassassin/

system unresponsive out om Mem: https://github.com/mailcow/mailcow-dockerized/issues/4034

Monitoring: https://grafana.com/docs/grafana-cloud/send-data/metrics/metrics-prometheus/prometheus-config-examples/docker-compose-linux/

Moving docker volumes to extra drive : https://stackoverflow.com/questions/59345566/move-docker-volume-to-different-partition
