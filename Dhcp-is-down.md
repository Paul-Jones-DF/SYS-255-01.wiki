Steps to Setting up DHCP services
* Ensure that the server that you want managing your dhcp is set to be a server in your server manager
* * This is to ensure that roles can be added to the box so that it can actually be used as a server\
* using the manage portion of the server manager use the add roles feature in order to add dhcp services to the desired server
* use the finish configuration wizard to finish setting up the dhcp services on the server
* enter the dhcp windows of tools to manage dhcp settings of the serve
* under ipv4 create a new scope which will bring up a new wizard to setup the scope of the ips for the dhcp management
* * ensure proper start and end databases and make sure the subnet mask is correct for the scope you are trying to set up
* * use the proper server addresses and default gateways
* turn the devices you want to use dhcp to get its addresses automatically in which case it will recieve its ip through dhcp.

Troubleshooting
* double check all ip addresses throughout all steps
* make sure to use the proper server to install dhcp tools on
* only use dhcp from one server for a network