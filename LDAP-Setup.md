## Overview

LDAP (Lightweight Directory Access Protocol) is the protocol behind Microsoft Active Directory, which is what most corporate intranets use for logins, Outlook, shared drives etc.

You can configure VariantGrid to use this, instead of having it's own users/passwords.

We make use of the library [Django Auth LDAP](https://django-auth-ldap.readthedocs.io/en/latest/authentication.html)

## Install

```
# Ubuntu
apt-get install libsasl2-dev libldap2-dev libssl-dev
# RHEL 7
yum install openldap-devel

# Python
python3.8 -m pip install django-auth-ldap
```

## Network setup

Ideally, talk to your IT and have them provide you with the details. Otherwise if you have access to a Unix machine, check out the settings in ```/etc/sssd/sssd.conf```

