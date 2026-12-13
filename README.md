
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

## DHCP (Kea)

Give clients IP addresses and PXE boot information

```shell
$ kea-dhcp4 -v
3.0.3
```

```shell
$ vi /etc/kea/kea-dhcp4.conf

{
  "Dhcp4": {
    "interfaces-config": {
      "interfaces": [ "ens3" ]
    },

    "lease-database": {
      "type": "memfile",
      "persist": true,
      "name": "/var/lib/kea/kea-leases4.csv"
    },

    "valid-lifetime": 3600,

    "subnet4": [
      {
	"id": 1,
        "subnet": "192.168.100.0/24",

        "pools": [
          {
            "pool": "192.168.100.100 - 192.168.100.200"
          }
        ]
      }
    ]
  }
}


```

```shell
pxe-server:/etc/kea # systemctl status kea-dhcp4
● kea-dhcp4.service - ISC Kea DHCPv4 server
     Loaded: loaded (/usr/lib/systemd/system/kea-dhcp4.service; enabled; preset: disabled)
     Active: active (running) since Wed 2026-12-09 17:24:51 UTC; 2s ago
 Invocation: 177ec0168cb74e068a077ab5dab1a4d8
   Main PID: 1595 (kea-dhcp4)
      Tasks: 7 (limit: 2302)
        CPU: 378ms
     CGroup: /system.slice/kea-dhcp4.service
             └─1595 /usr/sbin/kea-dhcp4 -c /etc/kea/kea-dhcp4.conf

Dec 09 17:24:51 pxe-server kea-dhcp4[1595]: 2026-12-09 17:24:51.940 INFO  [kea-dhcp4.dhcpsrv/1595.140041119120896] DHCPSRV_FORENSIC_BACKENDS_REGISTERED the following forensic backend types are available:
Dec 09 17:24:51 pxe-server kea-dhcp4[1595]: 2026-12-09 17:24:51.941 INFO  [kea-dhcp4.database/1595.140041119120896] CONFIG_BACKENDS_REGISTERED the following config backend types are available:
Dec 09 17:24:51 pxe-server kea-dhcp4[1595]: 2026-12-09 17:24:51.941 INFO  [kea-dhcp4.dhcp4/1595.140041119120896] DHCP4_CONFIG_COMPLETE DHCPv4 server has completed configuration: added IPv4 subnets: 1; DDNS: disabled
Dec 09 17:24:51 pxe-server kea-dhcp4[1595]: 2026-12-09 17:24:51.958 INFO  [kea-dhcp4.dhcpsrv/1595.140041119120896] DHCPSRV_MEMFILE_DB opening memory file lease database: name=/var/lib/kea/kea-leases4.csv persist=true type=memfile universe>
Dec 09 17:24:51 pxe-server kea-dhcp4[1595]: 2026-12-09 17:24:51.961 INFO  [kea-dhcp4.dhcpsrv/1595.140041119120896] DHCPSRV_MEMFILE_LEASE_FILE_LOAD loading leases from file /var/lib/kea/kea-leases4.csv
Dec 09 17:24:51 pxe-server kea-dhcp4[1595]: 2026-12-09 17:24:51.963 INFO  [kea-dhcp4.dhcpsrv/1595.140041119120896] DHCPSRV_MEMFILE_EXTRACT_EXTENDED_INFO4 extracting extended info saw 0 leases, extended info sanity checks modified 0 / upda>
Dec 09 17:24:51 pxe-server kea-dhcp4[1595]: 2026-12-09 17:24:51.964 INFO  [kea-dhcp4.dhcpsrv/1595.140041119120896] DHCPSRV_MEMFILE_LFC_SETUP setting up the Lease File Cleanup interval to 3600 sec
Dec 09 17:24:51 pxe-server kea-dhcp4[1595]: 2026-12-09 17:24:51.982 INFO  [kea-dhcp4.dhcpsrv/1595.140041119120896] DHCPSRV_CFGMGR_USE_ALLOCATOR using the iterative allocator for V4 leases in subnet 192.168.100.0/24
Dec 09 17:24:51 pxe-server kea-dhcp4[1595]: 2026-12-09 17:24:51.986 INFO  [kea-dhcp4.dhcp4/1595.140041119120896] DHCP4_MULTI_THREADING_INFO enabled: yes, number of threads: 2, queue size: 64
Dec 09 17:24:51 pxe-server kea-dhcp4[1595]: 2026-12-09 17:24:51.987 INFO  [kea-dhcp4.dhcp4/1595.140041119120896] DHCP4_STARTED Kea DHCPv4 server version 3.0.3 started
```

Verify listening interface:

```shell
$ ss -lunp | grep ':67'
UNCONN 0      0      192.168.100.10:67        0.0.0.0:*    users:(("kea-dhcp4",pid=1595,fd=12))
```

- 192.168.100.10:67	Kea's local listening address and DHCP port
- 0.0.0.0:*	Remote address wildcard: accepts packets from any source address and port
- 127.0.0.1	Localhost only; not appropriate for serving PXE clients

