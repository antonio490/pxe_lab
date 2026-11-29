
# LAB : PXE Boot

```js
             
             UBUNTU 26.04 HOST
                     |
                virbr-pxe
               (Linux bridge)
                     |
          +----------+----------+
          |                     |
          |                     |
      PXE-SERVER           PXE-CLIENT-01
      192.168.100.10       DHCP initially
          |
          |
      DHCP / TFTP
      HTTP services

```

```js
             
                                YOUR PHYSICAL PC
                            openSUSE Leap / Linux host
                            KVM + QEMU + libvirt
                                    |
                                    |
                                Virtual Network
                                192.168.100.0/24
                                    |
                        +------------+-------------+
                        |                          |
                        |                          |
                    PXE SERVER                  PXE CLIENT 1
                    openSUSE Leap               Empty VM
                    192.168.100.10              DHCP client
                        |                            |
                        |                            |
                    +-----+------+                   |
                    |            |                   |
                DHCP         TFTP                    |
                dnsmasq       Server                 |
                    |            |                   |
                    +------------+-------------------+
                        |
                    HTTP Server
                        |
                    Installation files
                    openSUSE Leap ISO
                                    |
                                    |
                                PXE CLIENT 2
                                Empty VM

```

### 1.2 - Create the PXE virtual network


> pxe-lab.xml

```xml 
<network>
  <name>pxe-lab</name>

  <forward mode='none'/>

  <bridge name='virbr-pxe' stp='on' delay='0'/>
</network>
```
```shell
$ virsh net-define pxe-lab.xml

$ virsh net-list --all

 Nombre    Estado   Inicio automático   Persistente
-----------------------------------------------------
 default   activo   si                  si
 pxe-lab   activo   si                  si
```

### 1.3 — Prepare the openSUSE PXE server

```shell
$ sudo qemu-img info /var/lib/libvirt/images/pxe-lab/pxe-server.qcow2
    image: /var/lib/libvirt/images/pxe-lab/pxe-server.qcow2
    file format: qcow2
    virtual size: 24 GiB (25769803776 bytes)
    disk size: 312 MiB
    cluster_size: 65536
    Format specific information:
        compat: 1.1
        compression type: zlib
        lazy refcounts: false
        refcount bits: 16
        corrupt: false
        extended l2: false
    Child node '/file':
        filename: /var/lib/libvirt/images/pxe-lab/pxe-server.qcow2
        protocol type: file
        file length: 312 MiB (327286784 bytes)
        disk size: 312 MiB
```

```shell
$ sudo virt-install \
    --name pxe-server \
    --memory 2048 \
    --vcpus 2 \
    --import \
    --disk path=/var/lib/libvirt/images/pxe-lab/pxe-server.qcow2,format=qcow2,bus=virtio \
    --network network=pxe-lab,model=virtio \
    --graphics vnc \
    --video virtio \
    --osinfo detect=on,require=off \
    --noautoconsole
```

Attach default network to pxeadmin host

```shell
sudo virsh attach-interface \
  --domain pxe-server \
  --type network \
  --source default \
  --model virtio \
  --config \
  --live
```

Make ip addr persistent in pxe-server:

```shell
sudo nmcli connection modify ens3 \
  ipv4.method manual \
  ipv4.addresses 192.168.100.10/24 \
  ipv4.never-default yes \
  ipv4.gateway "" \
  ipv4.dns ""
```

