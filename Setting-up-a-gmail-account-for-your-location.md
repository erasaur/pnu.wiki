The address should take the form `pnuYourCityHere@gmail.com`. If that address is already taken, appending numbers is the next best alternative. ex. `pnuYourCityHere1@gmail.com`.

Once the account is created:
1. Go to the directory where you cloned this repo.
2. Fill in your credentials in `pnu/etc/private_config.json`. For the gmail portion of the config, it will look like:
```
{
    "gmail": {
        "username": "pnuYourCityHere@gmail.com",
        "password": "INSERT_YOUR_PASSWORD_HERE"
    },
   ...
}
```
3. Run `./setup_prod.sh` in the project root.

Afterwards:
1. Go into the gmail account and click the gear icon in the top right, for gmail settings (note: this is different than google account settings.). 
2. Look for **Forwarding and POP/IMAP**. Under this tab there will be a section labeled **IMAP Access**. Make sure the enabled IMAP button is selected. 
3. Save your settings and go back to the main inbox.

We recommend applying filters to mark messages as read for any message over 5kb. This will prevent the service from choking on any non-pokemon related messages the email might receive. Any messages over a larger size could be automatically deleted as well, in order to save space.
