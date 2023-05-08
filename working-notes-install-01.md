# Install 01 Cloudstack 4.18 Ubuntu 22.04 (05/02/2023)

Apache CloudStack is open-source cloud computing software. It is used
to deploy a infrastructure as a service (IaaS) platform on
virtualization technologies such as KVM, VMware, and Xen. This is
similar to OpenStack but is significantly simpler to setup and manage
(albeit with less features).


This page contains my notes on settup up and using CloudStack 4.18 using
Ubuntu Server 22.04.  This is my second setup from scratch.  Previously I used
the quick installation guide recommendation of CentOS for the setup.

## Installation

This installation is based on CloudStack 4.18 using Ubuntu Server 22.04.  The setup
described here uses open source KVM/qemu virtualization.  I am using the following
resources for reference and design decisions

- CloudStack v. 4.18 documentation, quick installation guide: http://docs.cloudstack.apache.org/en/4.18.0.0/quickinstallationguide/qig.html
- Leo's Notes CloudStack install of 4.15: https://leo.leung.xyz/wiki/CloudStack
- Rohit Yadav Apache CloudStack on Ubuntu with x86_64 KVM: https://rohityadav.cloud/blog/cloudstack-kvm/

## Overview

I will be using an OpenMedia vault server on local network machine
192.168.0.2 to serve the NFS volumes (primary and secondary) needed by
CloudStack.  This server is already set up from previous install of
CloudStack.

I will have 1 management node and 1 or more bare metal compute nodes.  All nodes are current old Dell OptiPlex 990 machines:

| Description | cloud                                          | cloud2         |
|-------------|------------------------------------------------|----------------|
| hostname    | cloud                                          | cloud2         |
| local ip    | 192.168.0.3                                    | 192.168.0.4    |
| MemTotal    | 16220940  (16Gb)                               | 7885124 (8Gb)? |
| cpu         | Intel(R) Core(TM) i5-2400 CPU @ 3.10GHz 4 core | same           |
| disk        | 250 GB                                         | smae           |


## Management Server Node Setup

- Install Ubuntu 22.04 server https://ubuntu.com/download/server
  - Ethernet device name appears to be eno1
  - Didn't use minimal install, used regular server install
  - Selected default entire disk configuration
  - But the defaults uses 100GB for root and leaves rest of disk unused, for now just upping
    lg ot max and creating logical volume of all rest as /var leaving root with 100Gb
	
```
# Do the usual to make sure all package up to date
root@cloud:~# apt update
root@cloud:~# apt upgrade
root@cloud:~# apt dist-upgrade
root@cloud:~# apt autoremove

# install additional packages, some of these on recommendation from references, may not really
# need all of these
root@cloud:~# apt install openntpd openssh-server sudo vim htop tar net-tools intel-microcode
```

### Configuring the Network

Combining the Apache quick install and the Ubuntu cloudstack install reference.

```
# get the bridge utilities
root@cloud:~# apt install bridge-utils
```

There is not a `50-cloud-init.yaml` file in `/etc/netplan` as the reference
suggests, only a `00-installer-config.yaml`.  We remove that file and create
the following new netcfg file based on recommendations.

```
root@cloud:~# cat /etc/netplan/01-netcfg.yaml 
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
        addresses: [1.1.1.1,8.8.8.8]
      interfaces: [eno1]
      dhcp4: false
      dhcp6: false
      parameters:
        stp: false
        forward-delay: 0

```

Note: we have attempted to set mtu on en01 to 1550 per recommendation, is that correct?
We are using 1.1.1.1 and 8.8.8.8 as default nameserver addresses.  References shows
stp set to false on the bridge, but cloudstack quick install seems to show this set
to true on the bridge, not sure if this will need to be set or not.

We are using `netplan` for configuring network in Ubuntu 22+.  So regenerate
the configuration and reboot.

```
root@cloud:~# netplan generate
root@cloud:~# netplan apply
root@cloud:~# reboot

```

After reboot we should have the following netowrk configuration showing up.  Mtu did get
increased to 1550 on both the cloud bridge and en01 physical device.

