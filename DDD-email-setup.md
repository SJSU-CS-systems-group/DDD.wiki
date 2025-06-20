DDD email runs its own mail domain defined by the smtp.localDomain property in the DDD service adapter (currently called k9Application).

emails outside that domain will be relayed using an SMTP relay that is set using the properties smtp.relay.host and smtp.relay.port.

we have been testing using postfix. we run the SMTP relay on port 2525. the following line needs to be in master.cf:

    2525      inet  n       -       y       -       -       smtpd

replace the existing line that runs on smtp port (25) with the above line.

we want to make sure that we are only relaying emails from our servers, so we want to lock it down to the local machine. make sure
the following line is in main.cf:

    mynetworks = 127.0.0.0/8 [::ffff:127.0.0.0]/104 [::1]/128

an SPF record needs to be set up in DNS for the domain specified by smtp.localDomain. it should look like:

    v=spf1 a:example.com ~all

where example.com resolves to the internet IP address of the postfix server.