```shell

$ nmcli connection up ens3
    Connection successfully activated (D-Bus active path: /org/freedesktop/NetworkManager/ActiveConnection/8)
    
$ nmcli connection show
    NAME                UUID                                  TYPE      DEVICE 
    Wired connection 2  c82dcde6-127e-34c7-a4a2-98fc8c71de34  ethernet  ens7   
    ens3                133cbdf1-df27-4103-a950-0d7b01e6a091  ethernet  ens3   
    lo                  89ea527b-16ed-4957-88cd-9337e22287cf  loopback  lo     
    Wired connection 1  350d7cf3-0b57-3dfd-9f4e-3dccf90ed3ea  ethernet  --     
    
$ nmcli device show ens3
    GENERAL.DEVICE:                         ens3
    GENERAL.TYPE:                           ethernet
    GENERAL.HWADDR:                         52:54:00:0D:DB:9E
    GENERAL.MTU:                            1500
    GENERAL.STATE:                          100 (connected)
    GENERAL.CONNECTION:                     ens3
    GENERAL.CON-PATH:                       /org/freedesktop/NetworkManager/ActiveConnection/8
    WIRED-PROPERTIES.CARRIER:               on
    IP4.ADDRESS[1]:                         192.168.100.10/24
    IP4.GATEWAY:                            --
    IP4.ROUTE[1]:                           dst = 192.168.100.0/24, nh = 0.0.0.0, mt = 102
    IP6.ADDRESS[1]:                         fe80::5054:ff:fe0d:db9e/64
    IP6.GATEWAY:                            --
    IP6.ROUTE[1]:                           dst = fe80::/64, nh = ::, mt = 256

```


Install packages:

```shell
$ zypper ref && zypper up

$ zypper install kea nginx atftp tcpdump
```

> The DHCP server will listen only on ens3. This is important: we must never expose our lab DHCP server to your home network or the internet-facing NAT interface.

```shell
pxe-server:~ # ip -br a
lo               UNKNOWN        127.0.0.1/8 ::1/128 
ens3             UP             192.168.100.10/24 fe80::5054:ff:fe0d:db9e/64 
ens7             UP             192.168.122.170/24 fe80::1f9:b078:3dde:efe/64 
```

Great. We'll continue with Kea + TFTP + Nginx and build the PXE server one component at a time.

Our first objective is to get a PXE client to:
1. Obtain an IP address from Kea.
2. Discover the PXE server.
3. Download its bootloader through TFTP.
We'll initially target legacy BIOS PXE. Once that works, we'll add UEFI support.


### TFTP server configuration

| Setting | Value |
|---|---|
| Service | `atftpd` |
| Activation | systemd socket |
| Protocol | UDP |
| Port | `69` |
| TFTP root | `/srv/tftpboot` |
| Listening address | `192.168.100.10` |


Configure the socket to listen only in ens3

```shell
$ sudo systemctl edit atftpd.socket
[Socket]
ListenDatagram=
ListenDatagram=192.168.100.10:69
```
Inspect the TFTP configuration


```shell
cat /etc/sysconfig/atftpd
```

| Setting | Current value | Assessment |
|---|---|---|
| Service user | `tftp` | Correct |
| Service group | `tftp` | Correct |
| Log file | `/var/log/atftpd/atftp.log` | Configured |
| Extra options | Empty | Fine for systemd socket activation |
| Inetd mode | `no` | Correct |
| TFTP root | `/srv/tftpboot` | Correct |
| Bind addresses | Empty | Socket activation controls the listening address |

```shell
$ systemctl status atftpd.socket
● atftpd.socket - Advanced tftp Server Activation Socket
     Loaded: loaded (/usr/lib/systemd/system/atftpd.socket; enabled; preset: disabled)
    Drop-In: /etc/systemd/system/atftpd.socket.d
             └─override.conf
     Active: active (listening) since Sun 2026-11-29 16:15:18 UTC; 3s ago
 Invocation: e66f3c1b9d7a40fcb169099279a6c225
   Triggers: ● atftpd.service
     Listen: 192.168.100.10:69 (Datagram)
      Tasks: 0 (limit: 2302)
        CPU: 3ms
     CGroup: /system.slice/atftpd.socket

Nov 29 16:15:18 pxe-server systemd[1]: Listening on Advanced tftp Server Activation Socket.

$ ss -lunp | grep ':69'
UNCONN 0      0      192.168.100.10:69        0.0.0.0:*    users:(("systemd",pid=1,fd=75))  
```

On our Ubuntu Host, let´s retrieve the test.txt file from the tftp server:

```shell
$ atftp --get --remote-file test.txt --local-file test.txt 192.168.100.10
```

```shell

```

```shell

```