```
root@cloud:~# ifconfig
cloudbr0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1550
        inet 192.168.0.3  netmask 255.255.255.0  broadcast 192.168.0.255
        inet6 fe80::845:f8ff:fecd:fe50  prefixlen 64  scopeid 0x20<link>
        ether 0a:45:f8:cd:fe:50  txqueuelen 1000  (Ethernet)
        RX packets 132  bytes 17105 (17.1 KB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 106  bytes 13701 (13.7 KB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

eno1: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1550
        ether 18:03:73:c5:91:89  txqueuelen 1000  (Ethernet)
        RX packets 133  bytes 19551 (19.5 KB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 106  bytes 14179 (14.1 KB)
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

root@cloud:~# ip address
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
    link/ether 0a:45:f8:cd:fe:50 brd ff:ff:ff:ff:ff:ff
    inet 192.168.0.3/24 brd 192.168.0.255 scope global cloudbr0
       valid_lft forever preferred_lft forever
    inet6 fe80::845:f8ff:fecd:fe50/64 scope link 
       valid_lft forever preferred_lft forever

```


### Hostname

Per the quickinstall instructions, make sure hostname fqdn returns actual name not localhost.

```
root@cloud:~# cat /etc/hosts
127.0.0.1 localhost localhost.localdomain
192.168.0.2 media.harter.priv media
192.168.0.3 cloud.harter.priv cloud
192.168.0.4 cloud2.harter.priv cloud2 


# The following lines are desirable for IPv6 capable hosts
::1     ip6-localhost ip6-loopback
fe00::0 ip6-localnet
ff00::0 ip6-mcastprefix
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters

root@cloud:~# hostname --fqdn
cloud.harter.priv
```

### SELinux

I don't believe SELinux is enabled on Ubuntu server by default, so skipping this.

### Time Synchronization

The reference setup on Ubuntu doesn't mention ntp, but lets make sure installed
and configured on Ubuntu server.  Recent ubuntu servers have timesyncd built
in to the systemd.  This ntp synchronization should be sufficient for cloudstack.

```
root@cloud:~# timedatectl set-timezone America/Chicago

root@cloud:~# apt install systemd-timesyncd
root@cloud:~# systemctl enable systemd-timesyncd
root@cloud:~# systemctl status systemd-timesyncd
● systemd-timesyncd.service - Network Time Synchronization
     Loaded: loaded (/lib/systemd/system/systemd-timesyncd.service; enabled; vendor preset: enabled)
     Active: active (running) since Sun 2023-04-30 13:51:28 CDT; 18s ago
       Docs: man:systemd-timesyncd.service(8)
   Main PID: 2093 (systemd-timesyn)
     Status: "Initial synchronization to time server 91.189.94.4:123 (ntp.ubuntu.com)."
      Tasks: 2 (limit: 19010)
     Memory: 1.3M
        CPU: 69ms
     CGroup: /system.slice/systemd-timesyncd.service
             └─2093 /lib/systemd/systemd-timesyncd


root@cloud:~# timedatectl set-ntp on
root@cloud:~# timedatectl
               Local time: Sun 2023-04-30 13:52:40 CDT
           Universal time: Sun 2023-04-30 18:52:40 UTC
                 RTC time: Sun 2023-04-30 18:52:40
                Time zone: America/Chicago (CDT, -0500)
System clock synchronized: yes
              NTP service: active
          RTC in local TZ: no

```

### Configuring the CloudStack Package Repository

We are using the official apache cloudstack Ubuntu packages in following.
(Reference docs used the bluesky packages?).



```
root@cloud:~# wget -qO- http://download.cloudstack.org/release.asc | gpg --dearmor | sudo tee /etc/apt/keyrings/cloudstack.gpg > /dev/null

root@cloud:~# echo deb [signed-by=/etc/apt/keyrings/cloudstack.gpg] http://download.cloudstack.org/ubuntu jammy 4.18 > /etc/apt/sources.list.d/cloudstack.list

root@cloud:~# apt update

```

### Install cloudstack management

Assuming package repository is configured correctly and updated, can install
the management package now on the management server

```
root@cloud:~# apt install cloudstack-management
```

### Install the Database on the Management Server

Install the mysql server, it should be in package list.

```
root@cloud:~# apt install mysql-server
```

Configure MySQL for cloudstack usage.  The mysqld.cnf file seems to be in different location
than in the Apache installation guide. Added mysqld configuration to its own file
in `/etc/mysql/conf.d/cloudstack.cnf` as suggested in Apache install guide.

```
root@cloud:~# cat /etc/mysql/conf.d/cloudstack.cnf 
[mysqld]

server_id = 1
sql-mode="STRICT_TRANS_TABLES,NO_ENGINE_SUBSTITUTION,ERROR_FOR_DIVISION_BY_ZERO,NO_ZERO_DATE,NO_ZERO_IN_DATE,NO_ENGINE_SUBSTITUTION"
innodb_rollback_on_timeout=1
innodb_lock_wait_timeout=600
max_connections=1000
log-bin=mysql-bin
binlog-format = 'ROW'

```

