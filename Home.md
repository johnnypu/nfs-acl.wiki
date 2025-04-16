1. /etc/exports 是否允許 Pod 所在的 Node 存取？
$cat /etc/exports  
預期:  
/var/nfsshare/pod-a 192.168.0.0/24(rw,sync,no_subtree_check,no_root_squash)  
OpenShift Node 的 IP 是否包含在這個範圍？  

2. exports 設定完後是否有 exportfs -r？
$showmount -e 192.168.0.22

3. NFS server 端該資料夾是否存在？
$ls -ld /var/nfsshare/pod-a  
預期:  
應存在，否則當 client 嘗試掛載一個不存在的 export 路徑時，也會出現 access denied by server。

4. 確認權限是否允許 nobody 存取？  
$ls -ldn /var/nfsshare/pod-a  
$getfacl /var/nfsshare/pod-a  
預期:  
drwxrwx---+ 2 65534 1001 6 Apr 16 01:02 /var/nfsshare/pod-a

[root@localhost ~]# getfacl /var/nfsshare/pod-a
getfacl: Removing leading '/' from absolute path names
\# file: var/nfsshare/pod-a
\# owner: nobody
\# group: pod-a-group
user::rwx
group::rwx
group:pod-a-group:rwx
mask::rwx
other::---

$ oc debug node/<node-name>  
$ chroot /host  
$ mkdir /mnt/testnfs  
\# mount -v -t nfs -o vers=4 192.168.0.22:/var/nfsshare/pod-a /mnt/testnfs  

![image](https://github.com/user-attachments/assets/635fdae2-46ae-47f1-aa2b-bffe764b167b)

5. 防火牆已經關閉  
NFSv4 只需要開 TCP port 2049，可以檢查與開通：  
$ firewall-cmd --add-port=2049/tcp --permanent  
$ firewall-cmd --reload  
![image](https://github.com/user-attachments/assets/82a6ddf4-c805-430d-ba87-046dcb10c196)
