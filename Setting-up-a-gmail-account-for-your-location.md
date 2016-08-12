The address should take the form `pnuYourCityHere@gmail.com`. If that address is already taken, appending numbers is the next best alternative. ex. `pnuYourCityHere1@gmail.com`.

**Follow the steps in your server:**

1. Go to the directory where you cloned this repo.
2. Fill in your credentials in `pnu/etc/private_config.json`.
3. Run `./setup_prod.sh` in the project root.

**Follow the steps in Gmail:**

1. Go into the gmail account and click the gear icon in the top right, for gmail settings (note: this is different than google account settings.). 
2. Look for **Forwarding and POP/IMAP**. Under this tab there will be a section labeled **IMAP Access**. Make sure the enabled IMAP button is selected.
3. Save your settings.
4. Go to [this link](https://www.google.com/settings/u/5/security/lesssecureapps) and turn on less secure apps for this gmail address. This is so IMAP can connect.

We recommend applying filters to mark messages as read for any message over 5MB. This will prevent the service from choking on any non-pokemon related messages the email might receive. Any messages over a larger size could be automatically deleted as well, in order to save space.
