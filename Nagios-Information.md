# `Nagios Information`

II. Service Nagios checking is HTTPS, SSL Certificate
 - HTTPS: checking the status code response of the sites if the site is not working it will show critical on Nagios UI. The  interval of this service is 120 min check. It will check every 2 hours.
 - SSL Certificate is checking about the SSL validate expiration.  Interval I set to 4320 min. It will recheck the SSL every 3 days. 

 
III. Nagios updates the target host list in /usr/local/nagios/etc/nagiosql/hosts/
The step is 
 - Set this curl command in  the cronjob to list the url in to the /mnt/url 

    `0 0 * * *  /usr/bin/curl -s -u wevery:wevery http://wevery.jp/wp/wp_manage/tools/wp_usersite_list.php | xmllint --html --xpath 2>/dev/null "//table//tr//*/ancestor::tr/td[5]/a/text()" - | sed -E 's/(http(s)?:\/\/)/\n\1/g' | grep -v 'http://wevery.jp/' | grep -v '^$' > /mnt/url`
***


 - Also use crontab to schedule the script to insert host into the nagiosql database server at path /scripts/main-script.sh 

    `5 0 * * * /usr/bin/bash /scripts/main-script.sh check_website > /var/log/main.log 2>&1`

 - After host insert into the nagiosql we need to use the command to write data and restart nagios server by command 

    `10 2,3 * * * for target in host service hostgroups servicegroups hosttemplates servicetemplates timeperiods commands contacts contactgroups contacttemplates servicedependencies hostdependencies serviceescalations hostescalations serviceextinfo hostextinfo; do php /usr/local/nagios/share/nagiosql/scripts/do_config.php write localhost ${target}; done && for target in host service hostgroups servicegroups hosttemplates servicetemplates timeperiods commands contacts contactgroups contacttemplates servicedependencies hostdependencies serviceescalations hostescalations serviceextinfo hostextinfo; do php /usr/local/nagios/share/nagiosql/scripts/do_config.php check localhost ${target}; done && php /usr/local/nagios/share/nagiosql/scripts/do_config.php restart localhost`

IV. The script Information 
The script is located at /scripts (script for insert host )
- There are 3 script to overthere 
 1. add-host.sh: this script we use for get insert host into nagiosql database
 2. remove-host.sh: this script will remove the host that does not use wevery service and remove url that does not get api response. 
 3. main-script.sh: we use this script as a main to execute by include add-host.sh and remove-host.sh. It’s will check if the host use wevery ip 133.242.225.123, 153.120.167.74 and get API response it will insert host to the nagiosql database server. And if the host does not use ip wevery service and does not get api response it will not insert and If the host already inserts in the database it will remove it from the database. 
Conclusion to execute the script we run bash /scripts/main-scripts.sh, This script will check and insert into nagiosql database, and remove the host that does not use wevery service and not get api response from the database.
- There also some costume script in /usr/local/nagios/libexec/
 1. check_website : this script will check the url status response code
 2. ping:  this script will check the host ping reachable or unreachable 
 3. check_ssl: this script will check the validate expiration of our wevery url
