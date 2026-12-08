# Enum
```
droopescan scan drupal -u http://drupal.inlanefreight.local

curl -s http://drupal-acc.inlanefreight.local/CHANGELOG.txt | grep -m2 ""
curl -s http://drupal.inlanefreight.local/CHANGELOG.txt
```
# Leveraging the PHP Filter Module
< version 8
```
1. Log in as an admin and enable the PHP filter module
2. go to Content --> Add content and create a Basic page
3. set Text format drop-down to PHP code
4. After clicking save, we will be redirected to the new page, in this example http://drupal-qa.inlanefreight.local/node/3. Once saved, we can either request execute commands in the browser by appending ?dcfdd5e021a869fcc6dfaef8bf31377e=id to the end of the URL to run the id command
```
Larger than version 8
```
1. wget https://ftp.drupal.org/files/projects/php-8.x-1.1.tar.gz
2. go to Administration > Reports > Available updates(may be under the Extend menu)
3. click on Browse, select the file from the directory we downloaded it to, and then click Install
4. click on Content and create a new basic page
```
