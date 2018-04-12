Installing ssl `sudo certbot --authenticator standalone --installer nginx -d staging-buy.shoppre.com --pre-hook "systemctl stop nginx" --post-hook "systemctl start nginx"`

```sh
sudo yum install epel-release 
sudo yum update
```

**with root login**

```sh
useradd pulse
passwd pulse
usermod pulse -aG wheel 
```

**Disable root login**

*SSH server settings are stored in the `/etc/ssh/sshd_config` file.*

*To disable root logins, make sure you have the following entry `PermitRootLogin no`*

```sh
sudo sed -i '/#PermitRootLogin yes/c\PermitRootLogin no' /etc/ssh/sshd_config
sudo systemctl restart sshd
```

**Now exit from root prompt and login as pulse user**

**setup IST**

```sh
sudo rm /etc/localtime
sudo ln -s /usr/share/zoneinfo/Asia/Kolkata /etc/localtime
```

**setup hostname ()**
**if hostname doesn't end with domain name**
**mail from system may be rejected**

`sudo hostname $HOSTNAME`

**GIT**

```sh
sudo yum install git
git config --global user.name "$USER $(hostname)"
git config --global user.email "$USER@$(hostname).xyz.com"
```

**SSH KEYS**

```sh
ssh-keygen -t rsa -b 4096 -C "$(git config --global user.email)"
```

**Ensure ssh-agent is enabled**

```sh
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_rsa
```

**remove firewalld**

```sh
sudo systemctl mask firewalld
sudo systemctl stop firewalld
sudo yum remove firewalld
```

**install iptables**

```sh
sudo yum -y install iptables-services
sudo systemctl start iptables
sudo systemctl enable iptables
```

**iptables**

```sh
sudo iptables -P INPUT ACCEPT
sudo iptables -P OUTPUT ACCEPT
sudo iptables -F
```

```sh
#keep established connections
sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT

#ssh port for all
sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT
```

###server

**app**

```sh
sudo iptables -A INPUT -p tcp --dport 80 -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 443 -j ACCEPT
```

**db**

```sh
sudo iptables -A INPUT -p tcp --dport 80 -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 3306 -j ACCEPT
```

**solr**

`sudo iptables -A INPUT -s [DB_ip] -p tcp --dport 8983 -j ACCEPT`


###END

**loopback**

`sudo iptables -I INPUT 1 -i lo -j ACCEPT`

**should always be last**

`sudo iptables -A INPUT -j DROP`

**Finally Save Rules**

`sudo service iptables save`

`sudo systemctl restart iptables`

## APP SERVER 

**NGINX**

`sudo yum install nginx`

**NODE & NPM**

```sh
sudo yum install nodejs
curl -L https://www.npmjs.com/install.sh | sudo sh
sudo npm i -g n
sudo n lts
```

**PHP**

```sh
sudo rpm -Uvh https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
sudo rpm -Uvh https://mirror.webtatic.com/yum/el7/webtatic-release.rpm
sudo yum install yum-plugin-replace
sudo yum install php56w php56w-opcache php56w-mysqli php56w-mbstring php56w-fpm php56w-mcrypt
```
**FOR PHP 5.4**
``` 
sudo yum install php54 php54-php php54-php-gd php54-php-cli php54-php-mbstring php-mcrypt php-fpm php54-php-mysqlnd 

```

**FOR PHP 7.1**

```
sudo yum install -y mod_php71w php71w-cli php71w-common php71w-gd php71w-mbstring php71w-mcrypt php71w-mysqlnd php71w-xml php71w-fpm
```

**make directory for php session**

```sh
sudo mkdir -p /var/lib/php/session

#give session folder access to pulse**
sudo chown -R pulse:pulse /var/lib/php/session
```

**start at machine start**

```sh
sudo systemctl enable nginx
sudo systemctl enable php-fpm
sudo systemctl start nginx
sudo systemctl start php-fpm
```

```sh
nano /etc/php-fpm.d/www.conf
listen.owner = nginx
listen.group = nginx

user = pulse
#; RPM: Keep a group allowed to write in log dir.
group = pulse
```
.com
 User root
 
 
 
 
 