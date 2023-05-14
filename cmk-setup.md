# CMK Cloud Configuration


This is a dump of all of the things that are setup in the initial wizard...

```
(mycloud) 🐱 > list users 
{
  "count": 1,
  "user": [
    {
      "account": "admin",
      "accountid": "6c3f0cb6-f020-11ed-b64f-3e5f712a2d23",
      "accounttype": 1,
      "created": "2023-05-11T07:22:36-0500",
      "domain": "ROOT",
      "domainid": "c3a2bfd0-f01d-11ed-b64f-3e5f712a2d23",
      "firstname": "admin",
      "id": "6c403fa1-f020-11ed-b64f-3e5f712a2d23",
      "is2faenabled": false,
      "is2famandated": false,
      "iscallerchilddomain": false,
      "isdefault": true,
      "lastname": "cloud",
      "roleid": "39022be8-f01f-11ed-b64f-3e5f712a2d23",
      "rolename": "Root Admin",
      "roletype": "Admin",
      "state": "enabled",
      "username": "admin",
      "usersource": "native"
    }
  ]
}
(mycloud) 🐱 > list zones
{
  "count": 1,
  "zone": [
    {
      "allocationstate": "Enabled",
      "allowuserspecifyvrmtu": false,
      "dhcpprovider": "VirtualRouter",
      "dns1": "8.8.8.8",
      "dns2": "8.8.4.4",
      "guestcidraddress": "10.1.1.0/24",
      "hasannotations": false,
      "id": "2b4a5842-de0b-4e4b-bf10-2665301f5a79",
      "internaldns1": "8.8.8.8",
      "internaldns2": "8.8.4.4",
      "localstorageenabled": false,
      "name": "Zone1",
      "networktype": "Advanced",
      "routerprivateinterfacemaxmtu": 1500,
      "routerpublicinterfacemaxmtu": 1500,
      "securitygroupsenabled": false,
      "tags": [],
      "type": "Core",
      "zonetoken": "a04a976d-8088-39d2-80ec-a0af8829ff92"
    }
  ]
}
(localcloud) 🐱 > list vlanipranges
{
  "count": 1,
  "vlaniprange": [
    {
      "account": "system",
      "cidr": "192.168.0.0/24",
      "domain": "ROOT",
      "domainid": "80c1159a-f078-11ed-a882-02d371e4e845",
      "endip": "192.168.0.200",
      "forsystemvms": false,
      "forvirtualnetwork": true,
      "gateway": "192.168.0.1",
      "id": "561951c8-7cac-4a06-be82-86cb21043b5c",
      "netmask": "255.255.255.0",
      "networkid": "e75e50b0-4211-4763-bac1-821558e55eb4",
      "physicalnetworkid": "38700b38-8d70-455f-9b3b-23746d741010",
      "startip": "192.168.0.154",
      "vlan": "vlan://untagged",
      "zoneid": "103c2bb5-d5cf-4766-8378-f35f7bd68ffd"
    }
  ]
}


(mycloud) 🐱 > list pods
{
  "count": 1,
  "pod": [
    {
      "allocationstate": "Enabled",
      "endip": [
        "192.168.0.254"
      ],
      "forsystemvms": [
        "0"
      ],
      "gateway": "192.168.0.1",
      "hasannotations": false,
      "id": "87a9e39c-91d0-4e53-a720-57f6217c95ca",
      "ipranges": [
        {
          "endip": "192.168.0.254",
          "forsystemvms": "0",
          "startip": "192.168.0.201",
          "vlanid": "vlan://untagged"
        }
      ],
      "name": "Pod-Zone1",
      "netmask": "255.255.255.0",
      "startip": [
        "192.168.0.201"
      ],
      "vlanid": [
        "vlan://untagged"
      ],
      "zoneid": "2b4a5842-de0b-4e4b-bf10-2665301f5a79",
      "zonename": "Zone1"
    }
  ]
}
(mycloud) 🐱 > list clusters
{
  "cluster": [
    {
      "allocationstate": "Enabled",
      "clustertype": "CloudManaged",
      "cpuovercommitratio": "1.0",
      "hasannotations": false,
      "hypervisortype": "KVM",
      "id": "9da9d9ca-4636-44d7-a7df-c363aead3b67",
      "managedstate": "Managed",
      "memoryovercommitratio": "1.0",
      "name": "Cluster-Zone1",
      "podid": "87a9e39c-91d0-4e53-a720-57f6217c95ca",
      "podname": "Pod-Zone1",
      "resourcedetails": {
        "cpuOvercommitRatio": "1.0",
        "memoryOvercommitRatio": "1.0"
      },
      "zoneid": "2b4a5842-de0b-4e4b-bf10-2665301f5a79",
      "zonename": "Zone1"
    }
  ],
  "count": 1
}
(mycloud) 🐱 > list hosts
{
  "count": 4,
  "host": [
    {
      "capabilities": "hvm,snapshot",
      "clusterid": "9da9d9ca-4636-44d7-a7df-c363aead3b67",
      "clustername": "Cluster-Zone1",
      "clustertype": "CloudManaged",
      "cpuallocated": "0%",
      "cpuallocatedpercentage": "0%",
      "cpuallocatedvalue": 0,
      "cpuallocatedwithoverprovisioning": "0%",
      "cpuloadaverage": 0.01,
      "cpunumber": 4,
      "cpusockets": 1,
      "cpuspeed": 3100,
      "cpuused": "1.12%",
      "cpuwithoverprovisioning": "12400",
      "created": "2023-05-11T13:30:14-0500",
      "details": {
        "Host.OS": "Ubuntu",
        "Host.OS.Kernel.Version": "5.15.0-71-generic",
        "Host.OS.Version": "22.04",
        "com.cloud.network.Networks.RouterPrivateIpStrategy": "HostLocal",
        "secured": "true"
      },
      "encryptionsupported": true,
      "events": "Ping; PingTimeout; AgentConnected; Remove; HostDown; AgentDisconnected; StartAgentRebalance; ManagementServerDown; ShutdownRequested",
      "hahost": false,
      "hasannotations": false,
      "hostha": {
        "haenable": false,
        "hastate": "Disabled"
      },
      "hypervisor": "KVM",
      "id": "e8f797da-05d3-4cf6-b2d9-6ac7db9a6e6c",
      "ipaddress": "192.168.0.4",
      "islocalstorageactive": false,
      "lastpinged": "1970-01-19T18:46:05-0600",
      "managementserverid": "43f79225-8c78-4163-b215-e606f75bedd9",
      "memoryallocated": 0,
      "memoryallocatedbytes": 0,
      "memoryallocatedpercentage": "0%",
      "memorytotal": 7134773248,
      "memoryused": 656961536,
      "memorywithoverprovisioning": "7134773248",
      "name": "cloud02",
      "networkkbsread": 2237733,
      "networkkbswrite": 1787017,
      "outofbandmanagement": {
        "enabled": false,
        "powerstate": "Disabled"
      },
      "podid": "87a9e39c-91d0-4e53-a720-57f6217c95ca",
      "podname": "Pod-Zone1",
      "resourcestate": "Enabled",
      "state": "Up",
      "type": "Routing",
      "ueficapability": false,
      "version": "4.18.0.0",
      "zoneid": "2b4a5842-de0b-4e4b-bf10-2665301f5a79",
      "zonename": "Zone1"
    },
    {
      "created": "2023-05-11T13:25:50-0500",
      "events": "Ping; PingTimeout; AgentConnected; Remove; HostDown; AgentDisconnected; StartAgentRebalance; ManagementServerDown; ShutdownRequested",
      "hasannotations": false,
      "hostha": {
        "haenable": false,
        "hastate": "Disabled"
      },
      "id": "5d7933c4-285e-4666-b82c-f629fa2f8260",
      "ipaddress": "192.168.0.239",
      "islocalstorageactive": false,
      "lastpinged": "1970-01-19T18:46:04-0600",
      "managementserverid": "43f79225-8c78-4163-b215-e606f75bedd9",
      "memoryallocated": 0,
      "name": "v-1-VM",
      "outofbandmanagement": {
        "enabled": false,
        "powerstate": "Disabled"
      },
      "podid": "87a9e39c-91d0-4e53-a720-57f6217c95ca",
      "podname": "Pod-Zone1",
      "resourcestate": "Enabled",
      "state": "Up",
      "type": "ConsoleProxy",
      "version": "4.18.0.0",
      "zoneid": "2b4a5842-de0b-4e4b-bf10-2665301f5a79",
      "zonename": "Zone1"
    },
    {
      "created": "2023-05-11T13:25:50-0500",
      "events": "Ping; PingTimeout; AgentConnected; Remove; HostDown; AgentDisconnected; StartAgentRebalance; ManagementServerDown; ShutdownRequested",
      "hasannotations": false,
      "hostha": {
        "haenable": false,
        "hastate": "Disabled"
      },
      "id": "0dd1b300-d21f-4e67-bc73-05b3839e9feb",
      "ipaddress": "192.168.0.219",
      "islocalstorageactive": false,
      "lastpinged": "1970-01-19T18:46:04-0600",
      "managementserverid": "43f79225-8c78-4163-b215-e606f75bedd9",
      "memoryallocated": 0,
      "name": "s-2-VM",
      "outofbandmanagement": {
        "enabled": false,
        "powerstate": "Disabled"
      },
      "podid": "87a9e39c-91d0-4e53-a720-57f6217c95ca",
      "podname": "Pod-Zone1",
      "resourcestate": "Enabled",
      "state": "Up",
      "type": "SecondaryStorageVM",
      "version": "4.18.0.0",
      "zoneid": "2b4a5842-de0b-4e4b-bf10-2665301f5a79",
      "zonename": "Zone1"
    },
    {
      "capabilities": "hvm,snapshot",
      "clusterid": "9da9d9ca-4636-44d7-a7df-c363aead3b67",
      "clustername": "Cluster-Zone1",
      "clustertype": "CloudManaged",
      "cpuallocated": "16.13%",
      "cpuallocatedpercentage": "16.13%",
      "cpuallocatedvalue": 2000,
      "cpuallocatedwithoverprovisioning": "16.13%",
      "cpuloadaverage": 1.52,
      "cpunumber": 4,
      "cpusockets": 1,
      "cpuspeed": 3100,
      "cpuused": "14.68%",
      "cpuwithoverprovisioning": "12400",
      "created": "2023-05-11T13:21:28-0500",
      "details": {
        "Host.OS": "Ubuntu",
        "Host.OS.Kernel.Version": "5.15.0-71-generic",
        "Host.OS.Version": "22.04",
        "com.cloud.network.Networks.RouterPrivateIpStrategy": "HostLocal",
        "secured": "true"
      },
      "encryptionsupported": true,
      "events": "Ping; PingTimeout; AgentConnected; Remove; HostDown; AgentDisconnected; StartAgentRebalance; ManagementServerDown; ShutdownRequested",
      "hahost": false,
      "hasannotations": false,
      "hostha": {
        "haenable": false,
        "hastate": "Disabled"
      },
      "hosttags": "null",
      "hypervisor": "KVM",
      "id": "fc11460c-c112-47a7-b090-0370a1e72d76",
      "ipaddress": "192.168.0.3",
      "islocalstorageactive": false,
      "lastpinged": "1970-01-19T18:46:04-0600",
      "managementserverid": "43f79225-8c78-4163-b215-e606f75bedd9",
      "memoryallocated": 2415919104,
      "memoryallocatedbytes": 2415919104,
      "memoryallocatedpercentage": "15.43%",
      "memorytotal": 15657566208,
      "memoryused": 4223700992,
      "memorywithoverprovisioning": "15657566208",
      "name": "cloud01",
      "networkkbsread": 3784338,
      "networkkbswrite": 1839828,
      "outofbandmanagement": {
        "enabled": false,
        "powerstate": "Disabled"
      },
      "podid": "87a9e39c-91d0-4e53-a720-57f6217c95ca",
      "podname": "Pod-Zone1",
      "resourcestate": "Enabled",
      "state": "Up",
      "type": "Routing",
      "ueficapability": false,
      "version": "4.18.0.0",
      "zoneid": "2b4a5842-de0b-4e4b-bf10-2665301f5a79",
      "zonename": "Zone1"
    }
  ]
}


(mycloud) 🐱 > list storagepools 
{
  "count": 1,
  "storagepool": [
    {
      "clusterid": "9da9d9ca-4636-44d7-a7df-c363aead3b67",
      "clustername": "Cluster-Zone1",
      "created": "2023-05-11T13:21:55-0500",
      "disksizeallocated": 13833208016,
      "disksizetotal": 3936688799744,
      "disksizeused": 992921780224,
      "hasannotations": false,
      "hypervisor": "KVM",
      "id": "5f7e3f81-68c9-3e91-8a9c-1720d5921ab3",
      "ipaddress": "192.168.0.2",
      "name": "Primary1",
      "overprovisionfactor": "2.0",
      "path": "/export/primary",
      "podid": "87a9e39c-91d0-4e53-a720-57f6217c95ca",
      "podname": "Pod-Zone1",
      "provider": "DefaultPrimary",
      "scope": "CLUSTER",
      "state": "Up",
      "storagecapabilities": {
        "VOLUME_SNAPSHOT_QUIESCEVM": "false"
      },
      "type": "NetworkFilesystem",
      "zoneid": "2b4a5842-de0b-4e4b-bf10-2665301f5a79",
      "zonename": "Zone1"
    }
  ]
}

(mycloud) 🐱 > list imagestores 
{
  "count": 1,
  "imagestore": [
    {
      "disksizetotal": 3936688799744,
      "disksizeused": 992921780224,
      "hasannotations": false,
      "id": "7b38b2c9-9fcb-4a84-9a12-6f25be163bcd",
      "name": "Secondary1",
      "protocol": "nfs",
      "providername": "NFS",
      "readonly": false,
      "scope": "ZONE",
      "url": "nfs://192.168.0.2/export/secondary",
      "zoneid": "2b4a5842-de0b-4e4b-bf10-2665301f5a79",
      "zonename": "Zone1"
    }
  ]
}


```


