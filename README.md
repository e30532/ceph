# ceph
This document describes the steps used to set up Ceph on OCP.   

Reference: https://rook.github.io/docs/rook/latest-release/Getting-Started/intro/   


# Setup
```
[root@api.***.ibm.com ~]# oc get clusterversion
NAME      VERSION   AVAILABLE   PROGRESSING   SINCE   STATUS
version   4.21.0    True        False         18h     Cluster version is 4.21.0
[root@api.***.ibm.com ~]# dnf install git-all -y
[root@api.***.ibm.com ~]# git clone --single-branch --branch v1.19.2 https://github.com/rook/rook.git
[root@api.***.ibm.com ~]# cd rook/deploy/examples/
[root@api.***.ibm.com examples]# oc create -f crds.yaml -f common.yaml
[root@api.***.ibm.com examples]# oc create -f operator-openshift.yaml
[root@api.***.ibm.com examples]# oc create -f cluster.yaml
[root@api.***.ibm.com examples]# oc create -f csi-operator.yaml
[root@api.***.ibm.com examples]# oc delete pod -n rook-ceph -l app=rook-ceph-operator
[root@api.***.ibm.com examples]# oc apply -f filesystem.yaml 
[root@api.***.ibm.com examples]# oc apply -f ./csi/cephfs/storageclass.yaml 
[root@api.***.ibm.com examples]# oc apply -f filesystem.yaml 
[root@api.***.ibm.com examples]# oc apply -f ./csi/cephfs/storageclass.yaml 
[root@api.***.ibm.com examples]# oc get pod
NAME                                                              READY   STATUS      RESTARTS   AGE
ceph-csi-controller-manager-7cdd87998c-9hgxg                      1/1     Running     0          12m
rook-ceph-crashcollector-worker0.***.ibm.cocvb7n   1/1     Running     0          44s
rook-ceph-crashcollector-worker1.***.ibm.coqtlwl   1/1     Running     0          9m2s
rook-ceph-crashcollector-worker2.***.ibm.comc8jp   1/1     Running     0          45s
rook-ceph-exporter-worker0.***.ibm.com-78c76vhnb   2/2     Running     0          43s
rook-ceph-exporter-worker1.***.ibm.com-65b7qktdt   2/2     Running     0          9m1s
rook-ceph-exporter-worker2.***.ibm.com-b6554q6tb   2/2     Running     0          44s
rook-ceph-mds-myfs-a-6fc8c5c867-q9bjq                             2/2     Running     0          45s
rook-ceph-mds-myfs-b-f68f749b9-7w9w5                              2/2     Running     0          45s
rook-ceph-mgr-a-77995989d8-48plm                                  3/3     Running     0          10m
rook-ceph-mgr-b-6684946f4b-s44kp                                  3/3     Running     0          10m
rook-ceph-mon-a-56789c7974-n5626                                  2/2     Running     0          11m
rook-ceph-mon-b-7d595c54d6-mb8x6                                  2/2     Running     0          11m
rook-ceph-mon-c-57b9878f48-pxwg9                                  2/2     Running     0          11m
rook-ceph-operator-84c94ff684-dsktz                               1/1     Running     0          12m
rook-ceph-osd-0-765dcd7bc5-tljhj                                  2/2     Running     0          9m8s
rook-ceph-osd-1-5986f568cc-dnjjm                                  2/2     Running     0          9m9s
rook-ceph-osd-2-dd5d548b5-j4h5z                                   2/2     Running     0          9m2s
rook-ceph-osd-3-74d8c4dfb8-t6jqf                                  2/2     Running     0          9m9s
rook-ceph-osd-4-7476b58d59-ckjck                                  2/2     Running     0          9m8s
rook-ceph-osd-5-7b658b8d58-kftmg                                  2/2     Running     0          9m2s
rook-ceph-osd-prepare-worker0.***.ibm.com-8hgnf    0/1     Completed   0          9m37s
rook-ceph-osd-prepare-worker1.***.ibm.com-sj6fg    0/1     Completed   0          9m37s
rook-ceph-osd-prepare-worker2.***.ibm.com-2wjn2    0/1     Completed   0          9m36s
rook-ceph.cephfs.csi.ceph.com-ctrlplugin-5c759d4558-cht8n         5/5     Running     0          12m
rook-ceph.cephfs.csi.ceph.com-ctrlplugin-5c759d4558-pdwmt         5/5     Running     0          12m
rook-ceph.cephfs.csi.ceph.com-nodeplugin-5g2gp                    2/2     Running     0          12m
rook-ceph.cephfs.csi.ceph.com-nodeplugin-kkcl9                    2/2     Running     0          12m
rook-ceph.cephfs.csi.ceph.com-nodeplugin-llftz                    2/2     Running     0          12m
rook-ceph.rbd.csi.ceph.com-ctrlplugin-6c9b96dcb4-5rf26            5/5     Running     0          12m
rook-ceph.rbd.csi.ceph.com-ctrlplugin-6c9b96dcb4-7zkb8            5/5     Running     0          12m
rook-ceph.rbd.csi.ceph.com-nodeplugin-g8hxv                       2/2     Running     0          12m
rook-ceph.rbd.csi.ceph.com-nodeplugin-gpkhn                       2/2     Running     0          12m
rook-ceph.rbd.csi.ceph.com-nodeplugin-vbb5g                       2/2     Running     0          12m
[root@api.***.ibm.com examples]# oc get cephcluster -n rook-ceph
NAME        DATADIRHOSTPATH   MONCOUNT   AGE   PHASE   MESSAGE                        HEALTH      EXTERNAL   FSID
rook-ceph   /var/lib/rook     3          32m   Ready   Cluster created successfully   HEALTH_OK              2fcd276c-b360-451b-8df5-f8f6f88fc144
[root@api.***.ibm.com examples]# oc get sc
NAME          PROVISIONER                     RECLAIMPOLICY   VOLUMEBINDINGMODE   ALLOWVOLUMEEXPANSION   AGE
rook-cephfs   rook-ceph.cephfs.csi.ceph.com   Delete          Immediate           true                   58s
```



