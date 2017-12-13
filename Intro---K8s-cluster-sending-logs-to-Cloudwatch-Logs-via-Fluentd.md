Welcome to the kube-fluentd-cloudwatch wiki!

While there are a whole lot of steps to get from there to here...
![k8s-info](https://i.imgur.com/i8orFIn.jpg)

It started by getting minikube running on my laptop only to realize my company laptop was hardened down so no virtualization was authorized---and my personal laptop was well... let's just say I know I need an upgrade, it's ancient... 
so, **AWS to the rescue!**

### Methodology
1. Spin-up 3 Identical Ec2 instances running the same version of Ubuntu 16.04 Xenial LTS
[FullImage](https://i.imgur.com/RLH4XZw.jpg)![FullImage](https://i.imgur.com/RLH4XZw.jpg)
[FullImage](https://i.imgur.com/tiyEBtO.jpg)
![FullImage](https://i.imgur.com/tiyEBtO.jpg)

2. Follow the "Bootstrapping Clusters with kubeadm" documentation here https://kubernetes.io/docs/setup/independent/install-kubeadm/
After the cluster master was up, I chose to use Calico for the network policy and then joined both other nodes to the master.
[FullImage](https://i.imgur.com/dNtyCCd.jpg)![FullImage](https://i.imgur.com/dNtyCCd.jpg)


3. Prepare docker image and configs for running FluentD pods to aggregate all logs to Cloudwatch Logs (kube-fluentd-cloudwatch) NOTE: the actual docker container image uses the sidecar concept to stream logs to Cloudwatch Logs via Fluentd
https://kubernetes.io/docs/concepts/cluster-administration/logging/#streaming-sidecar-container
The fluentd pod will run again for each additional node joined to the cluster in order to collect log streams from each new node.

4. kubectl apply -f . and hope for the best :100: 
Here we can see our containers now running in my default namespace kube-system by running "kubectl get pods --all-namespaces" from the master node. Each node now has a fluentd container instance running and began sending logs right away.
[FullImage](https://i.imgur.com/5D1igSf.jpg) ![FullImage](https://i.imgur.com/5D1igSf.jpg)

NOTE: make sure your IAM credentials has the policy it needs to access your account, cloudwatch, cloudwatch logs etc in order to generate the log groups and log streams dynamically as new containers are run. Here we can parse the logs and also create metrics from metric filters on the logs for each log group and stream.
[FullImage](https://i.imgur.com/GQmppYY.jpg)![FullImage](https://i.imgur.com/GQmppYY.jpg)
[FullImage](https://i.imgur.com/HM17DC7.jpg)![FullImage](https://i.imgur.com/HM17DC7.jpg)
[FullImage](https://i.imgur.com/PGwUFSg.jpg)![FullImage](https://i.imgur.com/PGwUFSg.jpg)

5. BONUS ROUND: Make sure the log streams (stdin,stdout, stderr) are flowing to cloudwatch like normal. ie. keep an eye out for a wild container in Grafana

[FullImage](https://i.imgur.com/DQddxQQ.jpg)
![FullImage](https://i.imgur.com/DQddxQQ.jpg)
[FullImage](https://i.imgur.com/OhyU7as.jpg)
![FullImage](https://i.imgur.com/OhyU7as.jpg)





