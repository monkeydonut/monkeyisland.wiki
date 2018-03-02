1.  Download Splunk rpm from website.
2.  Install splunk: rpm -i <splunk.rpm>
3.  Start Splunk: /opt/splunk/bin/splunk start
4.  Add firewall rules to allow remote access from home network: 
$sudo iptables -I INPUT 3 -s 192.168.0.0/24 -p tcp --dport 443 -j ACCEPT
$sudo iptables -I INPUT 3 -s 192.168.0.0/24 -p tcp --dport 8000 -j ACCEPT
