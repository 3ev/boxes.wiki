This guide details how to share your local builds running on your Vagrant machines with anyone else on the public internet. This is useful if you want to show another developer/tester something, or if you want to test your work on another device.

###Dev Domains

In order to make sharing your work easiest for everybody, each developer will have their own custom domain which they should use for all of their Vagrant builds. This domain will take the place of `.local` or `.dev` or whatever you've been using so far.

Your Vagrant builds should use subdomains of the domain you're supplied. For example, if your domain is `my-domain.com`, each build should have a base URL of `build-1.my-domain.com` or `build-2.my-domain.com` etc.

###Wildcard DNS

Normally, you would have to add a line to your `/etc/hosts` file for each build domain to make it point to your Vagrant machine. To ease this process, we'll be using [Dnsmasq](http://www.thekelleys.org.uk/dnsmasq/doc.html) to set this up for all subdomains of your supplied development domain. This is a quick and hassle free process, and means that you no longer have to mess around with your hosts file!

The setup is as follows. We'll make the following assumptions about your setup, so please adjust where applicable:

* Your supplied domain is `my-domain.com`
* The **private network IP** of your Vagrant machine is our default, `192.168.56.101`

```
# Install Dnsmasq

$ brew update
$ brew install dnsmasq

# Add configuration (and a host resolver) for your domain (note the '.' before it in dnsmasq.conf!)

mkdir -pv $(brew --prefix)/etc/
echo "address=/.my-domain.com/192.168.56.101" > $(brew --prefix)/etc/dnsmasq.conf
sudo mkdir /etc/resolver
echo -e "nameserver 127.0.0.1\ndomain my-domain.com" | sudo tee /etc/resolver/vagrant

# Make it run at startup

sudo cp -v $(brew --prefix dnsmasq)/homebrew.mxcl.dnsmasq.plist /Library/LaunchDaemons
sudo launchctl load -w /Library/LaunchDaemons/homebrew.mxcl.dnsmasq.plist
```

Then, restart your Mac. Once that's done, you should have wildcard DNS for your supplied development domain that points to your Vagrant machine(s).

###Sharing Builds Running on Your VMs

We'll be using [Vagrant Share](https://www.vagrantup.com/docs/share/) to share our local builds on the public internet. This is very simple and involves zero configuration.

####Login to Atlas

Firstly, you'll need to login to [Atlas](https://atlas.hashicorp.com/). You do this from the command line with a single command (which you can run from anywhere on your host machine):

```
$ vagrant login
```

You'll be prompted for a username and password, which you'll be supplied separately. You should only have to do this once (I think).

####Share a Build

Sharing a build is another single command. Firstly, you'll need to make sure that the VM your want to share your build on is up and is running its webserver. Then, **on your host machine in the relevant directory containing the relevant Vagrantfile**, run:

```
$ vagrant share --domain my-domain.com --name build-subdomain --http 80
==> default: Detecting network information for machine...
    default: Local machine address: 192.168.56.101
    default: Local HTTP port: 80
    default: Local HTTPS port: disabled
==> default: Checking authentication and authorization...
==> default: Creating Vagrant Share session...
    default: Share will be at: build-subdomain
==> default: Your Vagrant Share is running! Name: build-subdomain
==> default: URL: http://build-subdomain.my-domain.com
```

That's it! Other developers will now be able to access your build at the listed URL (which will be the same as the one that you use for local development).

The `vagrant share` process runs in the foreground, so to stop sharing your build, just `ctrl+C`. **It's very important that you do this when you're finished, otherwise you'll find that you won't be able to share you build again!**.

If you want to share multiple builds at once, simply do so using multiple terminal windows.

###Useful Links/References

* https://github.com/fideloper/Vaprobash/issues/193
* https://echo.co/blog/never-touch-your-local-etchosts-file-os-x-again
* https://gist.github.com/r10r/5108046
* https://passingcuriosity.com/2013/dnsmasq-dev-osx/