### Test DHCP with a client VM

Definition of the pxe client:

```shell
<domain type='qemu'>
  <name>pxe-client</name>

  <memory unit='MiB'>1024</memory>
  <currentMemory unit='MiB'>1024</currentMemory>
  <vcpu placement='static'>1</vcpu>

  <os>
    <type arch='x86_64'>hvm</type>
    <boot dev='network'/>
  </os>

  <features>
    <acpi/>
    <apic/>
  </features>

  <devices>
    <disk type='file' device='disk'>
      <driver name='qemu' type='qcow2'/>
      <source file='/var/lib/libvirt/images/pxe-lab/pxe-client.qcow2'/>
      <target dev='vda' bus='virtio'/>
    </disk>

    <interface type='network'>
      <source network='pxe-lab'/>
      <model type='virtio'/>
    </interface>

    <serial type='pty'>
      <target type='isa-serial' port='0'/>
    </serial>

    <console type='pty'>
      <target type='serial' port='0'/>
    </console>

    <graphics type='vnc' autoport='yes' listen='127.0.0.1'/>
    <video>
      <model type='virtio'/>
    </video>
  </devices>
</domain>
```

1. Start monitoring traffic inside pxe-server
```shell
  tcpdump -ni ens3 -vvv 'udp port 67 or udp port 68'
```
2. Start the pxe-client

```shell
22:40:02.785509 IP (tos 0x10, ttl 128, id 0, offset 0, flags [DF], proto UDP (17), length 299)
    192.168.100.10.67 > 192.168.100.100.68: [udp sum ok] BOOTP/DHCP, Reply, length 271, xid 0xdb5bf612, Flags [none] (0x0000)
	  Your-IP 192.168.100.100
	  Client-Ethernet-Address 52:54:00:a9:51:f3
	  Vendor-rfc1048 Extensions
	    Magic Cookie 0x63825363
	    DHCP-Message (53), length 1: ACK
	    Subnet-Mask (1), length 4: 255.255.255.0
	    Lease-Time (51), length 4: 3241
	    Server-ID (54), length 4: 192.168.100.10
	    Client-ID (61), length 7: ether 52:54:00:a9:51:f3
	    END (255), length 0
```
3. Check the DHCP leasings in the server:

```shell
pxe-server:~ # cat /var/lib/kea/kea-leases4.csv
address,hwaddr,client_id,valid_lifetime,expire,subnet_id,fqdn_fwd,fqdn_rev,hostname,state,user_context,pool_id
192.168.100.100,52:54:00:a9:51:f3,01:52:54:00:a9:51:f3,3600,1797032043,1,0,0,,0,,0
```
- DHCP works: the client received 192.168.100.100.
- TFTP works: the PXE server can transfer files from /srv/tftpboot.
- PXE boot is not configured yet: Kea still needs to tell the client which bootloader to download.


Install the installer boot files:

```shell
zypper install tftpboot-agama-installer-Leap_16.1-x86_64 tftpboot-installation-common

```

Packages installed:

```shell
pxe-server:~ # rpm -q atftpd tftp tftpboot-installation-common tftpboot-agama-installer-Leap_16.1-x86_64
package atftpd is not installed
tftp-5.2-160100.2.1.x86_64
tftpboot-installation-common-1.1-160100.2.1.noarch
tftpboot-agama-installer-Leap_16.1-x86_64-24.0.0-2.6.noarch
```

```shell
pxe-server:~ # rpm -ql tftpboot-agama-installer-Leap_16.1-x86_64
/usr/share/tftpboot-installation
/usr/share/tftpboot-installation/agama-installer-Leap_16.1
/usr/share/tftpboot-installation/agama-installer-Leap_16.1/x86_64
/usr/share/tftpboot-installation/agama-installer-Leap_16.1/x86_64/EFI
/usr/share/tftpboot-installation/agama-installer-Leap_16.1/x86_64/EFI/BOOT
/usr/share/tftpboot-installation/agama-installer-Leap_16.1/x86_64/EFI/BOOT/MokManager.efi
/usr/share/tftpboot-installation/agama-installer-Leap_16.1/x86_64/EFI/BOOT/bootx64.efi
/usr/share/tftpboot-installation/agama-installer-Leap_16.1/x86_64/EFI/BOOT/grub.efi
/usr/share/tftpboot-installation/agama-installer-Leap_16.1/x86_64/LiveOS
/usr/share/tftpboot-installation/agama-installer-Leap_16.1/x86_64/LiveOS/squashfs.img
/usr/share/tftpboot-installation/agama-installer-Leap_16.1/x86_64/boot
/usr/share/tftpboot-installation/agama-installer-Leap_16.1/x86_64/boot/x86_64
/usr/share/tftpboot-installation/agama-installer-Leap_16.1/x86_64/boot/x86_64/loader
/usr/share/tftpboot-installation/agama-installer-Leap_16.1/x86_64/boot/x86_64/loader/initrd
/usr/share/tftpboot-installation/agama-installer-Leap_16.1/x86_64/boot/x86_64/loader/linux
/usr/share/tftpboot-installation/agama-installer-Leap_16.1/x86_64/loader
/usr/share/tftpboot-installation/agama-installer-Leap_16.1/x86_64/loader/MokManager.efi
/usr/share/tftpboot-installation/agama-installer-Leap_16.1/x86_64/loader/bootx64.efi
/usr/share/tftpboot-installation/agama-installer-Leap_16.1/x86_64/loader/grub.efi
/usr/share/tftpboot-installation/agama-installer-Leap_16.1/x86_64/loader/initrd
/usr/share/tftpboot-installation/agama-installer-Leap_16.1/x86_64/loader/linux
/usr/share/tftpboot-installation/agama-installer-Leap_16.1/x86_64/loader/squashfs.img
/usr/share/tftpboot-installation/agama-installer-Leap_16.1/x86_64/loader/x86_64
```
#### openSUSE Leap 16.1 installer boot files:

