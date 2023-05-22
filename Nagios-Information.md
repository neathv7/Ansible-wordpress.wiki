# `Nagios Information`

II. Service Nagios checking is HTTPS, SSL Certificate
 - HTTPS: checking the status code response of the sites if the site is not working it will show critical on Nagios UI. The  interval of this service is 120 min check. It will check every 2 hours.
 - SSL Certificate is checking about the SSL validate expiration.  Interval I set to 4320 min. It will recheck the SSL every 3 days. 

 
III. Nagios updates the target host list in /usr/local/nagios/etc/nagiosql/hosts/
The step is 
 - Set this curl command in  the cronjob to list the url in to the /mnt/url 
`0 0 * * *  /usr/bin/curl -s -u wevery:wevery http://wevery.jp/wp/wp_manage/tools/wp_usersite_list.php | xmllint --html --xpath 2>/dev/null "//table//tr//*/ancestor::tr/td[5]/a/text()" - | sed -E 's/(http(s)?:\/\/)/\n\1/g' | grep -v 'http://wevery.jp/' | grep -v '^$' > /mnt/url`