This guide details how to setup domains you can use to ease local development.

### Dev Domains

In order to make sharing your work easiest for everybody, each developer will have their own custom domain which they should use for all of their Vagrant builds. This domain will take the place of `.local` or `.dev` or whatever you've been using so far.

Your Vagrant builds should use subdomains of the domain you're supplied. For example, if your domain is `my-domain.com`, each build should have a base URL of `build-1.my-domain.com` or `build-2.my-domain.com` etc.

### Wildcard DNS

Normally, you would have to add a line to your `/etc/hosts` file for each build domain to make it point to your Vagrant machine. To ease this process, we'll be using [Dnsmasq](http://www.thekelleys.org.uk/dnsmasq/doc.html) to set this up for all subdomains of your supplied development domain. This is a quick and hassle free process, and means that you no longer have to mess around with your hosts file!

The setup is as follows. We'll make the following assumptions, so please adjust where applicable:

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