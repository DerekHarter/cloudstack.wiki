# Install 01 Cloudstack 4.17 Ubuntu 22.04 (05/04/2023)

# Prepare the Operating System
- Ubuntu 22.04 LTS server
- Set root partition to use whole disk

```
root@cloud:~# df -h
Filesystem                         Size  Used Avail Use% Mounted on
tmpfs                              1.6G  1.3M  1.6G   1% /run
/dev/mapper/ubuntu--vg-ubuntu--lv  291G  6.8G  269G   3% /
tmpfs                              7.8G     0  7.8G   0% /dev/shm
tmpfs                              5.0M     0  5.0M   0% /run/lock
/dev/sda2                          2.0G  130M  1.7G   8% /boot
tmpfs                              1.6G  4.0K  1.6G   1% /run/user/1000
tmpfs                              1.6G  4.0K  1.6G   1% /run/user/0
root@cloud:~# swapon
NAME      TYPE SIZE USED PRIO
/swap.img file   4G   0B   -2

```

# Configuring the network

```
# Do the usual to make sure all package up to date
apt update
apt upgrade
apt dist-upgrade
apt autoremove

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

The following is network configuration on management server after network setup.


```
root@cloud:~# hostname --fqdn
cloud.harter.priv
root@cloud:~# 
root@cloud:~# ip addr
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host 
       valid_lft forever preferred_lft forever
2: eno1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1550 qdisc fq_codel master cloudbr0 state UP group default qlen 1000
    link/ether 18:03:73:c5:91:89 brd ff:ff:ff:ff:ff:ff
    altname enp0s25
3: cloudbr0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1550 qdisc noqueue state UP group default qlen 1000
    link/ether c2:60:d7:51:b6:a5 brd ff:ff:ff:ff:ff:ff
    inet 192.168.0.3/24 brd 192.168.0.255 scope global cloudbr0
       valid_lft forever preferred_lft forever
    inet6 fe80::c060:d7ff:fe51:b6a5/64 scope link 
       valid_lft forever preferred_lft forever
root@cloud:~# ifconfig
cloudbr0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1550
        inet 192.168.0.3  netmask 255.255.255.0  broadcast 192.168.0.255
        inet6 fe80::c060:d7ff:fe51:b6a5  prefixlen 64  scopeid 0x20<link>
        ether c2:60:d7:51:b6:a5  txqueuelen 1000  (Ethernet)
        RX packets 392  bytes 49967 (49.9 KB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 240  bytes 27257 (27.2 KB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

eno1: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1550
        ether 18:03:73:c5:91:89  txqueuelen 1000  (Ethernet)
        RX packets 399  bytes 57560 (57.5 KB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 296  bytes 31905 (31.9 KB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
        device interrupt 20  memory 0xe1500000-e1520000  

lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536
        inet 127.0.0.1  netmask 255.0.0.0
        inet6 ::1  prefixlen 128  scopeid 0x10<host>
        loop  txqueuelen 1000  (Local Loopback)
        RX packets 19  bytes 2127 (2.1 KB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 19  bytes 2127 (2.1 KB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

```

# Continue OS Configuration

```
timedatectl set-timezone America/Chicago
apt install -y systemd-timesyncd
systemctl enable systemd-timesyncd
systemctl start systemd-timesyncd
timedatectl set-ntp on
```

# Management Server Installation

```
# configure cloudstack package repository
 wget -qO- http://download.cloudstack.org/release.asc | gpg --dearmor | sudo tee /etc/apt/keyrings/cloudstack.gpg > /dev/null
echo deb [signed-by=/etc/apt/keyrings/cloudstack.gpg] http://download.cloudstack.org/ubuntu jammy 4.17 > /etc/apt/sources.list.d/cloudstack.list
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
# ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'SetRootPasswordHere';
exit
mysql_secure_installation # note this is interactive

cloudstack-setup-databases cloud:Tbiwtts4U@localhost --deploy-as=root:Tbiwtts4U   -m Tbiwtts4U -k Tbiwtts4U -i 192.168.0.3

cloudstack-setup-management
```

# Prepare the System VM Template

```
# temporarily mount the nfs shares so we can install tye system vm templates in them
mkdir -p /mnt/secondary
mount -t nfs media:/export/secondary /mnt/secondary
/usr/share/cloudstack-common/scripts/storage/secondary/cloud-install-sys-tmplt -m /mnt/secondary -u http://download.cloudstack.org/systemvm/4.17/systemvmtemplate-4.17.2-kvm.qcow2.bz2 -h kvm -s Tbiwtts4U -F
umount /mnt/secondary
rmdir /mnt/secondary
```

# Host KVM Installation

If installing a new/second host, need to repeat steps to configure network, setup os, configure NTP and configure the cloudstack package repository (don't need to install the management packages).

```
apt install -y qemu-kvm cloudstack-agent

# cloudstack libvirtd configurations
sed -i 's/# guest.cpu.mode=.*/guest.cpu.mode=host-model/g' /etc/cloudstack/agent/agent.properties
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


# Issue: Add Host cloud2 not succeeding

Start of sequence to add host in log looks like following:

```
2023-05-03 21:41:43,573 DEBUG [c.c.a.ApiServlet] (qtp1648001170-22:ctx-1ed0ea27) (logid:4ed66273) ===START===  192.168.0.9 -- POST  command=addHost&response=json

PROPS_FILE="$1"
KS_PASS="$2"
KS_FILE="$3"
MODE="$4"
CERT_FILE="$5"
CERT=$(echo "$6" | tr '^' '\n' | tr '~' ' ')
CACERT_FILE="$7"
CACERT=$(echo "$8" | tr '^' '\n' | tr '~' ' ')
PRIVKEY_FILE="$9"
PRIVKEY=$(echo "${10}" | tr '^' '\n' | tr '~' ' ')


/usr/share/cloudstack-common/scripts/util/keystore-cert-import /etc/cloudstack/agent/agent.properties tOyHjDCxWNq53PuN /etc/cloudstack/agent/ ssh? /etc/cloudstack/agent/cloud.csr


/usr/share/cloudstack-common/scripts/util/keystore-cert-import /etc/cloudstack/agent/agent.properties  tOyHjDCxWNq53PuN /etc/cloudstack/agent/cloud.jks ssh /etc/cloudstack/agent/cloud.crt
```

Issue seems to be that setting mtu to 1550 causes ssh to hang.  cloudstack uses ssh
to send commands when setting up the host agent.  See following:

https://serverfault.com/questions/210408/cannot-ssh-debug1-expecting-ssh2-msg-kex-dh-gex-reply
