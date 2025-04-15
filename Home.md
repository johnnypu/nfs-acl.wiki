
oc debug node/<node-name>
chroot /host
mkdir /mnt/testnfs
mount -v -t nfs -o vers=4 192.168.0.22:/var/nfsshare/pod-a /mnt/testnfs

![image](https://github.com/user-attachments/assets/635fdae2-46ae-47f1-aa2b-bffe764b167b)
