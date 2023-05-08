# Install 0 Cloudstack 4.12 CentOS 7 (2021)

First set of notes setting up a cloudstack cloud on house network.  I have forgotten the exact version, I believe it was 4.12
(the link below only goes to latest, but it was older).  When attempting to upgrade to 4.16 the management server got
borked, so had to restart with a clean install.

# Installation 

[Quick Installation Guide](http://docs.cloudstack.apache.org/en/latest/quickinstallationguide/qig.html)

## CentOS 7 Configuration

When installing CentOS, disable network.  I have been choosing the virtual host manager install.
Then on first boot disable the NetworkManager.

```
# systemctl stop NetworkManager
# systemctl disable NetworkManager
```

When NetworkManager is running it seems to configure em1, and the
described setup of the bridge and static routing doesn't work.  Once
stopped, use the `ifcfg-em1` and `ifcfg-cloudbr0` settings for network
as shown.


## Cloud Stack configuration

**Zone Details**

| Name:         | Zone 1      |
| IPv4 DNS1:    | 8.8.8.8     |
| IPv4 DNS2:    | 8.8.4.4     |
| Internal DNS1 | 8.8.8.8     |
| Internal DNS2 | 8.8.4.4     |
| Hypervisor:   | kvm         |
| Guest CIDR    | 10.1.1.0/24 |
|               |             |

**Network**

**Public traffic**

These are the IP addresses that can be given to guests to get internet access.

| Gateway: | 192.168.0.1   |
| Netmask: | 255.255.255.0 |
| VLAN/VNI | 1             |
| Start IP | 192.168.0.200 |
| End IP   | 192.168.0.224 |
|          |               |

**Pod**

These are IP reserved for cloudstack system VMs.

| Pod name:                 | Pod1          |
| Gateway:                  | 192.168.0.1   |
| Netmask:                  | 255.255.255.0 |
| Start reserved system IP: | 192.168.0.225 |
| End reserved system IP:   | 192.168.0.254 |
|                           |               |

**Guest Traffic**

I choose vlan range from 1 to 1, not sure what we need here.

**Cluster**

| Name: | Cluster1 |
|       |          |

**IP Address Host**

| Host Name: | 192.168.0.3   |
| Username:  | root          |
| Password:  | root password |
|            |               |

**Primary Storage**

We want to change these eventually to use the openmediavault NFS shares.

| Name:     | Primary1        |
| Protocol: | NFS             |
| Server:   | 192.168.0.3     |
| Path:     | /export/primary |
|           |                 |


**Secondary Storage**

| Provider: | NFS               |
| Name:     | Secondary1        |
| Server:   | 192.168.0.3       |
| Path:     | /export/secondary |
|           |                   |



# Tasks / Procedures

## Access System VM using ssh

If having problem using console, or want to log in from terminal.  Find management
server ip and from terminal do

```
# ssh -i /var/cloudstack/management/.ssh/id_rsa -p 3922 root@<Private or Link local Ip address of management server>
```


## Setup Guest Network

Configuration of Guest Network for compute/server VMs.  Would like to have a public ip address, like OpenStack assign
IP to VM.  

### Issolated guest network using DefaultIsolatedNetworkOfferingWithSourceNATService

To allow VMs a outside internet connection: 

- Use something other than home 192.168.0.0/24 CIDR, for example 10.1.1.0/24
- Set up egress rules on 
- Will perform NAT and allow network access.



# References

- [Apache CloudStack: No Templates showing when adding instances](https://stackoverflow.com/questions/42704388/apache-cloudstack-no-templates-showing-when-adding-instance)
- [Apache CloudStack on Ubuntu with x86_64 KVM](https://rohityadav.cloud/blog/cloudstack-kvm/)



# SSH Key Pairs

cloud-test

-----BEGIN RSA PRIVATE KEY-----
MIIEowIBAAKCAQEAns7lzYO9IYGrHaRig0GNnCD/MSx3hXc+sf2+sdVXOmbmPWWZ
vsRbgtKDZNutcjFxzm5ez/yGCXPE94/XOJGVkhLjNxSvGv67O3xvttumYVTW06HN
2tXEOs8/XLTVG5LyWRMNjzh0Y9cGWN9QNMEribInfuPyspROqiTCgSU1dIEZJs8J
0aaIM17BMMZwqQ4H+a+aTbu95H2fAAxGC9/n02M8N/tbLk71a3K9D6u19eL+UGoV
uJaRSl/zHNDFnw3tnWcpTrOimCZ38irPrnFVznfNabCGRZhgZVpoIWptGs89OxKR
kSjIKrRTJnQnCGtuuDfHr7SxMoJM25w32Ixs5wIDAQABAoIBAQCMbagH81ZrKp6F
t7blGjJ+vS7r7MZD3w4xlo/p8R0RJ6yw3gb2Cexh4oUNyrO1JsPcJvzwLfzYnuat
gyRtgU8hvFHvgvrUhCxMjdy7db/KkZrlyU6fFChRWLJO6BkKKQbkfVSgMOu63Ylf
TRk/jRFS0ZbbPfZ+s2ZcTeUxDhYWzivjYB+hgJxsOEXGHR5u2BUPzJDdDBlLpnpx
CFLOVVF0tovtcIEyYPt4bMlktGvBZS4zizcoGbi6n/vs9KhnqXoeY3AfV3l/tgfs
6bsNI71GwXfX7bA6pzTNkpSiToJPMWgW/TT546n6ma7x8pFKJlyQ7nKKC51hMe8T
AkHFawoBAoGBANvMBLoge3OU4W8DWCKJafTpyXWEL846cK4VjKQ8kwdMNmdCngjY
qIK2fbu83l2RXJAMG/oTJ0eNzceNkw/kcF0QmM0+VS4icKXCVjCI1fut1olMpvt0
sfJOrhuNDjB0+YtWSmo15vzlGTN4luaAl0PJevQz+Vw3ZoDcKhiL31jvAoGBALj3
OI67D/LrTAx+svw5aPgrULmYXgmRvOfD5UB0gyjb9G1TPgRKwYcXcoX7T5rgR711
qxMUU5QAUFbCDosOFEw9O2yXMPgadyphpu1/8K++iGSnr3X/3nIYnpPfjI+io0S6
WddjEHFgKkcRF1YIE+QCVneiMHw40IW4jHboZXuJAoGAD1LM7ZEAKlGx2cR464d6
/Jkj825wysbmPizAbl7OvU6B6HcLf4BjVyGT6HfFZO6SbnR5qtiU/3cSZpwnKY96
ifJzRLPYymuaQOQokB+qE27OKypN5e//y+3SU5dk6tns39r3Oypg3Ta3qA/7LTy/
zvkH+mh5NQWjvs4anTV7L78CgYBFZGJwkddy8DmwulvV6ofqCv4XEwW8m1N+s+yv
GMcYLiTuWvt6Sr1+PBq4D0eXOCtR9fI/jzGn5dI+KkGgg6Cz1YkUvUge3Hb2jHo+
we//TwEGmi5mm57NuVTM72JhhMeyAiOwfbbuggB6dvwFR7SGpyXfbha4k+wPLuRr
u9ZO2QKBgFxsYpB+BNddIPry/xteMc7alRAEpUkUQtvz5OrL2DOPQHxxbxXUZqaf
CmHadKEchsqtSMQvidC5jMx2FsB/EtUOQdM/kol9LHQa5A4NshAe5Rmrz0rVNFlS
smAfjLDNmdu7jyjiwmUAl+CH9dkAc3x/drTNlwk67YacscK9tGnd
-----END RSA PRIVATE KEY-----


# Plex Media Server installation notes

## References

- [How to Install Plex Media Server on Ubuntu 20.04 LTS Server/Desktop](https://www.linuxbabe.com/ubuntu/install-plex-media-server-ubuntu-20-04)

## Notes

Tried recommendation to use `setfacl` for file permissions.  This seems to be a user access control list?  It did work.  Performed the following
to add user access to plex directories, and plex media server was able to scan all files fine:

```
# apt install acl
# setfacl -m u:plex:rx /media/plex
# setfacl -m u:plex:rx /media/plex/Movies
# setfacl -m u:plex:rx /media/plex/Movies/RMovies
# setfacl -m u:plex:rx /media/plex/Movies/KidsMovies
# setfacl -m u:plex:rx /media/plex/TVShows
```

I'm not sure if needed to do on all individual directories.  For example, I later forgot and added in Music, and it seemd to see it, so maybe only
top level directory needed acl set?


# nginx VM Reverse Proxy Tests

## References

- [How to Install LAMP Stack on Ubuntu 20.04 Server/Desktop](https://www.linuxbabe.com/ubuntu/install-lamp-stack-ubuntu-20-04-server-desktop)

## Notes


# Dell PowerConnect 2716

password?: 08cd91cbe786ae883f01d71a862fc3d9


# Virtual Networking

- [Introduction to Linux interfaces for virtual networking](https://developers.redhat.com/blog/2018/10/22/introduction-to-linux-interfaces-for-virtual-networking#vlan)
- [Troubleshooting Ethernet bridging on Linux](http://www.microhowto.info/troubleshooting/troubleshooting_ethernet_bridging_on_linux.html)
- [How to configure a VLAN in Linux](https://www.redhat.com/sysadmin/vlans-configuration)
- [ip command cheat sheet](https://access.redhat.com/sites/default/files/attachments/rh_ip_command_cheatsheet_1214_jcs_print.pdf)
- [Linux Set UP Routing with ip Command](https://www.cyberciti.biz/faq/howto-linux-configuring-default-route-with-ipcommand/)
- [A Beginners Guide to CloudStack Networking](https://www.shapeblue.com/a-beginners-guide-to-cloudstack-networking/)

## Notes

vnetX devices are basically "tap" devices which connect a bridge to a VM virtual
network interface.

You can find out which vnet taps are connected with which vm name on host using
following:

```
# for vm in $(virsh list | grep running | awk '{print $2}'); do echo -n "$vm:"; virsh dumpxml $vm| grep -oP "vnet\d+" ; done
r-12-VM:vnet0
vnet1
vnet2
v-2-VM:vnet3
vnet4
vnet5
s-1-VM:vnet6
vnet7
vnet8
i-2-15-VM:vnet9
i-2-17-VM:vnet10

```

In general you can get info on the kvm virtual machine using virsh dumpxml

```
[root@cloud2 dash]# virsh list
 Id    Name                           State
----------------------------------------------------
 2     i-2-19-VM                      running

[root@cloud2 dash]# virsh dumpxml i-2-19-VM

```

Not sure if there is a way to then infer which vnet tap goes to which virtual network
device in the vm.

You can dump packets on a vnet tap from the host machine.

```
# tcpdump -n -i vnet10 -vv
```


Commands to add rouuts and ip addresses by hand in a host/vm

```
# ip link set eth0 up 
# ip addr add 10.1.1.219/24 dev eth0
# ip route add default via 10.1.1.1
```

Commands to see information about vlan interfaces and bridges

```
[root@cloud2 dash]# ip --br link show
lo               UNKNOWN        00:00:00:00:00:00 <LOOPBACK,UP,LOWER_UP> 
em1              UP             18:03:73:c5:82:c9 <BROADCAST,MULTICAST,UP,LOWER_UP> 
cloudbr0         UP             18:03:73:c5:82:c9 <BROADCAST,MULTICAST,UP,LOWER_UP> 
cloud0           UNKNOWN        12:e5:68:ec:e7:f5 <BROADCAST,MULTICAST,UP,LOWER_UP> 
em1.739@em1      UP             18:03:73:c5:82:c9 <BROADCAST,MULTICAST,UP,LOWER_UP> 
brem1-739        UP             18:03:73:c5:82:c9 <BROADCAST,MULTICAST,UP,LOWER_UP> 
vnet0            UNKNOWN        fe:00:72:75:00:08 <BROADCAST,MULTICAST,UP,LOWER_UP> 

[root@cloud2 dash]# ip --br addr show
lo               UNKNOWN        127.0.0.1/8 ::1/128 
em1              UP             fe80::1a03:73ff:fec5:82c9/64 
cloudbr0         UP             192.168.0.4/24 fe80::1a03:73ff:fec5:82c9/64 
cloud0           UNKNOWN        169.254.0.1/16 fe80::10e5:68ff:feec:e7f5/64 
em1.739@em1      UP             fe80::1a03:73ff:fec5:82c9/64 
brem1-739        UP             fe80::2454:8bff:fe39:caf7/64 
vnet0            UNKNOWN        fe80::fc00:72ff:fe75:8/64 

```



# Host Settings

## cloud configuration dump

```
root@cloud ~]# ifconfig
cloud0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 169.254.0.1  netmask 255.255.0.0  broadcast 0.0.0.0
        inet6 fe80::846a:63ff:fe3c:cc42  prefixlen 64  scopeid 0x20<link>
        ether 86:6a:63:3c:cc:42  txqueuelen 1000  (Ethernet)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 8  bytes 656 (656.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

cloudbr0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 192.168.0.3  netmask 255.255.255.0  broadcast 192.168.0.255
        inet6 fe80::1a03:73ff:fec5:9189  prefixlen 64  scopeid 0x20<link>
        ether 18:03:73:c5:91:89  txqueuelen 1000  (Ethernet)
        RX packets 4543841  bytes 2087800649 (1.9 GiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 2056667  bytes 122610351 (116.9 MiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

em1: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet6 fe80::1a03:73ff:fec5:9189  prefixlen 64  scopeid 0x20<link>
        ether 18:03:73:c5:91:89  txqueuelen 1000  (Ethernet)
        RX packets 6885718  bytes 2647816144 (2.4 GiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 2057205  bytes 142619855 (136.0 MiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
        device interrupt 20  memory 0xe1500000-e1520000  

lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536
        inet 127.0.0.1  netmask 255.0.0.0
        inet6 ::1  prefixlen 128  scopeid 0x10<host>
        loop  txqueuelen 1000  (Local Loopback)
        RX packets 367223  bytes 91896835 (87.6 MiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 367223  bytes 91896835 (87.6 MiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
```

```
[root@cloud ~]# cat /etc/sysconfig/network-scripts/ifcfg-cloudbr0 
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

[root@cloud ~]# cat /etc/sysconfig/network-scripts/ifcfg-em1 
TYPE=Ethernet
BOOTPROTO=none
DEFROUTE=yes
NAME=em1
UUID=29a54577-f1bb-43b9-9bad-71481c026437
DEVICE=em1
ONBOOT=yes
BRIDGE=cloudbr0


[root@cloud ~]# cat /etc/hosts
127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4
::1         localhost localhost.localdomain localhost6 localhost6.localdomain6
192.168.0.2 media.harter.priv media
192.168.0.3 cloud.harter.priv cloud
192.168.0.4 cloud2.harter.priv cloud2 

[root@cloud ~]# cat /etc/selinux/config 

# This file controls the state of SELinux on the system.
SELINUX=permissive
#     enforcing - SELinux security policy is enforced.
#     permissive - SELinux prints warnings instead of enforcing.
#     disabled - No SELinux policy is loaded.
SELINUX=permissive
# SELINUXTYPE= can take one of three values:
#     targeted - Targeted processes are protected,
#     minimum - Modification of targeted policy. Only selected processes are protected.
#     mls - Multi Level Security protection.
SELINUXTYPE=targeted


[root@cloud ~]# cat /etc/yum.repos.d/cloudstack.repo 
[apache-cloudstack]
name=Apache CloudStack
baseurl=http://download.cloudstack.org/centos/$releasever/4.18/
enabled=1
gpgcheck=0


[root@cloud ~]# cat /etc/fstab 

#
# /etc/fstab
# Created by anaconda on Mon Jun 28 18:01:22 2021
#
# Accessible filesystems, by reference, are maintained under '/dev/disk'
# See man pages fstab(5), findfs(8), mount(8) and/or blkid(8) for more info
#
/dev/mapper/centos-root /                       xfs     defaults        0 0
UUID=3bdabf64-4a49-4a09-a0b5-5a2c1235e9cc /boot                   xfs     defaults        0 0
/dev/mapper/centos-home /home                   xfs     defaults        0 0
/dev/mapper/centos-swap swap                    swap    defaults        0 0

[root@cloud ~]# df -h
Filesystem               Size  Used Avail Use% Mounted on
devtmpfs                 7.8G     0  7.8G   0% /dev
tmpfs                    7.8G     0  7.8G   0% /dev/shm
tmpfs                    7.8G  8.8M  7.8G   1% /run
tmpfs                    7.8G     0  7.8G   0% /sys/fs/cgroup
/dev/mapper/centos-root   50G   23G   28G  46% /
/dev/mapper/centos-home  240G   33M  240G   1% /home
/dev/sda1               1014M  262M  753M  26% /boot
tmpfs                    1.6G     0  1.6G   0% /run/user/0


[root@cloud ~]# cat /etc/sysconfig/nfs 
#
# Note: For new values to take effect the nfs-config service
# has to be restarted with the following command:
#    systemctl restart nfs-config
#
# Optional arguments passed to in-kernel lockd
#LOCKDARG=
# TCP port rpc.lockd should listen on.
LOCKD_TCPPORT=32803
# UDP port rpc.lockd should listen on.
LOCKD_UDPPORT=32769
#
# Optional arguments passed to rpc.nfsd. See rpc.nfsd(8)
RPCNFSDARGS=""
# Number of nfs server processes to be started.
# The default is 8. 
#RPCNFSDCOUNT=16
#
# Set V4 grace period in seconds
#NFSD_V4_GRACE=90
#
# Set V4 lease period in seconds
#NFSD_V4_LEASE=90
#
# Optional arguments passed to rpc.mountd. See rpc.mountd(8)
RPCMOUNTDOPTS=""
# Port rpc.mountd should listen on.
MOUNTD_PORT=892
RQUOTAD_PORT=875
#
# Optional arguments passed to rpc.statd. See rpc.statd(8)
STATDARG=""
# Port rpc.statd should listen on.
STATD_PORT=662
# Outgoing port statd should used. The default is port
# is random
STATD_OUTGOING_PORT=2020
# Specify callout program
#STATD_HA_CALLOUT="/usr/local/bin/foo"
#
#
# Optional arguments passed to sm-notify. See sm-notify(8)
SMNOTIFYARGS=""
#
# Optional arguments passed to rpc.idmapd. See rpc.idmapd(8)
RPCIDMAPDARGS=""
#
# Optional arguments passed to rpc.gssd. See rpc.gssd(8)
# Note: The rpc-gssd service will not start unless the 
#       file /etc/krb5.keytab exists. If an alternate
#       keytab is needed, that separate keytab file
#       location may be defined in the rpc-gssd.service's
#       systemd unit file under the ConditionPathExists
#       parameter
RPCGSSDARGS=""
#
# Enable usage of gssproxy. See gssproxy-mech(8).
GSS_USE_PROXY="yes"
#
# Optional arguments passed to blkmapd. See blkmapd(8)
BLKMAPDARGS=""


[root@cloud ~]# cat /etc/my.cnf
# For advice on how to change settings please see
# http://dev.mysql.com/doc/refman/5.6/en/server-configuration-defaults.html

[mysqld]
#
# Remove leading # and set to the amount of RAM for the most important data
# cache in MySQL. Start at 70% of total RAM for dedicated server, else 10%.
# innodb_buffer_pool_size = 128M
#
# Remove leading # to turn on a very important data integrity option: logging
# changes to the binary log between backups.
# log_bin
#
# Remove leading # to set options mainly useful for reporting servers.
# The server defaults are faster for transactions and fast SELECTs.
# Adjust sizes as needed, experiment to find the optimal values.
# join_buffer_size = 128M
# sort_buffer_size = 2M
# read_rnd_buffer_size = 2M
datadir=/var/lib/mysql
socket=/var/lib/mysql/mysql.sock

# Disabling symbolic-links is recommended to prevent assorted security risks
symbolic-links=0

# Recommended in standard MySQL setup
sql_mode=NO_ENGINE_SUBSTITUTION,STRICT_TRANS_TABLES 

# cloudstack mysql ocnfiguration
innodb_rollback_on_timeout=1
innodb_lock_wait_timeout=600
max_connections=350
log-bin=mysql-bin
binlog-format = 'ROW'

[mysqld_safe]
log-error=/var/log/mysqld.log
pid-file=/var/run/mysqld/mysqld.pid

[root@cloud ~]# cat /etc/libvirt/qemu.conf  | grep vnc_listen
vnc_listen="0.0.0.0"
# preference over vnc_listen.


[root@cloud ~]# cat /etc/libvirt/libvirtd.conf  | egrep "listen_tls|listen_tcp|tcp_port|auth_tcp|mdns_adv"
listen_tls=1
listen_tcp=0
tcp_port="16509"
mdns_adv = 0
auth_tcp="none"


[root@cloud ~]# cat /etc/sysconfig/libvirtd | grep LIBVIRTD_ARGS
# in LIBVIRTD_ARGS instead.
LIBVIRTD_ARGS="--listen"

[root@cloud ~]# lsmod | grep kvm
kvm_intel             188793  0 
kvm                   653928  1 kvm_intel
irqbypass              13503  1 kvm

```

## cloud2 configuration dump

```
[root@cloud2 ~]# ifconfig
cloud0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 169.254.0.1  netmask 255.255.0.0  broadcast 0.0.0.0
        inet6 fe80::68ed:ff:fe48:9258  prefixlen 64  scopeid 0x20<link>
        ether fe:00:a9:fe:5a:69  txqueuelen 1000  (Ethernet)
        RX packets 227  bytes 892719 (871.7 KiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 258  bytes 42863 (41.8 KiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

cloudbr0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 192.168.0.4  netmask 255.255.255.0  broadcast 192.168.0.255
        inet6 fe80::1a03:73ff:fec5:82c9  prefixlen 64  scopeid 0x20<link>
        ether 18:03:73:c5:82:c9  txqueuelen 1000  (Ethernet)
        RX packets 15162978  bytes 5117978597 (4.7 GiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 7224555  bytes 26324268548 (24.5 GiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

cloudbr1: flags=4099<UP,BROADCAST,MULTICAST>  mtu 1500
        ether d2:00:e9:e6:87:36  txqueuelen 1000  (Ethernet)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

em1: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet6 fe80::1a03:73ff:fec5:82c9  prefixlen 64  scopeid 0x20<link>
        ether 18:03:73:c5:82:c9  txqueuelen 1000  (Ethernet)
        RX packets 19940100  bytes 7399702141 (6.8 GiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 25361086  bytes 28526802691 (26.5 GiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
        device interrupt 20  memory 0xe1a00000-e1a20000  

lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536
        inet 127.0.0.1  netmask 255.0.0.0
        inet6 ::1  prefixlen 128  scopeid 0x10<host>
        loop  txqueuelen 1000  (Local Loopback)
        RX packets 102  bytes 11673 (11.3 KiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 102  bytes 11673 (11.3 KiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

vnet0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet6 fe80::fc00:a9ff:fefe:c93e  prefixlen 64  scopeid 0x20<link>
        ether fe:00:a9:fe:c9:3e  txqueuelen 1000  (Ethernet)
        RX packets 49  bytes 9214 (8.9 KiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 71  bytes 13384 (13.0 KiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

vnet1: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet6 fe80::fc00:a9ff:fefe:5a69  prefixlen 64  scopeid 0x20<link>
        ether fe:00:a9:fe:5a:69  txqueuelen 1000  (Ethernet)
        RX packets 178  bytes 886683 (865.9 KiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 203  bytes 30471 (29.7 KiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

vnet2: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet6 fe80::fc00:6dff:fe00:e  prefixlen 64  scopeid 0x20<link>
        ether fe:00:6d:00:00:0e  txqueuelen 1000  (Ethernet)
        RX packets 825090  bytes 967526605 (922.7 MiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 3972037  bytes 1316973483 (1.2 GiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

vnet3: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet6 fe80::fc00:c4ff:fe00:5  prefixlen 64  scopeid 0x20<link>
        ether fe:00:c4:00:00:05  txqueuelen 1000  (Ethernet)
        RX packets 465285  bytes 28580396 (27.2 MiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 3401190  bytes 369837169 (352.7 MiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

vnet4: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet6 fe80::fc00:bff:fe00:37  prefixlen 64  scopeid 0x20<link>
        ether fe:00:0b:00:00:37  txqueuelen 1000  (Ethernet)
        RX packets 240788  bytes 14393818 (13.7 MiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 3327004  bytes 820761042 (782.7 MiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

vnet5: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet6 fe80::fc00:b5ff:fe00:36  prefixlen 64  scopeid 0x20<link>
        ether fe:00:b5:00:00:36  txqueuelen 1000  (Ethernet)
        RX packets 31560  bytes 1913574 (1.8 MiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 2963666  bytes 343890403 (327.9 MiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

```


```
[root@cloud2 ~]# cat /etc/sysconfig/network-scripts/ifcfg-cloudbr0
DEVICE=cloudbr0
TYPE=Bridge
ONBOOT=yes
BOOTPROTO=static
IPV6INIT=no
IPV6_AUTOCONF=no
DELAY=5
IPADDR=192.168.0.4
GATEWAY=192.168.0.1
NETMASK=255.255.255.0
DNS1=8.8.8.8
DNS2=8.8.4.4
STP=yes
USERCTL=no
NM_CONTROLLED=no


[root@cloud2 ~]# cat /etc/sysconfig/network-scripts/ifcfg-cloudbr1
DEVICE=cloudbr1
TYPE=Bridge
ONBOOT=yes
BOOTPROTO=none
IPV6INIT=no
IPV6_AUTOCONF=no
DELAY=5
STP=yes
USERCTL=no
NM_CONTROLLED=no

[root@cloud2 ~]# cat /etc/sysconfig/network-scripts/ifcfg-em1
TYPE="Ethernet"
BOOTPROTO="static"
DEFROUTE="yes"
NAME="em1"
UUID="e427bd8d-0fae-453f-ae49-12f445160de6"
DEVICE="em1"
ONBOOT="yes"
BRIDGE=cloudbr0

[root@cloud2 ~]# cat /etc/sysconfig/network-scripts/ifcfg-em1.739 
DEVICE=em.739
UUID="e427bd8d-0fae-453f-ae49-12f445160de6"
ONBOOT=yes
HOTPLUG=no
BOOTPROTO=none
TYPE=Ethernet
VLAN=yes
BRIDGE=cloudbr1

[root@cloud2 ~]# cat /etc/hosts
127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4
::1         localhost localhost.localdomain localhost6 localhost6.localdomain6
192.168.0.2 media.harter.priv media
192.168.0.3 cloud.harter.priv cloud
192.168.0.4 cloud2.harter.priv cloud2

# This file controls the state of SELinux on the system.
#SELINUX=permissive
#     enforcing - SELinux security policy is enforced.
#     permissive - SELinux prints warnings instead of enforcing.
#     disabled - No SELinux policy is loaded.
SELINUX=permissive
# SELINUXTYPE= can take one of three values:
#     targeted - Targeted processes are protected,
#     minimum - Modification of targeted policy. Only selected processes are protected.
#     mls - Multi Level Security protection.
SELINUXTYPE=targeted

[root@cloud2 ~]# cat /etc/yum.repos.d/cloudstack.repo 
[apache-cloudstack]
name=Apache CloudStack
baseurl=http://download.cloudstack.org/centos/$releasever/4.18/
enabled=1
gpgcheck=0

[root@cloud2 ~]# cat /etc/fstab 

#
# /etc/fstab
# Created by anaconda on Sat Jul  3 10:42:59 2021
#
# Accessible filesystems, by reference, are maintained under '/dev/disk'
# See man pages fstab(5), findfs(8), mount(8) and/or blkid(8) for more info
#
/dev/mapper/centos-root /                       xfs     defaults        0 0
UUID=cf761e32-e50d-4543-8eea-58a2373eafc8 /boot                   xfs     defaults        0 0
/dev/mapper/centos-home /home                   xfs     defaults        0 0
/dev/mapper/centos-swap swap                    swap    defaults        0 0


[root@cloud2 ~]# df -h
Filesystem                   Size  Used Avail Use% Mounted on
devtmpfs                     3.8G     0  3.8G   0% /dev
tmpfs                        3.8G     0  3.8G   0% /dev/shm
tmpfs                        3.8G  401M  3.4G  11% /run
tmpfs                        3.8G     0  3.8G   0% /sys/fs/cgroup
/dev/mapper/centos-root       50G  4.1G   46G   9% /
/dev/mapper/centos-home      240G   33M  240G   1% /home
/dev/sda1                   1014M  252M  763M  25% /boot
192.168.0.2:/export/primary  3.6T  975G  2.7T  27% /mnt/5f7e3f81-68c9-3e91-8a9c-1720d5921ab3
tmpfs                        771M     0  771M   0% /run/user/0

[root@cloud2 ~]# cat /etc/my.cnf
[mysqld]
datadir=/var/lib/mysql
socket=/var/lib/mysql/mysql.sock
# Disabling symbolic-links is recommended to prevent assorted security risks
symbolic-links=0
# Settings user and group are ignored when systemd is used.
# If you need to run mysqld under a different user or group,
# customize your systemd unit file for mariadb according to the
# instructions in http://fedoraproject.org/wiki/Systemd

[mysqld_safe]
log-error=/var/log/mariadb/mariadb.log
pid-file=/var/run/mariadb/mariadb.pid

#
# include all files from the config directory
#
!includedir /etc/my.cnf.d

[root@cloud2 ~]# cat /etc/libvirt/qemu.conf  | grep vnc_listen
vnc_listen="0.0.0.0"
# preference over vnc_listen.

[root@cloud2 ~]# cat /etc/libvirt/libvirtd.conf  | egrep "listen_tls|listen_tcp|tcp_port|auth_tcp|mdns_adv"
listen_tls=1
listen_tcp=0
tcp_port="16509"
mdns_adv = 0
auth_tcp="none"

[root@cloud2 ~]# cat /etc/sysconfig/libvirtd | grep LIBVIRTD_ARGS
# in LIBVIRTD_ARGS instead.
LIBVIRTD_ARGS="--listen"

[root@cloud2 ~]# lsmod | grep kvm
kvm_intel             188793  6 
kvm                   653928  1 kvm_intel
irqbypass              13503  13 kvm

```
