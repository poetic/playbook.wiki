Mkae sure to run these tests before you make any changes

leafdns.com

record the url (http://leafdns.com/index.cgi?testid=C34EE634) so you have access dlater

Parent NS Tests represents the nameservers listed at the registrar ex name.com

Local NS Tests should match the Parent (might be inverted)

Next important thing is MX Tests, shows where the mail is pointed

WWW Tests are the alias and cname, which represent where the website is pointing, we optimally only want to change the A record. We want both the domain name and the www to point to the same IP.

Make sure to whois for the registrar information 

Here is an example of relelvant information ex: 
Name Server: NS77.DOMAINCONTROL.COM
Name Server: NS78.DOMAINCONTROL.COM
Registrar Registration Expiration Date: 2015-09-04 12:30:51
Registrar: GoDaddy.com, LLC

Whois the IP from leafdns on the WWW Tests to see the orgname.

Credit for this chapter goes to Kyle https://github.com/kluzny
