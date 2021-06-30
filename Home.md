Welcome to the k8s-pod-nw-demo wiki!

# 1. テンプレート VM の準備。

## 想定 OS

* Oracle Linux 7 / CentOS 7

## Linux インストール後のテンプレート VM 設定。

```
# nmcli c mod ens192 connection.autoconnect yes
# ssh-keygen -t rsa -f ~/.ssh/id_rsa -P ''
# ssh-copy-id localhost
# yum install -y open-vm-tools
# yum update -y
# init 0
```

# 2. VM のクローン

https://github.com/gowatana/deploy-k8s-demo-vms

# 3. 実行環境 Ansible / git の準備。

Oracle Linux 7

```
yum install -y --enablerepo=ol7_addons ansible git
```

CentOS 7

```
yum install -y ansible git
```

# 4. k8s のセットアップ。

Ansible を実行するサーバに、Playbook などをダウンロード。

```
git clone https://github.com/gowatana/k8s-pod-nw-demo.git
```

設定対象を指定する。

インベントリ ファイルのテンプレートをコピー。

```
cd ./k8s-pod-nw-demo/
cp inventory/hosts.template inventory/hosts
```

編集。

```
vi inventory/hosts
```

編集後の内容確認。

```
cat inventory/hosts
```

inventory/hosts の作成例

```
[fumidai]
k8s-c02-f-01 ansible_host=10.0.3.147

[kubernetes-master]
k8s-c02-m-01 ansible_host=10.0.3.148

[kubernetes-worker]
k8s-c02-w-01 ansible_host=10.0.3.149
k8s-c02-w-02 ansible_host=10.0.3.150
k8s-c02-w-03 ansible_host=10.0.3.151
```

接続確認。

```
ansible all -m ping
```

Kubernetes バージョンを指定。

```
echo 'k8s_ver: "1.19.1"' > ./group_vars/all.yml
cat ./group_vars/all.yml
```


./group_vars/all.yml の例

```
$ cat ./group_vars/all.yml
k8s_ver: "1.19.1"
```

OS 設定と、docker / kubeadm　などのインストール。
設定内容によっては、最後に OS が自動リブートされることあり。

```
ansible-playbook -C step-1_os-base.yml
ansible-playbook step-1_os-base.yml
```

## 4-a. Pod Network Add-on の指定。

Flannel パターン

```
POD_NW_ADDON=flannel 
```

Calicoパターン

```
POD_NW_ADDON=calico
```

Canal パターン

```
POD_NW_ADDON=canal
```

Antrea (VXLAN) パターン

```
POD_NW_ADDON=antrea_vxlan
```

Antrea (Geneve) パターン

```
POD_NW_ADDON=antrea_geneve
```

## 4-b. k8s クラスタの作成

OS Firewall の設定。

```
ansible-playbook --tags $POD_NW_ADDON step-2_firewall.yml
```

Kubernetes Master Node / Worker Node にファイルを配置。

```
ansible-playbook --tags $POD_NW_ADDON step-3_copy-configs.yml
```

k8s クラスタの作成。

```
ansible-playbook --tags $POD_NW_ADDON step-4_kubeadm.yml
```

踏み台に kubeconfig を配置。

```
ansible-playbook step-5_fumidai.yml
```


# 5. 確認。

踏み台ノードに root ユーザで SSH ログインする。

```
$ ssh root@10.0.3.147
[root@k8s-c02-f-01 ~]#
```

クラスタのノード構成確認。

```
[gowatana@infra-jbox-01 k8s-c02]$ ssh root@10.0.3.147
[root@k8s-c02-f-01 ~]# kubectl get nodes
NAME           STATUS   ROLES    AGE   VERSION
k8s-c02-m-01   Ready    master   20m   v1.19.1
k8s-c02-w-01   Ready    <none>   20m   v1.19.1
k8s-c02-w-02   Ready    <none>   20m   v1.19.1
k8s-c02-w-03   Ready    <none>   20m   v1.19.1
[root@k8s-c02-f-01 ~]# kubectl describe nodes | grep Taint
Taints:             node-role.kubernetes.io/master:NoSchedule
Taints:             <none>
Taints:             <none>
Taints:             <none>
```

デモ ネームスペースの作成。

```
[root@k8s-m-05-01 ~]# kubectl create namespace demo-01
namespace/demo-01 created
```

デモ アプリの起動。

```
[root@k8s-m-05-01 ~]# kubectl -n demo-01 apply -f 03_demo/yelb.yml
service/redis-server created
service/yelb-db created
service/yelb-appserver created
service/yelb-ui created
deployment.extensions/yelb-ui created
deployment.extensions/redis-server created
deployment.extensions/yelb-db created
deployment.extensions/yelb-appserver created
```

Pod の起動確認。

```
[root@k8s-m-05-01 ~]# kubectl -n demo-01 get pods
NAME                              READY   STATUS    RESTARTS   AGE
redis-server-6bd9dc4f99-lr5pb     1/1     Running   0          3m3s
yelb-appserver-5fd98f7df7-587ts   1/1     Running   0          3m3s
yelb-db-6569f794f4-6mwjd          1/1     Running   0          3m3s
yelb-ui-57474ddfc4-stf9b          1/1     Running   0          3m3s
```

ノード ポート番号の確認。例では yelb-ui が 31872 番ポート。
Web ブラウザから ``` http:// Worker Node IP:31872 ``` にアクセスできる。

```
[root@k8s-m-05-01 ~]# kubectl -n demo-01 get service
NAME             TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)        AGE
redis-server     ClusterIP   10.102.84.250    <none>        6379/TCP       56s
yelb-appserver   ClusterIP   10.99.118.66     <none>        4567/TCP       56s
yelb-db          ClusterIP   10.108.248.155   <none>        5432/TCP       56s
yelb-ui          NodePort    10.104.37.233    <none>        80:31872/TCP   56s
```

デモ アプリの削除。

```
[root@k8s-m-05-01 ~]# kubectl -n demo-01 delete -f 03_demo/yelb.yml
service "redis-server" deleted
service "yelb-db" deleted
service "yelb-appserver" deleted
service "yelb-ui" deleted
deployment.extensions "yelb-ui" deleted
deployment.extensions "redis-server" deleted
deployment.extensions "yelb-db" deleted
deployment.extensions "yelb-appserver" deleted
```

デモ ネームスペースの削除。

```
[root@k8s-m-05-01 ~]# kubectl delete namespaces demo-01
namespace "demo-01" deleted
```

# 6. 参考

Installing a Pod network add-on  
https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/#pod-network

EOF
