# Postfixadmin initial configuration

1. Go to the setup page : https://postfixadmin.your-domain.tld/setup.php

2. Create admin account

3. Set the setup hash 

```
docker exec -ti postfixadmin sh setup

> Postfixadmin setup hash : ffdeb741c58db70d060ddb170af4623a:54e0ac9a55d69c5e53d214c7ad7f1e3df40a3caa
Setup done.
```

4. Go to the login page : https://postfixadmin.your-domain.tld/

5. You can now create your domains, mailboxes, alias...etc :smiley: 

