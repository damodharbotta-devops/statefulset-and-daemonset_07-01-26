# statefulset-and-daemonset_07-01-26

## Commands:

## Statefulset:

kubectl create -f statefulset.yml
kubectl get statefulset
kubectl get po -o wide
kubectl get statefulset po -o wide
kubectl applf -f statefulset.yml
kubectl describe statefulset mydb
kubectl scale statefulset mydb --replicas=8  
kubectl scale statefulset mydb --replicas=3
kubectl delete statefulset --all


## Daemonset

kubectl create -f daemonset.yml
kubectl applf -f daemonset.yml
kubectl get daemonset
kubectl get po -o wide
kubectl delete daemonset --all

### Update Cluster:

export KOPS_STATE_STORE=s3://damodhar2.k8s.flm
kops edit ig --name=ugadi.k8s.local nodes-us-east-2a    ---> update the cluster by checking daemon set will create or not (modify the min & max values)

kops update cluster --name=ugadi.k8s.local --yes --admin