| File | Purpose |
|---|---|
| `EFI/BOOT/bootx64.efi` | UEFI bootloader |
| `loader/grub.efi` | GRUB EFI bootloader |
| `loader/linux` | Installer Linux kernel |
| `loader/initrd` | Installer initial RAM filesystem |
| `loader/squashfs.img` | Installer live system image |

```shell
$ antonio (PXE) >sudo virsh dumpxml pxe-client | grep -A8 -B2 '<os>'
[sudo: authenticate] Contraseña:         
  <currentMemory unit='KiB'>1048576</currentMemory>
  <vcpu placement='static'>1</vcpu>
  <os>
    <type arch='x86_64' machine='pc-i440fx-resolute'>hvm</type>
    <boot dev='network'/>
  </os>
  <features>
    <acpi/>
    <apic/>
  </features>
  <cpu mode='custom' match='exact' check='none'>
```

There is no UEFI firmware loader configured in the XML. This means the VM is most likely using legacy BIOS (SeaBIOS).

Since the openSUSE installer package includes UEFI boot files, let's switch the PXE client to UEFI rather than introducing a separate legacy BIOS bootloader.

#### Activate the installer mount on pxe-server:

```shell
pxe-server:~ # systemctl enable --now 'srv-tftpboot-suse\x2dtftp\x2dinstall.mount'
Created symlink '/etc/systemd/system/local-fs.target.wants/srv-tftpboot-suse\x2dtftp\x2dinstall.mount' → '/usr/lib/systemd/system/srv-tftpboot-suse\x2dtftp\x2dinstall.mount'.
pxe-server:~ # systemctl status 'srv-tftpboot-suse\x2dtftp\x2dinstall.mount'
● srv-tftpboot-suse\x2dtftp\x2dinstall.mount - Mount tftpboot-installation into /srv/tftpboot directory
     Loaded: loaded (/usr/lib/systemd/system/srv-tftpboot-suse\x2dtftp\x2dinstall.mount; enabled; preset: disabled)
     Active: active (mounted) since Sun 2026-12-13 15:22:49 UTC; 10s ago
 Invocation: b6208247e8844f2ebd19572c8f1c5dbd
      Where: /srv/tftpboot/suse-tftp-install
       What: /dev/vda3
      Tasks: 0 (limit: 2302)
        CPU: 91ms
     CGroup: /system.slice/srv-tftpboot-suse\x2dtftp\x2dinstall.mount

Dec 13 15:22:49 pxe-server systemd[1]: Mounting Mount tftpboot-installation into /srv/tftpboot directory...
Dec 13 15:22:49 pxe-server systemd[1]: Mounted Mount tftpboot-installation into /srv/tftpboot directory.
```

Add this drop-in to configure dnsmasq as tftp only

```shell
pxe-server:~ # cat /etc/dnsmasq.d/pxe-tftp.conf
# Disable DNS; Kea handles DHCP
port=0

# Bind services to the PXE lab interface
interface=ens3
bind-interfaces

# Enable TFTP
enable-tftp
tftp-root=/srv/tftpboot
```

```shell
pxe-server:~ # ss -lunp | grep ':69'
UNCONN 0      0                           127.0.0.1:69        0.0.0.0:*    users:(("dnsmasq",pid=3642,fd=5))   
UNCONN 0      0                      192.168.100.10:69        0.0.0.0:*    users:(("dnsmasq",pid=3642,fd=4))   
UNCONN 0      0                               [::1]:69           [::]:*    users:(("dnsmasq",pid=3642,fd=7))   
UNCONN 0      0      [fe80::5054:ff:fe0d:db9e]%ens3:69           [::]:*    users:(("dnsmasq",pid=3642,fd=6))   
```

dnsmasq is now listening on TFTP port 69, including the PXE lab address 192.168.100.10

```shell

```


```shell

```


```shell

```


```shell

```


```shell

```