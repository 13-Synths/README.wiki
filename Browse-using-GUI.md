Sometimes it is nice to connect to the Terminal Tedium using a GUI.

# OSX Finder

## Using Apple Filing Protocol

1. Install Netatalk on Raspberry Pi

    `sudo apt-get install netatalk`

2. Connect and browse

    `open afp://192.168.0.104`

## Using Samba

1. Install Samba on Raspberry Pi

    `sudo apt-get install samba samba-common-bin`

2. Configure Samba

    Open the config file in vi `vi /etc/samba/smb.conf` and set line 250 to `read only = no`

3. Add root as a samba user

    `$ smbpasswd –a root`
    `# New SMB password:`

4. Restart samba server

    `$ /etc/init.d/samba stop`
    `$ /etc/init.d/samba start`

After a few seconds, you should see the terminal tedium show up under shared devices on your Mac. You're then able to connect to it with the username/password you just added.

> The root folder you're presented with is the user home folder. If you want to start at root level of the SD-card you can change that in the `smb.conf` file.