Restart database and use script to setup the database for cloudstack.

```
root@cloud:~# systemctl restart mysql

root@cloud:~# cloudstack-setup-databases cloud:tbiwtts4U@localhost --deploy-as=root:tbiwtts4U   -m tbiwtts4U -k tbiwtts4U -i 192.168.0.3

root@cloud:~# cat /etc/sudoers.d/cloudstack 
# Licensed to the Apache Software Foundation (ASF) under one
# or more contributor license agreements.  See the NOTICE file
# distributed with this work for additional information
# regarding copyright ownership.  The ASF licenses this file
# to you under the Apache License, Version 2.0 (the
# "License"); you may not use this file except in compliance
# with the License.  You may obtain a copy of the License at
#
#   http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing,
# software distributed under the License is distributed on an
# "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
# KIND, either express or implied.  See the License for the
# specific language governing permissions and limitations
# under the License.

# The CloudStack management server needs sudo permissions
# without a password.

Cmnd_Alias CLOUDSTACK = /bin/mkdir, /bin/mount, /bin/umount, /bin/cp, /bin/chmod, /usr/bin/keytool, /bin/keytool, /bin/touch

Defaults:cloud !requiretty

cloud   ALL=(root) NOPASSWD:CLOUDSTACK

root@cloud:~# cloudstack-setup-management
Starting to configure CloudStack Management Server:
Configure CloudStack Management Server ...[OK]
CloudStack Management Server setup is Done!
Please ensure ports 8080, 8250, 8443, and 9090 are opened and not firewalled for the management server and not in use by other processes on this host.

```

### Setup NFS Shares

We have setup a separate NFS server (using an OpenMedia Vault distribution).

Perform the following by hand on the management server to mount the shares for use when
configuring cloudstack from the management gui.

Question: Do we need to mount these on reboot?  I don't think so, I believe we configure
these in the gui later on for cloudstack manager to do that.

```
root@cloud:~# mkdir -p /mnt/secondary
root@cloud:~# mount -t nfs media:/export/secondary /mnt/secondary
```

### Prepare the System VM Template

We will be using KVM hypervisors.  The following downloads the system template vm
to the secondary storage?

```
root@cloud:~#  /usr/share/cloudstack-common/scripts/storage/secondary/cloud-install-sys-tmplt -m /mnt/secondary -u http://download.cloudstack.org/systemvm/4.18/systemvmtemplate-4.18.0-kvm.qcow2.bz2 -h kvm -s tbiwtts4U -F

# once downloaded, need to unmount the mounted nfs share now
root@cloud:~# umount /mnt/secondary
root@cloud:~# rmdir /mnt/secondary

```

The cloudstack manager is actually up and running at this point:

```
root@cloud:~# systemctl status cloudstack-management
● cloudstack-management.service - CloudStack Management Server
     Loaded: loaded (/lib/systemd/system/cloudstack-management.service; enabled; vendor preset: enabled)
     Active: active (running) since Sun 2023-04-30 16:49:00 CDT; 38min ago
   Main PID: 9514 (java)
      Tasks: 189 (limit: 19010)
     Memory: 1.2G
        CPU: 1min 53.789s
     CGroup: /system.slice/cloudstack-management.service
             └─9514 /usr/bin/java -Djava.security.properties=/etc/cloudstack/management/java.security.ciphers -Djava.awt.headless=true -Dcom.sun.management.jmxremote=false -Xmx2G -X>

```

You should be able to point browser to

http://192.168.0.3:8080

and get access to the management UI.

username: admin
password: password


### Host KVM Installation

Install the agent software.  Requires cloudstack repository is setup.  The Apache
documentation didn't show installing qemu-kvm, but additional source did.  But perhaps
the cloudstack-agent will install qemu-kvm as a dependency?

```
root@cloud:~# apt install qemu-kvm cloudstack-agent

```

Can configure  KVM/QEMU features seen by guest vms.  Using host-model is probably a good
default balance between performance and being able to easily migrate vms if/when needed.

```
root@cloud:~# cat /etc/cloudstack/agent/agent.properties | grep guest.cpu.mode
# - custom: user customs the CPU model, which is specified by property guest.cpu.model.
guest.cpu.mode=host-model
```

Configure libvirtd.conf. 

