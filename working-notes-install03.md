# Install 03 Cloudstack 4.18 CentOs 7 (05/05/2023)

# Prepare the Operating System
- Install Centos 7 minimal install (the quick install suggested distribution)
- Partition disk 5gb /boot 16gb swap, rest LVM volume with root partition

```
[root@localhost ~]# df -h
Filesystem               Size  Used Avail Use% Mounted on
devtmpfs                 7.8G     0  7.8G   0% /dev
tmpfs                    7.8G     0  7.8G   0% /dev/shm
tmpfs                    7.8G  8.8M  7.8G   1% /run
tmpfs                    7.8G     0  7.8G   0% /sys/fs/cgroup
/dev/mapper/centos-root  277G  1.3G  276G   1% /
/dev/sda1                5.1G  156M  5.0G   3% /boot
tmpfs                    1.6G     0  1.6G   0% /run/user/0
[root@localhost ~]# swapon
NAME      TYPE      SIZE USED PRIO
/dev/dm-1 partition  16G   0B   -2
```

# Configuring the network

```
yum -y upgrade
yum install bridge-utils net-tools -y

em1_uuid=`nmcli connection show em1 | grep connection.uuid | awk '{print $2}'`

cat > /etc/sysconfig/network-scripts/ifcfg-em1 << EOF
TYPE=Ethernet
BOOTPROTO=none
DEFROUTE=yes
NAME=em1
UUID=${em1_uuid}
DEVICE=em1
ONBOOT=yes
BRIDGE=cloudbr0
MTU=1550
EOF

cat > /etc/sysconfig/network-scripts/ifcfg-cloudbr0 << EOF
DEVICE=cloudbr0
TYPE=Bridge
ONBOOT=yes
BOOTPROTO=static
IPV6INIT=no
IPV6_AUTOCONF=no
DELAY=5
IPADDR=192.168.0.3
GATEWAY=192.168.0.1
NETMASK=255.255.255.0
DNS1=8.8.8.8
DNS2=8.8.4.4
STP=yes
USERCTL=no
NM_CONTROLLED=no
MTU=1550
EOF

cat > /etc/hosts << EOF
127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4
::1         localhost localhost.localdomain localhost6 localhost6.localdomain6
192.168.0.2 media.harter.priv media
192.168.0.3 cloud.harter.priv cloud
192.168.0.4 cloud2.harter.priv cloud2 
EOF

systemctl disable NetworkManager
systemctl stop NetworkManager
systemctl enable network
reboot # just to ensure network settings are configured correctly
```

The following is network configuration on management server after network setup.

```
[root@cloud ~]# hostname --fqdn
cloud.harter.priv
[root@cloud ~]# ip addr
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host 
       valid_lft forever preferred_lft forever
2: em1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1550 qdisc pfifo_fast master cloudbr0 state UP group default qlen 1000
    link/ether 18:03:73:c5:91:89 brd ff:ff:ff:ff:ff:ff
    inet6 fe80::1a03:73ff:fec5:9189/64 scope link 
       valid_lft forever preferred_lft forever
3: cloudbr0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1550 qdisc noqueue state UP group default qlen 1000
    link/ether 18:03:73:c5:91:89 brd ff:ff:ff:ff:ff:ff
    inet 192.168.0.3/24 brd 192.168.0.255 scope global cloudbr0
       valid_lft forever preferred_lft forever
    inet6 fe80::1a03:73ff:fec5:9189/64 scope link 
       valid_lft forever preferred_lft forever
[root@cloud ~]# ifconfig
cloudbr0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1550
        inet 192.168.0.3  netmask 255.255.255.0  broadcast 192.168.0.255
        inet6 fe80::1a03:73ff:fec5:9189  prefixlen 64  scopeid 0x20<link>
        ether 18:03:73:c5:91:89  txqueuelen 1000  (Ethernet)
        RX packets 174  bytes 23631 (23.0 KiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 98  bytes 13199 (12.8 KiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

em1: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1550
        inet6 fe80::1a03:73ff:fec5:9189  prefixlen 64  scopeid 0x20<link>
        ether 18:03:73:c5:91:89  txqueuelen 1000  (Ethernet)
        RX packets 192  bytes 28331 (27.6 KiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 127  bytes 15963 (15.5 KiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
        device interrupt 20  memory 0xe1500000-e1520000  

lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536
        inet 127.0.0.1  netmask 255.0.0.0
        inet6 ::1  prefixlen 128  scopeid 0x10<host>
        loop  txqueuelen 1000  (Local Loopback)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

```

# Continue OS Configration

```
# disable SELinux
setenforce 0
sed -i 's/SELINUX=enforcing/SELINUX=permissive/g' /etc/selinux/config

# setup time sync using chrony
timedatectl set-timezone America/Chicago
yum install chrony -y
timedatectl set-ntp true
systemctl start chronyd
systemctl enable chronyd

# install nfs packages, though is this needed if just using nfs client?
yum -y install nfs-utils
sed -i 's/#Domain = local.domain.edu/Domain = harter.priv/g' /etc/idmapd.conf
cat >> /etc/sysconfig/nfs << EOF

# cloudstack nfs client/server? port settings
LOCKD_TCPPORT=32803
LOCKD_UDPPORT=32769
MOUNTD_PORT=892
RQUOTAD_PORT=875
STATD_PORT=662
STATD_OUTGOING_PORT=2020
EOF

# disable firewall
systemctl stop firewalld
systemctl disable firewalld

# start nfs services
# systemctl enable nfs
# systemctl start nfs
systemctl enable rpcbind
systemctl start rpcbind
```

```
[root@cloud ~]# timedatectl
      Local time: Wed 2023-05-03 13:34:19 CDT
  Universal time: Wed 2023-05-03 18:34:19 UTC
        RTC time: Wed 2023-05-03 18:34:19
       Time zone: America/Chicago (CDT, -0500)
     NTP enabled: yes
NTP synchronized: yes
 RTC in local TZ: no
      DST active: yes
 Last DST change: DST began at
                  Sun 2023-03-12 01:59:59 CST
                  Sun 2023-03-12 03:00:00 CDT
 Next DST change: DST ends (the clock jumps one hour backwards) at
                  Sun 2023-11-05 01:59:59 CDT
                  Sun 2023-11-05 01:00:00 CST

```

# Management Server Installation

```
# add cloustack repository
cat > /etc/yum.repos.d/cloudstack.repo << 'EOF'
[cloudstack]
name=cloudstack
baseurl=http://download.cloudstack.org/centos/$releasever/4.18/
enabled=1
gpgcheck=0
EOF

# install and configure mysql database
yum -y install wget

wget http://repo.mysql.com/mysql-community-release-el7-5.noarch.rpm
rpm -ivh mysql-community-release-el7-5.noarch.rpm

wget http://repo.mysql.com/mysql80-community-release-el7-5.noarch.rpm
rpm -ivh mysql80-community-release-el7-5.noarch.rpm

yum -y install mysql-server

cat > /etc/my.cnf.d/cloudstack.cnf << EOF
[mysqld]
# cloudstack specific settings
server-id=source-01
innodb_rollback_on_timeout=1
innodb_lock_wait_timeout=600
max_connections=350
log-bin=mysql-bin
binlog-format = 'ROW'
EOF

systemctl enable mysqld
systemctl start mysqld


```
