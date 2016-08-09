The address should take the form `pnuYourCityHere@gmail.com`. If that address is already taken, appending numbers is the next best alternative. ex. `pnuYourCityHere1@gmail.com`.

Once the account is created, a private config file will need to be created in the location `pnu/etc/private/config.json`. For the gmail portion of the config, it will look like:
```
{
    "gmail": {
        "username": "pnuYourCityHere@gmail.com",
        "password": "INSERT_YOUR_PASSWORD_HERE"
    },
   ...
}
```

Other configuration parameters will be added in this file as part of the setup of the server process.

Now go into the gmail account and click the gear icon in the top right, for gmail settings (note: this is different than google account settings.). Look for **Forwarding and POP/IMAP**. Under this tab there will be a section labeled **IMAP Access**. Make sure the enabled IMAP button is selected. Save your settings and go back to the main inbox.
