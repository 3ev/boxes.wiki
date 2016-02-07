It's easy to setup [Sequel Pro](http://www.sequelpro.com/) to access your Vagrant box. The following assumes you've left Vagrant to the default settings:

* Type: SSH
* MySQL Host: `127.0.0.1`
* Username: `root`
* Password: `root`
* SSH Host: `127.0.0.1`
* SSH User: `vagrant`
* SSH Key: `~/.vagrant.d/insecure_private_key`
* SSH Port: `2222` (this should match whatever port you've configured in `settings.yaml`)

If you change any of the default Vagrant settings, you'll need to edit these appropriately.

###I can't log in! Help!

If Sequel Pro can't login to the Vagrant machine (particularly after you've destroyed and remade your machine), you might need to remove the `known_hosts` entry for the box. Just `vim ~/.ssh/known_hosts` on your Mac and delete any lines referencing localhost and the port of the VM (likely `2222` or `2223`). You should then be able to log in without trouble.