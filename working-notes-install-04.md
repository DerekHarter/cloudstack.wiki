# Install 04 Cloudstack 4.18 Ubuntu 22.04 (05/07/2023)

# Prepare the Operating System
- Ubuntu 22.04 LTS server
- Set root partition to use whole disk
- configure management server to have 1 physical volume over both 290gb disks, giving
  a 500gb root file system to use

Hard drive partition configuration used:

```
root@cloud:/etc/ssh# df -h
Filesystem                         Size  Used Avail Use% Mounted on
tmpfs                              1.6G  1.2M  1.6G   1% /run
/dev/mapper/ubuntu--vg-ubuntu--lv  582G  6.8G  546G   2% /
tmpfs                              7.8G     0  7.8G   0% /dev/shm
tmpfs                              5.0M     0  5.0M   0% /run/lock
/dev/sda2                          2.0G  130M  1.7G   8% /boot
tmpfs                              1.6G  4.0K  1.6G   1% /run/user/1000

```
After install from media, set up machine for ssh access.

- ssh to the created user (dash) using password
- sudo to root
- Set PermitRootLogin to yes in sshd_config
- copy public key to use into /root/.ssh/authorized_keys

```
ssh -o PubkeyAuthentication=no -o PreferredAuthentications=password dash@192.168.0.3
sudo -s
sed -i 's/#PermitRootLogin prohibit-password/PermitRootLogin yes/g' /etc/ssh/sshd_config
systemctl restart sshd
passwd
cat >> /root/.ssh/authorized_keys
```

# Configuring the network

There seems to be a bug with ssh such that if mtu is set to 1550 or bigger, some
(but not all) ssh clients can't successfully log in.  So if want/need to make mtu bigger,
need to set it to 1500 for initial setup of cloudstack agents.  Then maybe can later
set to 1550 if needed?  See issue here:

