```sh
for i in {000001..000020}; do
oc create -f - <<EOF
apiVersion: "v1"
kind: "PersistentVolume"
metadata:
 name: "pv${i}"
spec:
 capacity:
   storage: "1Gi"
 accessModes:
   - "ReadWriteMany"
 nfs:
   path: "/osoDev/pv${i}"
   server: “<REDUCTED>"
 persistentVolumeReclaimPolicy: "Recycle"
EOF
done

```