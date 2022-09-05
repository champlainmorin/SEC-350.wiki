Setting up rsyslog:
First on log01 I had to allow the port 514 for UDP and TCP via the following commands:

sudo firewall-cmd –permanent –zone=public –add-port=514/tcp
sudo firewall-cmd –permanent –zone=public –add-port=514/udp

And then I had to edit the /etc/rsyslog.conf file to uncomment out:

$ModLoad imudp
$UDPServerRun 514

$ModLoad imtcp
$InputTCPServerRun 514

After that I needed to configure the rsyslog client on web01. I added the file /etc/rsyslog.d/sec350.conf with the following content:

user.notice @172.16.50.5

Then I ran the command on web01 to send a syslog message to log01:

logger -t test TESTMESSAGE

