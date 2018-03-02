Fear not! I'll explain the purpose of each file on this wiki page. Starting with the 
most important, we have...

## serverSetup.sh
This is the script that sets up everything. You can configure some properties of how
it runs via the [automation.conf](##automation.conf) file.

## automation.conf
This file has configurable properties for the serverSetup.sh script. See the contents
of the [automation.conf file](https://github.com/TRDan6577/ELKAutomation/blob/master/automation.conf) 
for what properties exist and explanations of the properties.

## v3.ext, client.conf, and server_root.conf
These are certificate configuration files needed to generate certificates that modern
browsers are happy with. The [v3.ext](https://github.com/TRDan6577/ELKAutomation/blob/master/v3.ext)
and [server_root.conf](https://github.com/TRDan6577/ELKAutomation/blob/master/server_root.conf)
files are specifically used to generate the certificates for the root CA (the server).
This root CA signs all other certificates generated (including the client's certificate).
[client.conf](https://github.com/TRDan6577/ELKAutomation/blob/master/client.conf) is used to
generate the certificate for the client.

## default
This is the configuration file for nginx. It sets up the redirect for HTTP (sends any HTTP
clients to the HTTPS server), hosts the HTTPS server with basic authentication, and also
holds the configuration for the proxy to the Kibana web page.

## beatsInput.conf
This is the Logstash configuration file for [beats](https://www.elastic.co/products/beats) input. It
authenticates the client, encrypts the communication, and sends the output to elasticsearch listening
on the localhost.