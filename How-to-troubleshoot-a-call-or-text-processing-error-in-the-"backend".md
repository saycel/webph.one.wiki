How to troubleshoot a call or text processing error in the "backend"
--------------------------------------------------------------------

The SIP Signaling and conversion from WebRTC (browser) to plain SIP (to BSC) is done
by Kamailio on the server. To figure out what is going wrong, we collect a debug log 
in this way:

1) ssh to server, edit /etc/kamailio/kamailio.cfg, find 
\# define WITH_DEBUG
at the top of the file and change into
\#!define WITH_DEBUG

and restart kamailio with 
\# systemctl restart kamailio

2) collect a log from kamailio, e.g.
\# tail -f /var/log/daemon.log |tee kamailio_log_`date +"%F-%H_%M_%S"`.txt

or 
\# tail -f /var/log/daemon.log > kamailio_log_`date +"%F-%H_%M_%S"`.txt


3) in parallel collect traffic
3a) e.g. all traffic (except ssh) 
\#  tcpdump -i any not port ssh -s 0 -w traffic_log_`date +"%F-%H_%M_%S"`.pcap

3b) e.g. only SIP signaling
\#  tcpdump -i any port 5060 -s 0 -w traffic_log_`date +"%F-%H_%M_%S"`.pcap

3c) e.g. only to/from one host (IP)
\#  tcpdump -i any host a.b.c.d -s 0 -w traffic_log_`date +"%F-%H_%M_%S"`.pcap


4) in parallel get rtpengine trace if there is any trouble with the audio:

edit /etc/rtpengine/rtpengine.conf and set 
log-level = 7

and restart rtpengine (breaks all running calls!)
\# systemctl restart ngcp-rtpengine-daemon.service

Rtpengine also logs to daemon.log.

5) in parallel also open the javascript console (Tools -> Javascript Console, or Shift-Ctrl-J) 
and copy/paste the log to a file.


Do NOT FORGET to set the log level of kamailio back
---------------------------------------------------
after doing the tests, otherwise after a while (a week maybe) the disk runs full with
the logs.

Now to analyse the kamailio log:
-------------------------------
there is many lines with:
  exec: *** cfgtrace:request_route=[XXXX] 
the XXXX is the "Routes" that are executed in the kamailio config file. Those are like 
functions in a script programming language. In the config file there's first a lot of
comments and general settings, and after that, where there's a line
####### Routing Logic ########
it starts with the actual code. we'll e.g. see in the logs 
*** cfgtrace:request_route=[DEFAULT_ROUTE]
*** cfgtrace:request_route=[REQINIT]
...
and in the kamailio.cfg:
route[REQINIT] {

where that route is executed.

There is also a lot of detail afterwards which expressions are evaluated (e.g. "if (host==us)") and
which functions are called. the first column always tells the <core> or the module where it was executed,
e.g. 'tm' or 'websocket'.