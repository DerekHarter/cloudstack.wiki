# CloudStack Installation

- [Apache CloudStack latest docs](https://docs.cloudstack.apache.org/en/latest/index.html)
- [Leo's Note CloudStack 4.15 install on CentOS 8](https://leo.leung.xyz/wiki/CloudStack)
- [Rohit Yadav Apache CloudStack 4.16 on Ubuntu with x86_64 KVM](https://rohityadav.cloud/blog/cloudstack-kvm/)

# SSL Certificate Setup

- [Using a SSL Certificate for the Console Proxy](https://docs.cloudstack.apache.org/en/latest/adminguide/systemvm.html#using-a-ssl-certificate-for-the-console-proxy)
- [How to create a Self-Signed SSL Certificate for Apache in Ubuntu 22.04](https://www.digitalocean.com/community/tutorials/how-to-create-a-self-signed-ssl-certificate-for-apache-in-ubuntu-22-04)
- [Or also/instead use Leo's note site section on setting up ssl certificates](https://leo.leung.xyz/wiki/CloudStack#Enable_SSL)
- [Provide subjectAltName to openssl directly on the command line](https://security.stackexchange.com/questions/74345/provide-subjectaltname-to-openssl-directly-on-the-command-line)
- [SecurityEngineering/x509Certs](https://wiki.mozilla.org/SecurityEngineering/x509Certs)  This reference basically is what I mostly ultimated need to create self signed certificates that
  work in this cloudstack configuration.  The trick is to generate a csr, then self sign it with a key, making sure to set some extensions.  The important extensions are the basicConstraints,
  though some sources indicate this should be set to TRUE.  But mostly the subjectAltName needs to be set to the FQDN as shown in this reference in the signed certificate.
- [How do I use SANs with openSSL instead of common name?](https://stackoverflow.com/questions/64814173/how-do-i-use-sans-with-openssl-instead-of-common-name)
- [Connecting to HTTPS with netcat](https://serverfault.com/questions/102032/connecting-to-https-with-netcat-nc)
- [Installing a root CA certificate in the trust store Ubuntu 22.04](https://ubuntu.com/server/docs/security-trust-store)

# Ansible CloudStack 

- [Deploying Cloudstack with Ansible](http://docs.cloudstack.apache.org/en/latest/developersguide/ansible.html)
- [Ngin_I0.Cloudstack](https://docs.ansible.com/ansible/latest/collections/ngine_io/cloudstack/index.html) an Ansible module for configuring cloudstack clouds?!
- [Ansible Cloudstack user guide](https://docs.ansible.com/ansible/latest/scenario_guides/guide_cloudstack.html)
- [CloudStack Cloud Guide](https://docs.ansible.com/ansible/latest/scenario_guides/guide_cloudstack.html) Not a greate guide name.  This is the guide for using the ansible cloudstack
  library to configure cloudstack resource using ansible.
- [Ngine_Io.Cloudstack](https://docs.ansible.com/ansible/latest/collections/ngine_io/cloudstack/index.html) This is the api reference for ansible cloudstack module.

# Cloudstack Tools (command line)

- [cs CloudStack api client for Python](https://pypi.org/project/cs/) This is the python package that is used by the Ansible Cloudstack library/package to 
  manage cloudstack infrastructure using ansible.

# Server Install Media used

- [Ubuntu 22.04 server](https://ubuntu.com/download/server)
- [Apache QuickInstallation instuctions](http://docs.cloudstack.apache.org/en/latest/quickinstallationguide/qig.html#)[CentOS 7.9](http://isoredirect.centos.org/centos/7/isos/x86_64/)

# PXE Boot Install of Ubuntu Server Media
- [Ubuntu 22.04 autoinstall over PXE](https://www.molnar-peter.hu/en/ubuntu-jammy-netinstall-pxe.html)
- [Setup PXE Boot Server using cloud-init for ubuntu 20.04](https://www.golinuxcloud.com/pxe-boot-server-cloud-init-ubuntu-20-04/)
- [Deploying Ubuntu 22.04 with PXEBoot using Syslinux](https://superuser.com/questions/1767915/deploying-ubuntu-22-04-with-pxeboot-using-syslinux)
- [How to generate cloud-init user-data file for Ubuntu 20.04 Step-by-Step](https://www.golinuxcloud.com/generate-user-data-file-ubuntu-20-04/)

# Plex Media Server setup

- [Install and setup Plex Media Server on Ubuntu 22.04 LTS](https://linux.how2shout.com/install-and-setup-plex-media-server-on-ubuntu-22-04-lts/)
- [How to Install Plex Media Server on Ubuntu 20.04 LTS Server/Desktop](https://www.linuxbabe.com/ubuntu/install-plex-media-server-ubuntu-20-04)

# Miscellaneous

- [How to backup and restore MySQL databases using mysqldump](https://www.sqlshack.com/how-to-backup-and-restore-mysql-databases-using-the-mysqldump-command/)
- [A Beginners Guide To CloudStack Networking](https://www.shapeblue.com/a-beginners-guide-to-cloudstack-networking/)
- [Networking KVM for CloudStack – a 2018 revisit for CentOS7 & Ubuntu 18.04](https://www.shapeblue.com/networking-kvm-for-cloudstack-2018-revisit-for-centos7-and-ubuntu-18-04/)