Example of creating infrastructure from command line using cmk.
I am assuming that if we provide the parameters that are asked for in
gui, we will get the same default/filled in values.

Create a zone and check all parameters same as one created from gui interface.
```
root@cloud01:~# cmk create zone name=Zone2 dns1=8.8.8.8 dns2=8.8.4.4 internaldns1=8.8.8.8 internaldns2=8.8.4.4 networktype=Advanced guestcidraddress=10.1.1.0/24
root@cloud01:~# zone_id=`cmk list zones name=Zone2 filter=id | grep "id" | awk '{print $2}'`
root@cloud01:~# echo $zone_id
"33a24013-185d-41a8-bdde-34c796d2f613"

root@cloud01:~# cmk list zones
{
  "count": 2,
  "zone": [
    {
      "allocationstate": "Enabled",
      "allowuserspecifyvrmtu": false,
      "dhcpprovider": "VirtualRouter",
      "dns1": "8.8.8.8",
      "dns2": "8.8.4.4",
      "guestcidraddress": "10.1.1.0/24",
      "hasannotations": false,
      "id": "2b4a5842-de0b-4e4b-bf10-2665301f5a79",
      "internaldns1": "8.8.8.8",
      "internaldns2": "8.8.4.4",
      "localstorageenabled": false,
      "name": "Zone1",
      "networktype": "Advanced",
      "routerprivateinterfacemaxmtu": 1500,
      "routerpublicinterfacemaxmtu": 1500,
      "securitygroupsenabled": false,
      "tags": [],
      "type": "Core",
      "zonetoken": "a04a976d-8088-39d2-80ec-a0af8829ff92"
    },
    {
      "allocationstate": "Disabled",
      "allowuserspecifyvrmtu": false,
      "dhcpprovider": "VirtualRouter",
      "dns1": "8.8.8.8",
      "dns2": "8.8.4.4",
      "guestcidraddress": "10.1.1.0/24",
      "hasannotations": false,
      "id": "33a24013-185d-41a8-bdde-34c796d2f613",
      "internaldns1": "8.8.8.8",
      "internaldns2": "8.8.4.4",
      "localstorageenabled": false,
      "name": "Zone2",
      "networktype": "Advanced",
      "routerprivateinterfacemaxmtu": 1500,
      "routerpublicinterfacemaxmtu": 1500,
      "securitygroupsenabled": false,
      "tags": [],
      "type": "Core",
      "zonetoken": "50b7d70f-be75-3c28-9dc4-4c9d04b10d70"
    }
  ]
}

```

