> You can host node server on a computer or in your NAS Synology.
> If you want to launch node server at startup you can use an Upstart script.

## Create an Upstart script.

Upstart scripts live in `/etc/init` by default, and that's also the place they live on your `Synology NAS`. You name the script `cpasbien.conf`, so the file is `/etc/init/cpasbien.conf`.

You can be as simple or as comprehensive as you like. I started by using a very simple script, like the one below.
/volume1/dev/cpasbien/node/server.js

```bash
# stop the service gracefully if the runlevel changes to 'reboot'
stop on runlevel [06]

# run the scripts as the 'http' user. Running as root (the default) is a bad idea.
setuid nodeuser

# exec the process. Use fully formed path names so that there is no reliance on $PATH
chdir /volume1/dev/cpasbien/node
exec /usr/bin/node /volume1/dev/cpasbien/node/server.js
```

This implies that you create a **user** `nodeuser` with
- group: user/http
- access to download station
- rights R/W on `download` and `dev` folder

## Start the service manually

The best part about keeping it simple is that you are more likely to get it running. If there is an error in your script, it won't start and it won't tell you why. It will just say the service could not be found.

To start the script, just type from the terminal
```bash
start cpasbien
```
If it's happy, you'll see the process start and the PID displayed on the console.
To stop it again, type from the terminal
```bash
stop cpasbien
```

## Check the script will auto-start

If you pass step 2 OK, then this is just a formality. The script will start when you restart your box. When ready type `shutdown -r now` and allow your NAS to reboot. When it comes up again, you will be able to see that your service is running by hitting the URL, or by checking the logs :
```bash
more /var/log/upstart/cpasbien.log
```