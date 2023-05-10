# Ansible Prototyping 

The following ansible configuration was created on 05/08/2023.  The target
system is my home HarterNet network, with 2 machines

| name    | ip          | roles                    |
|---------|-------------|--------------------------|
| cloud01 | 192.168.0.3 | manager, database, agent |
| cloud02 | 192.168.0.4 | agent                    |

We are using the following source, mainly, as a starting point for configuring
ansible deoplyment of CloudStack.  This reference shows some examples
deployting on an old cloudstack version (like 4.2 going by the cloudstack repo url shown).

- [Deploying Cloudstack with Ansible](http://docs.cloudstack.apache.org/en/latest/developersguide/ansible.html)


# Installing Ansible

On the ansible DevOps / administrative machine, just get the most recent version of ansible.

For Ubuntu/PopOs 22+ do following to get from standard package repository


```
# apt install -y ansible
```

# Pre-Requisites

- Install Ubuntu 22.04 server on target machines
  - Make sure ip address and FQDN resolve (we are using simple /etc/hosts
    here both on the ansible DevOps machine and on the target machines for now).
  - Make sure each machine boots up with default DHCP and has internet connectivity
    and can access through ssh for the ansible user from ansible DevOps machine
  - Update to the new installer
  - Use the whole disk as single root partition for now for simplicity
  - create user named cloudstack with admin priviliges with simple password.
    (Can't seem to set it for no password with Ubuntu install).
    We will inject ssh keys for ansible management through this account and
	remove password access from it and root.
  - Make sure to install sshd and that the ssh server is running and can
    be sshed into from the ansible DevOps machine.

# Planning

List of tasks we will try to implement using ansible playbooks
- ssh key injection and setup for ansible? (or do we have to do this by hand?)
- basic update, hosts file?, ntp
- network configuration
- Install and configure MySQL
- cloudstack-management installation and configuration
- cloudstack-agent installation and configuration


Roles:
- cloudnode (update, users, ssh security, ntp, timezone)
- cloudnetwork (hosts file? network configuration)
- cloudstack repo
- mysql
- seedsystemvm
- cloudstack-management
- cloudstack-agent

# Example Execution

Currently perform the following steps to deploy cloudstack using
ansible roles.

1. Install Ubuntu 22.04 server on all nodes.  Make sure default cloudstack agent can
   be sshed into with the default password.
2. Run 'ssh-injection.sh' script for each node to setup ssh access for the ansible
   playbooks management.
3. Run deploy-cloudstack playbook.
4. If/when deployment fully succeeds, run setup-cloudstack playbook

```
$ cd ~/repos/cloudstack/ansible/harternet-config-01

$ ./ssh-injection.sh cloud01
$ ./ssh-injection.sh cloud02

$ ansible-playbook deploy-cloudstack.yml
$ ansible-playbook setup-cloudstack.yml
```


Currently the `ssh-injection` script expects that a user named
`cloudstack` that uses password `cloudstack` exists on the 
indicated node.  The script injects the ansible management
ssh key as an authorized key to the root account of the host,
and performs a few other tasks.  The cloudstack user
is deleted by the deployment, so it is only needed
for this step to inject the key.  The ubuntu 22.04
install does have an ability to specify an ssh identity,
which might be a bit faster to use, though I suspect
it injects the key to the admin user you
create, while cloudstack install notes mostly assume
we are running from root user.

I believe that we can actually do all of the shell script
tasks in ansible, since we can specify the user and how
to log in.  So may remove the script and try and add 
it to the playbook for all hosts in the inventory
in future.

The deployment playbook performs all of the
basic quick install tasks.  Currently it defines
major roles for the manager, an agent and the
database node.  We will need to add in an
(nfs) storage role as well (our harternet
environment has an nfs media server we
make use of in this configuration).

Once deployment is successful, then we use the
setup playbook.  Currently this is only
gathering management keys and injecting them
into all agents.  But we plan to later expand on
that and have it configure the initial cloud
entities (zone, cluster, network, agent, etc.).
We will probably need to install the
apache 
[cloudstack-cloudmonkey](https://github.com/apache/cloudstack-cloudmonkey/wiki/Getting-Started)
tool which allows command line access to the
cloud management process, through which
we should be able to add and configure all
of the entities just as we can from the
management UI.