Create physical network.

```
root@cloud01:~# cmk create physicalnetwork name="Physical Network 2" zoneid=$zone_id vlan="201-300" isolationmethods=VLAN
{
  "physicalnetwork": {
    "broadcastdomainrange": "ZONE",
    "id": "ec6c8d4d-1a36-49f7-b6c3-c0b9b20dd536",
    "isolationmethods": "VLAN",
    "name": "Physical Network 2",
    "state": "Disabled",
    "vlan": "201-300",
    "zoneid": "33a24013-185d-41a8-bdde-34c796d2f613",
    "zonename": "Zone2"
  }
}
root@cloud01:~#  phy_id=`cmk list physicalnetworks name="Physical Network 2" filter=id | grep "id" | awk '{print $2}'`
root@cloud01:~# echo $phy_id
"ec6c8d4d-1a36-49f7-b6c3-c0b9b20dd536"
root@cloud01:~# 
root@cloud01:~# cmk list physicalnetworks
{
  "count": 2,
  "physicalnetwork": [
    {
      "broadcastdomainrange": "ZONE",
      "id": "5fa6e609-55f8-4592-b31b-54b4a411b6e2",
      "isolationmethods": "VLAN",
      "name": "Physical Network 1",
      "state": "Enabled",
      "vlan": "100-200",
      "zoneid": "2b4a5842-de0b-4e4b-bf10-2665301f5a79",
      "zonename": "Zone1"
    },
    {
      "broadcastdomainrange": "ZONE",
      "id": "ec6c8d4d-1a36-49f7-b6c3-c0b9b20dd536",
      "isolationmethods": "VLAN",
      "name": "Physical Network 2",
      "state": "Disabled",
      "vlan": "201-300",
      "zoneid": "33a24013-185d-41a8-bdde-34c796d2f613",
      "zonename": "Zone2"
    }
  ]
}

```

