## Postfix, SASLAUTHD, PAM EHCP Integration

So that I remember this for next time, I better explain how the email configuration works in EHCP.

Postfix is configured to use SASLAUTHD in its /etc/postfix/main.cf config file:

`smtpd_sasl_auth_enable = yes`

The actual configuration for how to communicate with SASL is stored in /etc/postfix/sasl/smtpd.conf:

~~~
pwcheck_method: saslauthd
mech_list: plain login
allow_plaintext: true
~~~

saslauthd is then configured to use PAM as the authentication method in /etc/default/saslauthd:

~~~
NAME="saslauthd"
START=yes
MECHANISMS="pam"
PARAMS="-n 0 -m /var/spool/postfix/var/run/saslauthd -r"
OPTIONS="-n 0 -m /var/spool/postfix/var/run/saslauthd -r"
~~~

The PAM configuration for saslauthd smtp is stored in /etc/pam.d/smtp:

~~~
auth required pam_python.so /etc/security/pam_dbauth_smtp.py
account required pam_python.so /etc/security/pam_dbauth_smtp.py
~~~

pam_dbauth_smtp.py is a custom python script used by EHCP to authenticate the virtual email user's credentials via MySQL.  

This script will either return success or failure.

If an email is sent from the localhost (like in the php mail function), sasl authentication isn't even performed due to the below line from /etc/postfix/main.cf:

`smtpd_relay_restrictions = permit_mynetworks permit_sasl_authenticated defer_unauth_destination`

The above line states that if the email message originates from something in permit_mynetworks (which includes localhost), the email will be sent without having to check SASLAUTHD.  This makes sense because non-virtual email accounts need to be able to send and receive messages without performing an additional authentication step.  However, for virtual email addresses configured in the EHCP panel, we need to perform this additional authentication step to allow virtual users to send and receive emails from any email client anywhere in the world using our relay SMTP server since the emails may not originate from the localhost.

## Virtual Email Users

Postfix knows about virtual email users created in EHCP by using built-in MySQL integration via the following lines from /etc/postfix/main.cf:

~~~
virtual_alias_maps = proxy:mysql:/etc/postfix/mysql-virtual_forwardings.cf, proxy:mysql:/etc/postfix/mysql-virtual_email2email.cf
transport_maps = proxy:mysql:/etc/postfix/mysql-virtual_transports.cf
virtual_mailbox_domains = proxy:mysql:/etc/postfix/mysql-virtual_domains.cf
virtual_mailbox_maps = proxy:mysql:/etc/postfix/mysql-virtual_mailboxes.cf
~~~

## Roundcube Configuration Change in Ubuntu 17.10+ 

Evidently, in Ubuntu 17.10+, the configuration for Roundcube changed to authenticate by default using SMTP.  Before, it was configured to send email using the php mail function.  This caused Roundcube to break in Ubuntu 17.10 because the SASL PAM python script did NOT take into account that email passwords are stored using the encrypt($pass,$salt) method in EHCP's code.  Thus, I fixed it so it would, and now SMTP authentication will work again.  

I'm glad this happened because I didn't know that the python script was broken.  With the fix I applied (https://sourceforge.net/p/ehcpforce/code/832/), SMTP should work again using the new python authentication scheme which was released specifically for versions of Ubuntu greater than 16.04 due to the pam-mysql bug here:  https://bugs.launchpad.net/ubuntu/xenial/+source/pam-mysql/+bug/1574900/

## SquirrelMail

SquirrelMail appears to be configured to use php mail() function, which is why it continued to work in Ubuntu 17.10 without my fix.

This was a tough one to crack. 

-----

## Courier IMAP EHCP Integration

IMAP authorization is configured by EHCP to use the Courier Authmysql module http://www.courier-mta.org/authlib/README.authmysql.html

The configuration is stored in /etc/courier/authmysqlrc 

The IMAP protocol is used by email clients (such as GMAIL) to retrieve messages from a particular email box.  Without the MySQL integration, virtual users would be unable to retrieve and view their emails from the mail server.    

-----

### THIS IS A VERY ROUGH GUIDE
And I really don't understand all the nitty gritty details that go into mail servers, but I know enough to keep all of these protocols working in EHCP Force.   