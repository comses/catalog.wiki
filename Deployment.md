## Docker deployment

1. Copy appropriate development.yml or production.yml to docker-compose.yml. Edit postgres database password, generating one via
    ```
     import os
     os.urandom(24).encode('hex') # or

     import random,string
     ''.join([random.SystemRandom().choice("{}{}".format(string.ascii_letters, string.digits)) for i in range(63)])
    ```
2. Copy settings/local.py.example to settings/local.py and set SECRET_KEY and db password
3. 