Need to specificy traffic types for the network.

```
root@cloud01:~# cmk list traffictypes physicalnetworkid=5fa6e609-55f8-4592-b31b-54b4a411b6e2
{
  "count": 4,
  "traffictype": [
    {
      "id": "c2edb6f1-02cf-439d-9f78-107f094ef387",
      "physicalnetworkid": "5fa6e609-55f8-4592-b31b-54b4a411b6e2",
      "traffictype": "Guest"
    },
    {
      "id": "27c3f308-6f71-4632-81d3-3b3b14911b2c",
      "physicalnetworkid": "5fa6e609-55f8-4592-b31b-54b4a411b6e2",
      "traffictype": "Management"
    },
    {
      "id": "bca1b096-f058-4a13-9202-c81dfb57583c",
      "physicalnetworkid": "5fa6e609-55f8-4592-b31b-54b4a411b6e2",
      "traffictype": "Public"
    },
    {
      "id": "b4ab8deb-67bd-4c5b-a745-da19b255535c",
      "physicalnetworkid": "5fa6e609-55f8-4592-b31b-54b4a411b6e2",
      "traffictype": "Storage"
    }
  ]
}
root@cloud01:~# 
root@cloud01:~# cmk add traffictype traffictype=Guest physicalnetworkid=$phy_id
{
  "traffictype": {
    "id": "3c802fce-b1c9-4b49-acbb-6670fdd0e841",
    "physicalnetworkid": "ec6c8d4d-1a36-49f7-b6c3-c0b9b20dd536",
    "traffictype": "Guest"
  }
}
root@cloud01:~# cmk add traffictype traffictype=Management physicalnetworkid=$phy_id
{
  "traffictype": {
    "id": "45f580c5-6e6f-4d2d-8471-e0dbb8fe4315",
    "physicalnetworkid": "ec6c8d4d-1a36-49f7-b6c3-c0b9b20dd536",
    "traffictype": "Management"
  }
}
root@cloud01:~# cmk add traffictype traffictype=Public physicalnetworkid=$phy_id
{
  "traffictype": {
    "id": "f2376aa9-c811-4c1e-b9d6-c7a59a35656d",
    "physicalnetworkid": "ec6c8d4d-1a36-49f7-b6c3-c0b9b20dd536",
    "traffictype": "Public"
  }
}
root@cloud01:~# cmk add traffictype traffictype=Storage physicalnetworkid=$phy_id
{
  "traffictype": {
    "id": "09e42be5-8868-4adc-8eba-c558ddd05d74",
    "physicalnetworkid": "ec6c8d4d-1a36-49f7-b6c3-c0b9b20dd536",
    "traffictype": "Storage"
  }
}
root@cloud01:~# cmk list traffictypes physicalnetworkid=$phy_id
{
  "count": 4,
  "traffictype": [
    {
      "id": "3c802fce-b1c9-4b49-acbb-6670fdd0e841",
      "physicalnetworkid": "ec6c8d4d-1a36-49f7-b6c3-c0b9b20dd536",
      "traffictype": "Guest"
    },
    {
      "id": "45f580c5-6e6f-4d2d-8471-e0dbb8fe4315",
      "physicalnetworkid": "ec6c8d4d-1a36-49f7-b6c3-c0b9b20dd536",
      "traffictype": "Management"
    },
    {
      "id": "f2376aa9-c811-4c1e-b9d6-c7a59a35656d",
      "physicalnetworkid": "ec6c8d4d-1a36-49f7-b6c3-c0b9b20dd536",
      "traffictype": "Public"
    },
    {
      "id": "09e42be5-8868-4adc-8eba-c558ddd05d74",
      "physicalnetworkid": "ec6c8d4d-1a36-49f7-b6c3-c0b9b20dd536",
      "traffictype": "Storage"
    }
  ]
}

root@cloud01:~# cmk update physicalnetwork state=Enabled id=${phy_id}
{
  "physicalnetwork": {
    "broadcastdomainrange": "ZONE",
    "id": "ec6c8d4d-1a36-49f7-b6c3-c0b9b20dd536",
    "isolationmethods": "VLAN",
    "name": "Physical Network 2",
    "state": "Enabled",
    "vlan": "201-300",
    "zoneid": "33a24013-185d-41a8-bdde-34c796d2f613",
    "zonename": "Zone2"
  }
}


root@cloud01:~# nsp_id=`cmk list networkserviceproviders name=VirtualRouter physicalnetworkid=${phy_id} | grep "\"id\":" | awk '{print $2}' | tr -d ,`
root@cloud01:~# echo $nsp_id
"a3efa3da-56ae-49c4-a035-9d8e8ea99d92",
root@cloud01:~# vre_id=`cmk list virtualrouterelements nspid=${nsp_id} | grep "\"id\":" | awk '{print $2}' | tr -d ,`
root@cloud01:~# echo $vre_id
"6334af69-b3ab-41ec-9269-58bb6d2300b6"

root@cloud01:~# cmk configureVirtualRouterElement enabled=true id=${vre_id}
{
  "virtualrouterelement": {
    "enabled": true,
    "id": "6334af69-b3ab-41ec-9269-58bb6d2300b6",
    "nspid": "a3efa3da-56ae-49c4-a035-9d8e8ea99d92"
  }
}

root@cloud01:~# cmk update networkserviceprovider state=Enabled id=${nsp_id}
{
  "networkserviceprovider": {
    "canenableindividualservice": true,
    "id": "a3efa3da-56ae-49c4-a035-9d8e8ea99d92",
    "name": "VirtualRouter",
    "physicalnetworkid": "ec6c8d4d-1a36-49f7-b6c3-c0b9b20dd536",
    "servicelist": [
      "Vpn",
      "Dhcp",
      "Dns",
      "Gateway",
      "Firewall",
      "Lb",
      "SourceNat",
      "StaticNat",
      "PortForwarding",
      "UserData"
    ],
    "state": "Enabled"
  }
}

root@cloud01:~# nsp_sg_id=`cmk list networkserviceproviders name=SecurityGroupProvider physicalnetworkid=${phy_id} | grep "\"id\":" | awk '{print $2}' | tr -d ,`
root@cloud01:~# echo $nsp_sg_id
"2d27555b-da3a-41ab-8d69-1717a734295a"

root@cloud01:~# netoff_id=`cmk list networkofferings name="DefaultIsolatedNetworkOfferingWithSourceNatService" | grep "\"id\":" | awk '{print $2}' | tr -d ,`
root@cloud01:~# echo $netoff_id
"2e79fbb3-78b2-4e1d-9484-b3e46c1a503b"

root@cloud01:~# cmk create network     zoneid=${zone_id}     name=${net1_name}     display_text=${net1_display_text}     networkofferingid=${netoff_id}     cidr=${net1_cidr}     dns1=${dns1}     dns2=${dns2}     gateway=${net1_gateway}     netmask=${net1_netmask}

```
 Creating pod
 
 ```
 root@cloud01:~# cmk create pod name="Pod-Zone2" zoneid=${zone_id} gateway="192.168.0.1" netmask="255.255.255.0" startip="192.168.0.201" endip="192.168.0.254"

 root@cloud01:~# pod_id=`cmk list pods name="Pod-Zone2" |  grep "\"id\":" | awk '{print $2}' | tr -d ,`
root@cloud01:~# echo $pod_id

root@cloud01:~# cmk create vlaniprange podid=${pod_id} networkid=${net_id} gateway=192.168.0.1 netmask=255.255.255.0 startip=192.168.0.154 endip=192.168.0.200 forvirtualnetwork=true


 ```
 
 Creating cluster
 
 ```
 root@cloud01:~# cmk add cluster clustername="Cluster-Zone2" zoneid=${zone_id} hypervisor="KVM" clustertype="CloudManaged" podid=${pod_id} 

root@cloud01:~# cluster_id=`cmk list clusters name=Cluster-Zone2 | grep "\"id\":" | awk '{print $2}' | tr -d ,`
root@cloud01:~# echo $cluster_id
"53539041-9acb-4b6c-8730-aed3bb4a4439"

```