# TEST
The following scenario verifies that the same PVC can be mounted by multiple pods.

```
[root@api.***.ibm.com examples]# oc new-project teste
[root@api.***.ibm.com examples]# cat <<EOF | oc apply -f -
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: cephfs-pvc
spec:
  storageClassName: rook-cephfs
  accessModes:
  - ReadWriteMany
  resources:
    requests:
      storage: 1Gi
EOF
persistentvolumeclaim/cephfs-pvc created
[root@api.***.ibm.com examples]# oc get pvc
NAME         STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
cephfs-pvc   Bound    pvc-fec781f4-5b7b-4a9a-965b-583c6b432da2   1Gi        RWX            rook-cephfs    <unset>                 10s
[root@api.***.ibm.com examples]# oc get pv
NAME                                       CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS   CLAIM                                             STORAGECLASS   VOLUMEATTRIBUTESCLASS   REASON   AGE
pvc-fec781f4-5b7b-4a9a-965b-583c6b432da2   1Gi        RWX            Delete           Bound    teste/cephfs-pvc                                  rook-cephfs    <unset>                          15s
registry-storage                           200Gi      RWX            Recycle          Bound    openshift-image-registry/image-registry-storage                  <unset>                          18h
[root@api.***.ibm.com examples]# cat <<EOF | oc apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: writer
spec:
  containers:
  - name: writer
    image: registry.access.redhat.com/ubi9/ubi
    command: ["/bin/bash","-c","sleep infinity"]
    volumeMounts:
    - mountPath: /data
      name: vol
  volumes:
  - name: vol
    persistentVolumeClaim:
      claimName: cephfs-pvc
EOF
Warning: would violate PodSecurity "restricted:latest": allowPrivilegeEscalation != false (container "writer" must set securityContext.allowPrivilegeEscalation=false), unrestricted capabilities (container "writer" must set securityContext.capabilities.drop=["ALL"]), runAsNonRoot != true (pod or container "writer" must set securityContext.runAsNonRoot=true), seccompProfile (pod or container "writer" must set securityContext.seccompProfile.type to "RuntimeDefault" or "Localhost")
pod/writer created
[root@api.***.ibm.com examples]# oc exec writer -- bash -c 'echo "hello cephfs" > /data/test.txt'
[root@api.***.ibm.com examples]# cat <<EOF | oc apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: reader
spec:
  containers:
  - name: reader
    image: registry.access.redhat.com/ubi9/ubi
    command: ["/bin/bash","-c","sleep infinity"]
    volumeMounts:
    - mountPath: /data
      name: vol
  volumes:
  - name: vol
    persistentVolumeClaim:
      claimName: cephfs-pvc
EOF
Warning: would violate PodSecurity "restricted:latest": allowPrivilegeEscalation != false (container "reader" must set securityContext.allowPrivilegeEscalation=false), unrestricted capabilities (container "reader" must set securityContext.capabilities.drop=["ALL"]), runAsNonRoot != true (pod or container "reader" must set securityContext.runAsNonRoot=true), seccompProfile (pod or container "reader" must set securityContext.seccompProfile.type to "RuntimeDefault" or "Localhost")
pod/reader created
[root@api.***.ibm.com examples]# oc exec reader -- bash -c 'cat /data/test.txt'
hello cephfs
```