[Cannot SSH: debug1: expecting SSH2_MSG_KEX_DH_GEX_REPLY](https://serverfault.com/questions/210408/cannot-ssh-debug1-expecting-ssh2-msg-kex-dh-gex-reply)


```
apt update
apt upgrade -y
apt dist-upgrade -y
apt autoremove -y

apt install -y openntpd openssh-server sudo vim htop tar net-tools intel-microcode bridge-utils

rm /etc/netplan/00-installer-config.yaml

cat > /etc/netplan/01-netcfg.yaml << EOF
network:
  version: 2
  renderer: networkd
  ethernets:
    eno1:
      dhcp4: false
      dhcp6: false
      optional: true
      mtu: 1500
  bridges:
    cloudbr0:
      addresses: [192.168.0.3/24]
      routes:
      - to: default
        via: 192.168.0.1
      nameservers:
        addresses: [8.8.8.8,8.8.4.4]
      interfaces: [eno1]
      dhcp4: false
      dhcp6: false
      parameters:
        stp: true
        forward-delay: 0
EOF

cat > /etc/hosts << EOF
127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4
::1         localhost localhost.localdomain localhost6 localhost6.localdomain6
192.168.0.2 media.harter.priv media
192.168.0.3 cloud.harter.priv cloud
192.168.0.4 cloud2.harter.priv cloud2 
EOF

netplan generate
netplan apply
reboot

```


The following is the network configuration on management server after network setup.

```
oot@cloud:~# hostname --fqdn
cloud.harter.priv
root@cloud:~# ip addr
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host 
       valid_lft forever preferred_lft forever
2: eno1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel master cloudbr0 state UP group default qlen 1000
    link/ether 18:03:73:c5:91:89 brd ff:ff:ff:ff:ff:ff
    altname enp0s25
3: cloudbr0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default qlen 1000
    link/ether da:71:b8:2f:c9:e9 brd ff:ff:ff:ff:ff:ff
    inet 192.168.0.3/24 brd 192.168.0.255 scope global cloudbr0
       valid_lft forever preferred_lft forever
    inet6 fe80::d871:b8ff:fe2f:c9e9/64 scope link 
       valid_lft forever preferred_lft forever
root@cloud:~# ifconfig
cloudbr0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 192.168.0.3  netmask 255.255.255.0  broadcast 192.168.0.255
        inet6 fe80::d871:b8ff:fe2f:c9e9  prefixlen 64  scopeid 0x20<link>
        ether da:71:b8:2f:c9:e9  txqueuelen 1000  (Ethernet)
        RX packets 1833  bytes 201388 (201.3 KB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 1164  bytes 116834 (116.8 KB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

eno1: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        ether 18:03:73:c5:91:89  txqueuelen 1000  (Ethernet)
        RX packets 2239  bytes 366935 (366.9 KB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 1513  bytes 144796 (144.7 KB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
        device interrupt 20  memory 0xe1500000-e1520000  

lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536
        inet 127.0.0.1  netmask 255.0.0.0
        inet6 ::1  prefixlen 128  scopeid 0x10<host>
        loop  txqueuelen 1000  (Local Loopback)
        RX packets 16  bytes 1781 (1.7 KB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 16  bytes 1781 (1.7 KB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

```

# Continue OS Configuration

```
timedatectl set-timezone America/Chicago
apt install -y chrony
systemctl enable chrony
systemctl start chrony
```

# Management Server Installation

```
# configure cloudstack package repository
 wget -qO- http://download.cloudstack.org/release.asc | gpg --dearmor | sudo tee /etc/apt/keyrings/cloudstack.gpg > /dev/null
echo deb [signed-by=/etc/apt/keyrings/cloudstack.gpg] http://download.cloudstack.org/ubuntu jammy 4.18 > /etc/apt/sources.list.d/cloudstack.list
 apt update
 
# install cloudstack management server software
apt install -y cloudstack-management

# install mysql database server
apt install -y mysql-server

cat > /etc/mysql/conf.d/cloudstack.cnf << EOF
[mysqld]

server_id = 1
sql-mode="STRICT_TRANS_TABLES,NO_ENGINE_SUBSTITUTION,ERROR_FOR_DIVISION_BY_ZERO,NO_ZERO_DATE,NO_ZERO_IN_DATE,NO_ENGINE_SUBSTITUTION"
innodb_rollback_on_timeout=1
innodb_lock_wait_timeout=600
max_connections=350
log-bin=mysql-bin
binlog-format = 'ROW'
EOF

systemctl restart mysql

# mysql -u root
# mysql> ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'SetRootPasswordHere';
# mysql> exit
mysql_secure_installation # note this is interactive

cloudstack-setup-databases cloud:Tbiwtts4U@localhost --deploy-as=root:Tbiwtts4U   -m Tbiwtts4U -k Tbiwtts4U -i 192.168.0.3

cloudstack-setup-management
```

# Prepare the System VM Template

```
# temporarily mount the nfs shares so we can install tye system vm templates in them
mkdir -p /mnt/secondary
mount -t nfs media:/export/secondary /mnt/secondary
/usr/share/cloudstack-common/scripts/storage/secondary/cloud-install-sys-tmplt -m /mnt/secondary -u http://download.cloudstack.org/systemvm/4.18/systemvmtemplate-4.18.0-kvm.qcow2.bz2 -h kvm -s Tbiwtts4U -F
umount /mnt/secondary
rmdir /mnt/secondary
```

# Host KVM Installation

If installing a new/second host, need to repeat steps to configure network, setup os, configure NTP and configure the cloudstack package repository (don't need to install the management packages).

```
apt install -y qemu-kvm cloudstack-agent

# cloudstack libvirtd configurations
sed -i 's/#guest.cpu.mode=.*/guest.cpu.mode=host-model/g' /etc/cloudstack/agent/agent.properties
sed -i 's/#vnc_listen =/vnc_listen =/g' /etc/libvirt/qemu.conf
cat >> /etc/libvirt/libvirtd.conf << EOF

# cloudstack libvirtd configuration
listen_tls = 0
listen_tcp = 1
tls_port = "16514"
tcp_port = "16509"
auth_tcp = "none"
mdns_adv = 0
EOF

sed -i 's/LIBVIRTD_ARGS=""/LIBVIRTD_ARGS="--listen"/g' /etc/default/libvirtd

# disable apparmor configs
ln -s /etc/apparmor.d/usr.sbin.libvirtd /etc/apparmor.d/disable/
ln -s /etc/apparmor.d/usr.lib.libvirt.virt-aa-helper /etc/apparmor.d/disable/
apparmor_parser -R /etc/apparmor.d/usr.sbin.libvirtd
apparmor_parser -R /etc/apparmor.d/usr.lib.libvirt.virt-aa-helper

systemctl mask libvirtd.socket libvirtd-ro.socket libvirtd-admin.socket libvirtd-tls.socket libvirtd-tcp.socket

systemctl restart libvirtd
systemctl restart cloudstack-agent


# can copy managment key to use instead of root password in management gui
cat /var/lib/cloudstack/management/.ssh/id_rsa.pub >> /root/.ssh/authorized_keys

```

The host kvm machines need additional bridge defined?

```
cat > /etc/netplan/01-netcfg.yaml << EOF
network:
  version: 2
  renderer: networkd
  ethernets:
    eno1:
      dhcp4: false
      dhcp6: false
      optional: true
      mtu: 1500
  vlans:
    eno1.739:
      id: 739
      link: eno1
      dhcp4: false
  bridges:
    cloudbr0:
      addresses: [192.168.0.4/24]
      routes:
      - to: default
        via: 192.168.0.1
      nameservers:
        addresses: [8.8.8.8,8.8.4.4]
      interfaces: [eno1]
      dhcp4: false
      dhcp6: false
      parameters:
        stp: true
        forward-delay: 0
    cloudbr1:
      dhcp4: false
      interfaces: [eno1.739]
EOF
```

# TODO Task List

- Learn about kubernets use on cloudstack
- Figure out how to use L2 and Shared networks?
- Make management ui session timeout longer
- Update management ui logo again
- Add 3rd host and/or upgrade memory on cloud2
- Debug console problems for  ubuntu 22.04.  Does another server image work ok?  Could test the default CentOS one first for this.
- Try vpk images again.
- Add a windows server image?
- Try creating a template from an existing virtual machine.  Use it to have a presetup server?
- Test GPU setup/usage?  Could add kluge as an agent and try setting up using its nvidia card.  Also that spare nvidia card in the lab, if we
  have a machine with suitable slot we could try putting it in there and using it.
- Setup ansible configurations / deploy for home cloudstack to try and automate it
- console system server seems to be having high cpu load, why?

# tlc cloudstack tasks

- Identify separate machines and switch to do initial test configurations
- Replace 2 new switches.  Reuse old switches for test setups?
- Hardware drive order/replacement issues. Identify list and request purchases.
- Fix all broken compute nodes.  Pull any with hardware faults and reorder holes.  Redistribute any recovered ram and hard drives.
- Rewire all rack network cabeling.  Check bad port dell switch issue.
- Upgrade all compute nodes.  But only if not immediately deciding to redo as a cloudstack.

Major decision:

1. Either stick with openstack and try and upgrade server/block and all compute nodes.  Try and upgrade to most recent version of openstack and use ubuntu 22.04 server installs.
2. Move to cloudstack most recent version.


# Self signed keys for Console Access

Working with templates implies that, if you use SSL certification for console proxy, you have ability to upload local files to ftemplates/iso.
- Uisng a SSL Certificate for the Console Proxy: https://docs.cloudstack.apache.org/en/latest/adminguide/systemvm.html#using-a-ssl-certificate-for-the-console-proxy
- How to create a Self-Signed SSL Certificate for Apache in Ubuntu 22.04: https://www.digitalocean.com/community/tutorials/how-to-create-a-self-signed-ssl-certificate-for-apache-in-ubuntu-22-04
- Or also/instead use Leo's note site section on setting up ssl certificates: 

```
# Genreate private server key and certificate signing request (csr)
openssl genrsa -out server.key 4096
openssl req -new -sha256 \
         -key server.key \
         -subj "/C=US/ST=Texas/O=Commerce/CN=cloud.harter.priv" \
         -reqexts SAN \
         -extensions SAN \
         -config <(cat /etc/ssl/openssl.cnf <(printf "[SAN]\nsubjectAltName=DNS:consoleproxy.cloud.harter.priv")) \
         -out server.csr
		 
# Self sign using our own root aurhority key to create server certificate
openssl genrsa -des3 -out rootCA.key 4096
openssl req -x509 -new -subj "/C=US/ST=Texas/O=Commerce/CN=harter.priv" -nodes -key rootCA.key -sha256 -days 1024 -out rootCA.crt
openssl x509 -req -in server.csr -CA rootCA.crt -CAkey rootCA.key -CAcreateserial -out server.crt -days 500 -sha256
openssl x509 -in server.crt -text -noout

# convert to PKC formats required by cloudstack
cat server.key server.crt rootCA.crt > combined.crt
openssl pkcs12 -in combined.crt -export -out combined.pkcs12
keytool -importkeystore -srckeystore combined.pkcs12 -srcstoretype PKCS12 -destkeystore /etc/cloudstack/management/ssl_keystore.pkcs12 -deststoretype pkcs12
openssl pkcs8 -topk8 -in server.key -out server.pkcs8.encrypted.key
openssl pkcs8 -in server.pkcs8.encrypted.key -out server.pkcs8.key

```
This didn't work.  The following works to generate a simple keystore that
will allow https/ssl access on the cloudstack ui management.

```
# keytool -keystore cloud.jks -alias cloudkey -keyalg RSA -keysize 2048 -sigalg SHA256withRSA -genkey -validity 3650

# cat server.properties
https.enable=true
https.port=8443
https.keystore.password=Tbiwtts4U

# systemctl restart cloudstack-management
```

Second attempt.  The first attempt above was for getting console proxy over ssl.
Here I am solely going to focus on creating a self signed certificate so that we
can enable https access to the openstack management ui.

```
# Again generate private server key and certificate signing request (csr)
openssl genrsa -out cloudstack.key 4096
openssl req -new -sha256 \
         -key cloudstack.key \
         -subj "/CN=Cloudstack Admin/OU=Harter Cloud/O=Harter Hours/C=US/ST=Texas/L=Commerce/CN=harter.priv" \
         -out cloudstack.csr

# now we create a root authority to self sign with
openssl genrsa -des3 -out cloudstack-rootCA.key 4096

openssl req -x509 -new \
          -subj "/CN=Cloudstack Admin/OU=Harter Cloud/O=Harter House/C=US/ST=Texas/L=Commerce/CN=*.harter.priv" \
		  -nodes \
		  -key cloudstack-rootCA.key \
		  -sha256 \
		  -days 1024 \
		  -out cloudstack-rootCA.crt
		  
openssl x509 -req -in cloudstack.csr -CA cloudstack-rootCA.crt -CAkey cloudstack-rootCA.key -CAcreateserial -out cloudstack.crt -days 3650 -sha256

openssl x509 -in cloudstack.crt -text -noout


# now create the jks keystore file with these certificates/keys?
cat cloudstack.key cloudstack.crt cloudstack-rootCA.crt > cloudstack.pem

keytool -keystore cloudstack.jks -alias cloudstack -importcert -file cloudstack.crt
keytool -certreq -keystore cloudstack.jks -alias cloudstack > cloudstack.csr


keytool -keystore cloudstack.jks -alias cloudstack -keyalg RSA -keysize 2048 -sigalg SHA256withRSA -genkey -validity 3650
keytool -keystore cloudstack.jks -certreq -alias cloudstack -keyalg RSA -file cloudstack.csr
keytool -import -keystore cloudstack.jks -file cloudstack-rootCA.crt -alias cloudstack-rootCA
keytool -import -keystore cloudstack.jks -file cloudstack.crt -alias cloudstack
```

Another attempt

```
# generate a key for a testing root certificate authority
openssl genrsa -des3 -out cloudstack-rootCA.key 4096

# now generate the root CA signiging certificate, make sure that the name includes wildcard *.harter.priv?
openssl req -x509 -new \
          -subj "/CN=Cloudstack Admin/OU=Harter Cloud/O=Harter House/C=US/ST=Texas/L=Commerce/CN=*.harter.priv" \
		  -nodes \
		  -key cloudstack-rootCA.key \
		  -sha256 \
		  -days 1024 \
		  -out cloudstack-rootCA.crt

# now we create the jks keystore that cloudstack wants to use, starting with a private key
# need to set the keystore password here, which is needed in the server.config file
# and interactively set the subject.  Question, can we pass this in for ansible
# configuration?  Should be able to...
root@cloud01:/etc/cloudstack/management# keytool -keystore cloudstack.jks -alias cloudstack -keyalg RSA -keysize 2048 -sigalg SHA256withRSA -genkey -validity 3650
Enter keystore password:  
Re-enter new password: 
What is your first and last name?
  [Unknown]:  cloud01.harter.priv
What is the name of your organizational unit?
  [Unknown]:  Harter Cloud
What is the name of your organization?
  [Unknown]:  Harter House
What is the name of your City or Locality?
  [Unknown]:  Commerce
What is the name of your State or Province?
  [Unknown]:  Texas
What is the two-letter country code for this unit?
  [Unknown]:  US
Is CN=cloud01.harter.priv, OU=Harter Cloud, O=Harter House, L=Commerce, ST=Texas, C=US correct?
  [no]:  yes

# we can now export a certificate request to be signed by our own testing root CA
keytool -keystore cloudstack.jks -certreq -alias cloudstack -keyalg RSA -file cloudstack.csr

# sign the key with our rootCA
openssl x509 -req -in cloudstack.csr -CA cloudstack-rootCA.crt -CAkey cloudstack-rootCA.key -CAcreateserial -out cloudstack.crt -days 3650 -sha256

# it is then important that we import the root certificate and this server certificate into the keystore that is visible to the cloudstack management https UI
keytool -import -keystore cloudstack.jks -file cloudstack-rootCA.crt -alias cloudstack-rootCA
keytool -import -keystore cloudstack.jks -file cloudstack.crt -alias cloudstack

# it is important that both of these certificates are now in the keystore being used by cloudstack, e.g. list them out to check
root@cloud01:/etc/cloudstack/management# keytool -list -keystore cloudstack.jks
Enter keystore password:  
Keystore type: PKCS12
Keystore provider: SUN

Your keystore contains 2 entries

cloudstack, May 13, 2023, PrivateKeyEntry, 
Certificate fingerprint (SHA-256): C5:BD:B1:0E:25:C1:10:67:A7:7C:5B:7A:6F:03:B2:6E:7F:A5:1C:76:13:51:D2:1F:3E:AD:DA:B7:83:56:C5:19
cloudstack-rootca, May 13, 2023, trustedCertEntry, 
Certificate fingerprint (SHA-256): 59:A7:73:75:83:3F:74:2A:B0:FD:F8:DA:C3:9D:71:BB:23:3B:20:D9:20:76:AC:CD:32:07:BA:52:5B:D9:D7:25


# Now on an ubuntu system, we can ad our testing CA authority to the system, so that it will validate ssl signing requests
# not sure if having both the root and the server certificate is needed?
cp cloudstack-rootCA.crt /usr/local/share/ca-certificates/
update-ca-certificates

# now update the server.properties file in /etc/cloudstack/management and restart the cloudstack-management service
cat server.properties
https.enable=true
https.port=8443
https.keystore=/etc/cloudstack/management/cloudstack.jks
https.keystore.password=KeystorePasswordYouSetWhenCreatingKeystore

systemctl restart cloudstack-management.service

```

Trying to simplify.  Can we simply use a single self signed certificate?

```
# generate a key and a self signed certificate
openssl genrsa -des3 -out cloudstack.key 4096

openssl req -x509 -new \
          -subj "/CN=cloud01.harter.priv/OU=Harter Cloud/O=Harter House/C=US/ST=Texas/L=Commerce/CN=" \
		  -nodes \
		  -key cloudstack.key \
		  -sha256 \
		  -days 1024 \
		  -out cloudstack.crt

# convert/combine the certificate and private key to PKCS12 format.  This format has both the key
# and certificate combined in a binary file format
openssl pkcs12 -export -i cloudstack.crt -inkey cloudstack.key -name cloudstack -out cloudstack.p12

# now this file, when imported, will import the key with it to the keystore?
keytool -importkeystore -srckeystore cloudstack.p12 -srcstoretype PKCS12 -dstkeystore cloudstack.jks 

# and have to import the certificate by itself for some reason?
keytool -import -trustcacerts -file cloudstack.crt -keystore cloudstack.jks -alias cloudstack

```

This mostly seems to be working.  However there is still an ssl/tls verification error.

Modify the cloud monkey admin config like the following:

```
root@cloud01:~# cat .cmk/config
prompt       = 🐱
asyncblock   = true
timeout      = 1800
output       = json
verifycert   = true
profile      = localcloud
autocomplete = true

[localcloud]
url       = https://cloud01.harter.priv:8443/client/api
username  = admin
password  = 
domain    = /
apikey    = ezAc1E8jIVtQ58KZgL0ImkjSjljiuzd9IqsrJ5k18eQTZizr3TsCFxofUxtpSZkZ-IompwbmDYNbqoAkVYx8gg
secretkey = XTPv4yr5zKrslfjCk1MrPwZOqMFVmkYHYkI4L86A5deqSGnu9WiT_X_aTg6GyML1F5gh_0_E8g1anDE5Ss2QYg

```

We went into the cloudstack UI and generated teh apikey and secret key from the users/admin
interface.  We then updated the config file as shown to use the https/ssl interface and
the new apikey and secret key.  The result we get is:

```
(localcloud) 🐱 > list users
🙈 Error: Get "https://cloud01.harter.priv:8443/client/api?apiKey=ezAc1E8jIVtQ58KZgL0ImkjSjljiuzd9IqsrJ5k18eQTZizr3TsCFxofUxtpSZkZ-IompwbmDYNbqoAkVYx8gg&command=listUsers&response=json&signature=vjWy0KjWh02Cbvy6%2FQNHDKnYaR0%3D": tls: failed to verify certificate: x509: certificate relies on legacy Common Name field, use SANs instead

```

According to here: 
https://stackoverflow.com/questions/64814173/how-do-i-use-sans-with-openssl-instead-of-common-name
we need to generate the certificate including the SANs (whatever that is).  We can
generate these still with openssl certificate signing/creation like this:

```
 openssl req -x509 -new -subj "{{ subject }}" -addext "subjectAltName = DNS:cloud01.harter.priv" -nodes -key {{ key }} -sha256 -days 3560 -passin pass:{{ keystore_pass }} -out {{ certificate }}
```

Notice the added `addext` and `subjectAltName`.  Using a certificate with this field 
successfully allows us to (finally) connect to the https/ssl api with our
self signed certificate.

- This works for cloud monkey access to https/ssl
- But still get a 401 response from ansible/cs
- Also still get potential security risk error in Firefox even adding the pem to the list
  of root authorities.  The error message there is:
  
'''
The server uses a certificate with a basic constraints extension identifying it as a certificate authority. For a properly-issued certificate, this should not be the case.
'''

Maybe the basic constraints (CA=) is the issue, as indicated here:

https://stackoverflow.com/questions/59738140/why-is-firefox-not-trusting-my-self-signed-certificate

and here:

https://wiki.mozilla.org/SecurityEngineering/x509Certs

Try again to generate the certificate, this time we remove the basic CA constraint:

```
subject: "/OU=Harter Cloud/O=Harter House/C=US/ST=Texas/L=Commerce"

openssl req -x509 -new -subj "{{ subject }}" -addext "subjectAltName = DNS:cloud01.harter.priv" -nodes -key {{ key }} -sha256 -days 3560 -passin pass:{{ keystore_pass }} -out {{ certificate }}
```


# Increase Management Console Timeout

Found on Leo's Note site on cloudstack setup: https://leo.leung.xyz/wiki/CloudStack

```
vi /etc/cloudstack/management/server.properties
session.timeout=60

systemctl restart cloudstack-management
```

# Cloudstack management gui logo and branding

Customizing the cloudstack UI: https://www.shapeblue.com/customising-the-cloudstack-ui/

Edit file:

/etc/cloudstack/management/config.json

to change settings.  The logo and banner are in the `assets` subfolder found here:

/usr/share/cloudstack-management/webapp/assets

Restart the management console after changes to see them.

