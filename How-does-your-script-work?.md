# I'm a busy person - I've got places to be and people to see! Tell me how your code works so I can move on with my life!
Whoa there Eager McBeaver, which install do you want to know about? ELKAutomation supports a 
[secure install](https://github.com/TRDan6577/ELKAutomation/wiki/How-does-your-script-work%3F#secure-install)
and an [insecure install](https://github.com/TRDan6577/ELKAutomation/wiki/How-does-your-script-work%3F#insecure-install).

## Secure Install
I've included a fancy looking image here to help you understand how it works after everything is set up 

[[/images/ELKAutomation.png|How it works]]

PLEASE NOTE THAT THE BEATS, LOGSTASH, KIBANA, AND ELASTICSEARCH LOGS BELONG TO Elastic.
THE NGINX LOGO BELONGS TO Nginx Inc.

1. Your client has logs to send! Hooray! Your client sends its logs over to the server. It does this by using
the [Beats](https://www.elastic.co/products/beats) data shippers on the client side and the 
[Logstash](https://www.elastic.co/products/logstash) instance on the ELKAutomation server. At this point in time,
the client _must_ use beats to send the logs over. This is because the Logstash instance on the server
is configured to only accept logs from clients that have a certificate signed by the server_root.pem certificate
ELKAutomation created (by default, this root cert can be found in /etc/pki/elk/certs/server_root.pem).
This transfer of files is encrypted.
2. The Logstash instance processes the logs and then sends them over to the Elasticsearch instance. This
transfer is not encrypted because it never leaves the ELKAutomation server.
3. Elasticsearch stores and indexes the logs.
4. A user wants to view the logs in Kibana. The user accesses either port 80 or port 443 on the ELKAutomation
server (the user access port 80, they are redirected to port 443). If the user has not installed the root
certificate in their browser, they will get one of those scary warning pages. 
[Here](https://github.com/TRDan6577/ELKAutomation/wiki/How-To-Install-A-Certificate-In-Google-Chrome)
is instructions on how to install the certificate in chrome.
5. The Nginx server will prompt the user for a username and password (the username is admin for ELKAutomation).
6. The user authenticates (hopefully).
7. Nginx proceeds to proxy the traffic to the Kibana instance listening in on the localhost:5601. This traffic is unencrypted because it does not leave the ELKAutomation server.
8. Kibana can query the Elasticsearch instance without having to worry about confidentiality or integrity because
both services are listening on the localhost.
9. Kibana sends the HTTP traffic back to the Nginx reverse proxy.
10. Nginx proxies the traffic and tunnels it through HTTPS to the client.

## Insecure Install
I've included a fancy looking image here to help you understand how it works after everything is set up

[[/images/ELKAutomationNoSecurity.png|How it works]]

PLEASE NOTE THAT THE BEATS, LOGSTASH, KIBANA, AND ELASTICSEARCH LOGS BELONG TO Elastic.
THE NGINX LOGO BELONGS TO Nginx Inc.

1. Your client has logs to send! Hooray! Your client sends its logs over to the server. It does this by using
the [Beats](https://www.elastic.co/products/beats) data shippers on the client side and the 
[Logstash](https://www.elastic.co/products/logstash) instance on the ELKAutomation server. The client may instead
opt to use syslog. The Logstash instance will accept any logs from anywhere.
2. The Logstash instance processes the logs and then sends them over to the Elasticsearch instance.
3. Elasticsearch stores and indexes the logs.
4. A client wanting to access the logs connects to the server on port 5601 to access the Kibana instance.
5. Kibana communicates with the Elasticsearch database to grab data for the user and then sends this data
back to the user