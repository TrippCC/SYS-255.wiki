### Installing Apache:

yum install httpd

### Installing HTTP/HTTPS
firewall-cmd --add-service=http --permanent

firewall-cmd --add-service=https --permanent

**use firewall-cmd --list-all to see if it worked properly**

