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
