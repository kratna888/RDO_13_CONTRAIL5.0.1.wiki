DEPLOYMENT PROCEDURE 

Step 1: 
```
yum install -y python-virtualbmc
```

Step 2:  Add underlay bridge 
```
ovs-vsctl add-br br0
ovs-vsctl add-br br1
vi br0.xml
```

```
<network>
  <name>br0</name>
  <uuid>e8ca0295-82fb-4c2b-866f-c5128527baf4</uuid>
  <forward mode='bridge'/>
  <bridge name='br0'/>
  <virtualport type='openvswitch'/>
  <portgroup name='prov'>
    <vlan trunk='yes'>
      <tag id='700' nativeMode='untagged'/>
      <tag id='710'/>
      <tag id='720'/>
      <tag id='730'/>
      <tag id='740'/>
      <tag id='750'/>
    </vlan>
  </portgroup>
</network>
```

vi br1.xml
```
<network>
  <name>br1</name>
  <uuid>b6f346cc-16d3-495b-bd17-a27ed3896c49</uuid>
  <forward mode='bridge'/>
  <bridge name='br1'/>
  <virtualport type='openvswitch'/>
</network>
```

Step 3: start the bridges 

```
virsh net-define br1.xml
virsh net-define br0.xml
virsh net-start br1
virsh net-start br0
virsh net-autostart br0
virsh net-autostart br1
```

step 4: install virtualbmc 

```sudo yum install -y python-virtualbmc```


step 5: Create 3 VMs ( Controller , Contrail-Controller, compute ) 

```
qemu-img create -f qcow2 /var/lib/libvirt/images/CentOS-7-x86_64-GenericCloud_openstack.qcow2 100G
qemu-img create -f qcow2 /var/lib/libvirt/images/CentOS-7-x86_64-GenericCloud_controller.qcow2 100G
qemu-img create -f qcow2 /var/lib/libvirt/images/CentOS-7-x86_64-GenericCloud_compute.qcow2 100G
```


```
virt-resize --expand /dev/sda1 /root/CentOS-7-x86_64-GenericCloud_bk1.qcow2 /var/lib/libvirt/images/CentOS-7-x86_64-GenericCloud_compute.qcow2
```

```
virt-customize  -a /var/lib/libvirt/images/CentOS-7-x86_64-GenericCloud_compute.qcow2 \
  --run-command 'xfs_growfs /' \
  --root-password password:contrail123 \
  --hostname ${undercloud_name}.local \
  --run-command 'useradd stack' \
  --password stack:password:contrail123 \
  --run-command 'echo "stack ALL=(root) NOPASSWD:ALL" | tee -a /etc/sudoers.d/stack' \
  --chmod 0440:/etc/sudoers.d/stack \
  --run-command 'sed -i "s/PasswordAuthentication no/PasswordAuthentication yes/g" /etc/ssh/sshd_config' \
  --run-command 'systemctl enable sshd' \
  --run-command 'yum remove -y cloud-init' \
  --selinux-relabel
```  
    
vbmc add compute  --port 16233 --username admin --password contrail123
  

```virt-resize --expand /dev/sda1 /var/lib/libvirt/images/CentOS-7-x86_64-GenericCloud_bk1.qcow2 /var/lib/libvirt/images/CentOS-7-x86_64-GenericCloud_controller.qcow2```

```
virt-customize  -a /var/lib/libvirt/images/CentOS-7-x86_64-GenericCloud_controller.qcow2 \
  --run-command 'xfs_growfs /' \
  --root-password password:contrail123 \
  --hostname controller.local \
  --run-command 'useradd stack' \
  --password stack:password:contrail123 \
  --run-command 'echo "stack ALL=(root) NOPASSWD:ALL" | tee -a /etc/sudoers.d/stack' \
  --chmod 0440:/etc/sudoers.d/stack \
  --run-command 'sed -i "s/PasswordAuthentication no/PasswordAuthentication yes/g" /etc/ssh/sshd_config' \
  --run-command 'systemctl enable sshd' \
  --run-command 'yum remove -y cloud-init' \
  --selinux-relabel
 ``` 
 
```
virt-resize --expand /dev/sda1 /var/lib/libvirt/images/CentOS-7-x86_64-GenericCloud_bk1.qcow2 /var/lib/libvirt/images/CentOS-7-x86_64-GenericCloud_openstack.qcow2
```
```
virt-customize  -a /var/lib/libvirt/images/CentOS-7-x86_64-GenericCloud_openstack.qcow2 \
  --run-command 'xfs_growfs /' \
  --root-password password:contrail123 \
  --hostname openstack.local \
  --run-command 'useradd stack' \
  --password stack:password:contrail123 \
  --run-command 'echo "stack ALL=(root) NOPASSWD:ALL" | tee -a /etc/sudoers.d/stack' \
  --chmod 0440:/etc/sudoers.d/stack \
  --run-command 'sed -i "s/PasswordAuthentication no/PasswordAuthentication yes/g" /etc/ssh/sshd_config' \
  --run-command 'systemctl enable sshd' \
  --run-command 'yum remove -y cloud-init' \
  --selinux-relabel
``` 
  vbmc add openstack  --port 16231 --username admin --password contrail123
  
Step 6: create undercloud VM 

```
qemu-img create -f qcow2 /var/lib/libvirt/images/CentOS-7-x86_64-GenericCloud_undercloud.qcow2 100G

virt-resize --expand /dev/sda1 /var/lib/libvirt/images/CentOS-7-x86_64-GenericCloud_bk1.qcow2 /var/lib/libvirt/images/CentOS-7-x86_64-GenericCloud_undercloud.qcow2

virt-customize  -a /var/lib/libvirt/images/CentOS-7-x86_64-GenericCloud_undercloud.qcow2 \
  --run-command 'xfs_growfs /' \
  --root-password password:contrail123 \
  --hostname undercloud.local \
  --run-command 'useradd stack' \
  --password stack:password:contrail123 \
  --run-command 'echo "stack ALL=(root) NOPASSWD:ALL" | tee -a /etc/sudoers.d/stack' \
  --chmod 0440:/etc/sudoers.d/stack \
  --run-command 'sed -i "s/PasswordAuthentication no/PasswordAuthentication yes/g" /etc/ssh/sshd_config' \
  --run-command 'systemctl enable sshd' \
  --run-command 'yum remove -y cloud-init' \
  --selinux-relabel
```

Step 7:  

```
undercloud_hostname=queensa
hostnamectl set-hostname ${undercloud_hostname}.local
hostnamectl set-hostname --transient ${undercloud_hostname}.local
```

you still need to import the nodes into ironic and introspect:
su - stack
source /home/stack/stackrc
openstack overcloud node import /home/stack/instack-env.json
openstack overcloud node introspect --all-manageable --provide



