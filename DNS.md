Making a site go live involves modifying the DNS. There are a number of things to research and keep in mind before making any changes to ensure no shenanigans happen. We don't want shenanigans!

Before going live go to leafdns.com and input the domain name.

* Record the url (ex: http://leafdns.com/index.cgi?testid=C34EE634) so you have access to the information later. This is very important because if anything goes wrong you will need to have the old information.
* Also save the html of the page into a folder with the name of the site so we have a long term archive of the data as the url above will be come inactive after a few days.
* Parent NS Tests represents the nameservers listed at the registrar, an example registrar is namecheap.com. The registrar is just the company where the domain name is controlled from.
* Local NS Tests should match the Parent.
* Next important thing is MX Tests, this shows where the mail is pointed. It is very important to know where the MX records need to be pointed and that they are correct or the client will not get any emails. Sometimes the MX records do not need to be changed because the emails are hosted on a different server than the site. Please be extra careful with the MX record...no shenanigans!
* WWW Tests are the alias and cname, these represent where the website is pointing, we optimally only want to change the A record. We want both the domain name and the www to point to the same IP. Typically when a site goes live we will be changing these to point to our server.

## Whois

Make sure to whois for the registrar information. Here is an example of relevant information: 

Name Server: NS77.DOMAINCONTROL.COM

Name Server: NS78.DOMAINCONTROL.COM

Registrar Registration Expiration Date: 2015-09-04 12:30:51

Registrar: GoDaddy.com, LLC

Whois the IP from leafdns on the WWW Tests to see the orgname. Record this and any other data in a txt file in a folder with the name of the site for later reference.

Credit for helping with this chapter goes to Kyle https://github.com/kluzny