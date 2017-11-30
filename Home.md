Welcome to the Ambari-Installation wiki!

To start ambari
su hduser
sudo ambari-server start
sudo ambari-server stop

localhost:8080 admin/admin -  have problem to setup hadoop cluster using ambari...through ambari - launch install wizard

I used this site to install ambari
https://thecustomizewindows.com/2017/07/how-to-install-apache-ambari-on-ubuntu-16-04-to-manage-hadoop-cluster/

Used this site to for ambari commands and to setup hadoop cluster using ambari
http://www.edupristine.com/blog/hadoop-installation-using-ambari

Used this site to create linux hduser 
https://parthgoelblog.wordpress.com/2016/12/31/how-to-install-hadoop-2-7-3-single-node-cluster-on-ubuntu-16-04/


print Ip address
ifconfig | perl -nle'/dr:(\S+)/ && print $1'

http://ubuntuhandbook.org/index.php/2014/04/change-hostname-ubuntu1404/
https://www.digitalocean.com/community/tutorials/how-to-set-up-ssh-keys--2
https://askubuntu.com/questions/651388/could-not-find-id-rsa-pub
https://www.digitalocean.com/community/questions/ssh-won-t-login-permission-denied-publickey-password