```
root@cloud:~# cat /etc/libvirt/libvirtd.conf  | egrep "listen_tls|listen_tcp|tls_port|tcp_port|auth_tcp|mdns_adv"
listen_tls = 0
listen_tcp = 1
tls_port = "16514"
tcp_port = "16509"
auth_tcp = "none"
mdns_adv = 0

```

This was not shown in Apache documentation, the alternative setup seems to indicate
needed for VNC console proxies?

```
root@cloud:~# cat /etc/libvirt/qemu.conf | grep vnc_listen
vnc_listen = "0.0.0.0"

```

In Ubuntu 22.04, enable listen mode for libvirtd

NOTE: Actually this is causing libvirtd to crash with error that the --listen
is not compatible with the mode it is being run in.  For now I have just left
the args empty and things seem to work as expected.

For Ubuntu 20.04/22.04 and later, the traditional socket/listen based configuration may not be supported, we can get the old behaviour as follows:

```
systemctl mask libvirtd.socket libvirtd-ro.socket libvirtd-admin.socket libvirtd-tls.socket libvirtd-tcp.socket
```

```
root@cloud:~# cat /etc/default/libvirtd | grep LIBVIRTD_ARGS
LIBVIRTD_ARGS="--listen"

```

Restart libvirtd daemon

```
root@cloud2:~# systemctl restart libvirtd

root@cloud2:~# systemctl status libvirtd
● libvirtd.service - Virtualization daemon
     Loaded: loaded (/lib/systemd/system/libvirtd.service; enabled; vendor preset: enabled)
     Active: active (running) since Sun 2023-04-30 21:35:17 CDT; 4s ago
TriggeredBy: ● libvirtd.socket
             ● libvirtd-ro.socket
             ● libvirtd-admin.socket
       Docs: man:libvirtd(8)
             https://libvirt.org
   Main PID: 10105 (libvirtd)
      Tasks: 21 (limit: 32768)
     Memory: 9.9M
        CPU: 289ms
     CGroup: /system.slice/libvirtd.service
             ├─ 6700 /usr/sbin/dnsmasq --conf-file=/var/lib/libvirt/dnsmasq/default.conf --leasefile-ro --dhcp-script=/usr/lib/libvirt/libvirt_leaseshelper
             ├─ 6701 /usr/sbin/dnsmasq --conf-file=/var/lib/libvirt/dnsmasq/default.conf --leasefile-ro --dhcp-script=/usr/lib/libvirt/libvirt_leaseshelper
             └─10105 /usr/sbin/libvirtd

Apr 30 21:35:17 cloud2 systemd[1]: Starting Virtualization daemon...
Apr 30 21:35:17 cloud2 systemd[1]: Started Virtualization daemon.
Apr 30 21:35:18 cloud2 dnsmasq[6700]: read /etc/hosts - 9 addresses
Apr 30 21:35:18 cloud2 dnsmasq[6700]: read /var/lib/libvirt/dnsmasq/default.addnhosts - 0 addresses
Apr 30 21:35:18 cloud2 dnsmasq-dhcp[6700]: read /var/lib/libvirt/dnsmasq/default.hostsfile



```

### Configure AppArmor

On Ubuntu Apparmor may be installed.  Need to disable for libvirtd

```
root@cloud2:~# ln -s /etc/apparmor.d/usr.sbin.libvirtd /etc/apparmor.d/disable/
root@cloud2:~# ln -s /etc/apparmor.d/usr.lib.libvirt.virt-aa-helper /etc/apparmor.d/disable/
root@cloud2:~# apparmor_parser -R /etc/apparmor.d/usr.sbin.libvirtd
root@cloud2:~# apparmor_parser -R /etc/apparmor.d/usr.lib.libvirt.virt-aa-helper

```

## Additional Host / Agent setup

To setup additional host to act as cloudstack agents, perform all of the steps to

- Configure the network
- Setup host, hostname
- Setup NTP clock synchornization
- Configure the CloudStack Package Repository

Make sure to modify the hostname and ip addresses as necessary for each host.

Then skip to performing the

- Host KVM Installation 

These install the cloudstack-agent, setup the kvm hypervisor and libvirtd on the new host/agent.


### Host Network

The host needs additional bridge defined?  I have tried the following modified
netplan yaml file:

```
root@cloud2:/etc/cloudstack/agent# cat /etc/netplan/01-netcfg.yaml 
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
        addresses: [1.1.1.1,8.8.8.8]
      interfaces: [eno1]
      dhcp4: false
      dhcp6: false
      parameters:
        stp: false
        forward-delay: 0
    cloudbr1:
      dhcp4: false
      interfaces: [eno1.739]

```
