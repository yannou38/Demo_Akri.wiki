With Akri, we hope to discover a device with the OPC UA protocol and deploy a pod that will provide supplementary function to it. 

Our example will be using a OPC-UA server written in python that will send sample values of a pump sensors such as temperature or pressure. The pump also reports it's state, which can be NORMAL, BROKEN, or RECOVERING. We want to log a critical error in the Kubernetes cluster if our pump enters into the BROKEN state.



Here is an simple diagram of what will happen. a more complex sequence diagram is available at the end of this page.

![](images/storage/Use-case-1-Akri.png)

SetupA k3s cluster [Follow this tutorial](https://docs.akri.sh/user-guide/cluster-setup) on the k3s tab. Note that I had to add the following lines to my .bashrc to ensure everything worked properly between reboots


```bash
export KUBECONFIG=/etc/rancher/k3s/k3s.yaml
export AKRI_HELM_CRICTL_CONFIGURATION="--set kubernetesDistro=k3s"
echo "YOUR_PASSWORD" | sudo -S  chmod g+r /etc/rancher/k3s/k3s.yaml
```

Loki/Grafana [Follow this tutorial](https://www.scaleway.com/en/docs/tutorials/manage-k8s-logging-loki/)

A private docker registry We will deploy a private docker registry in the cluster to store our custom image. [Link to install](https://rpi4cluster.com/k3s/k3s-docker/)

Note: I skipped the persistent volume part by replacing the last two lines of docker.yaml by "emptyDir: {}". This implies that the image could be lost if the docker pod fail.

The OPC-UA Server in this repository, used to simulate a pump. This code read from a csv and some values every second.

Run it using:


```bash
pip3 install -r requirements.txt
python3 opc-ua-server.py
```
Note: I had a network interface with the assigned IP 192.168.236.3 for this demo, you will need to change the IP accordingly.

OPC-UA Client Here, you will find the code I used to act as a client of the Server. It will subscribe to the value and if the value received is "BROKEN", it will log a critical error into Loki. The code is simple and will crash if the server is stopped.

To build and push the code in the private registry, use: 


```bash
sudo docker build . -t opctest:latest
sudo docker tag opctest:latest registry.cube.local:5000/opctest
sudo docker push registry.cube.local:5000/opctest
```


A pod.yaml is also provided if you want to deploy the pod manually with


```bash
kubectl apply -f pod.yaml
```
Note: you will probably have to change the python code beforehand, to set the url of the OPC-UA server for example since you won't have the environment variable.

Akri To install akri, run this command:


```bash
helm repo add akri-helm-charts https://project-akri.github.io/akri/
helm install akri akri-helm-charts/akri \
    $AKRI_HELM_CRICTL_CONFIGURATION
```
Then, to change the configuration we use the helm upgrade command. For our use case, we use this:


```bash
helm upgrade akri akri-helm-charts/akri \
     $AKRI_HELM_CRICTL_CONFIGURATION \
     --set opcua.discovery.enabled=true \
     --set opcua.configuration.enabled=true \
     --set opcua.configuration.name=akri-opcua-opcuatest \
     --set opcua.configuration.brokerPod.image.repository="registry.cube.local:5000/opctest" \
     --set opcua.configuration.brokerPod.image.tag="latest" \
     --set opcua.configuration.discoveryDetails.discoveryUrls[0]="opc.tcp://192.168.236.3:4840/opcua/"
```
Note: as before, change the IP here if needed


# Walktrough
Once everything is set up, run the OPC-UA server (the pump simulator). A few seconds afterwards, Akri will discover it and deploy an akri instance ("kubectl get akrii" to see it), then will deploy a pod using that instance ("kubectl get pod"). This pod will contain an environment variable, OPCUA_DISCOVERY_URL, that contains the IP of the OPC-UA Server. The client then connects to the server and starts receiving the data changes. Once it detects the BROKEN state, it used a logger to send a log directly to Loki, the log collector installed in our Kubernetes cluster.

![](images/storage/Use-case-1-Akri-sequence.png)

*****