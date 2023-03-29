Akri is a Kubernetes plugin that can be configured to automatically discover specific resources accessible from the cluster (such as an IP camera, a USB microphone plugged into a cluster node, etc.). Akri can also be configured to deploy automatically a pod once a resource is discovered to use it (For example, Akri could detect an IP Camera and deploy a pod that will read the video stream and save it).

Akri can theoretically detect resources using any number of protocols, but only three are provided by default : OPC-UA, udev and ONVIF. If needed, it's possible to develop a custom  **Discovery Handler** in Akri to use another kind of protocol.

Once a resource is detected, Akri will create an  **Instance** . This instance allows access to the resources and contains a number of  **Slots** . Those slots must be taken by pods willing to access the resources, ensuring we know which pod accesses which resource, and that a resource can't be burdened by too many accesses.

If a pod disappears, the slot is freed. If the resource disappears, Akri gives it a grace time of five minutes to reappear before deleting the instance. If the worker node disappears, Akri cleans up every slot that the node pods were using.

![](images/storage/akri-architecture.svg)


# Installation
Akri is fairly easy to install, requiring only crictl. Refer to [this link](https://docs.akri.sh/user-guide/cluster-setup) for installation. The Akri documentation is well done.




# Memory consumption, Self-recovery and high availability:
When a configuration is defined and Akri find the ressource, it will create an instance able to handle n nodes, n being the capacity set in the configuration. Akri, however, will define a pod for this instance on each node. If the number of pods is superior to the capacity, then some pods will be stuck in pending mode, not consuming any additonnal ressource. Once a pod holding a slot of the instance finishe, another pod spin up to replace it.

When a Node is shut down, the pods are supposed to be rescheduled on other nodes. In akri case, the pods are pending and just waiting for the instance slot to be freed before spinning up. This slot should be freed when the node is shutdown, but I observed a different behavior depending of the shutdown method. Here is a table of observed behaviour (The test was done only once for each case)



| command | behavior | 
|  --- |  --- | 
| sudo shutdown | after a few minutes, node register as NotReady, Akri deployed pod for the configuration is set as terminating but doesn't terminate properly, never freeing the instance slot. | 
| sudo poweroff | after a few minutes, node register as NotReady. After a bit, stopped node pod is marked as terminating, and after a long while, the slot is force-freed and a another pod take the slot. | 
| sudo shutdown -H | after a few minutes, node register as NotReady, Akri deployed pod for the configuration is set as terminating but doesn't terminate properly, never freeing the instance slot. | 
| virsh shutdown VMNAME | the node is quickly determined as NotReady and the pod is set as terminating, but stay that way and keep the instance slot. | 




# Protocols:

## udev

### description
udev is a protocol that allows the discovery of any resources plugged into a worker node, such as an USB device, a microphone, etc.


### configuration

```bash
helm upgrade akri akri-helm-charts/akri \
     $AKRI_HELM_CRICTL_CONFIGURATION \
     --set udev.discovery.enabled=true \
     --set udev.configuration.enabled=true \
     --set udev.configuration.name=myconf_udev \
     --set udev.configuration.discoveryDetails.udevRules[0]='KERNEL=="video[0-9]*"' \
     --set udev.configuration.brokerPod.image.repository="myimage"
```
The Akri udev protocol will search for local devices in nodes and will filter out devices based on udevRules. In this example, it will only instantiate video devices (cameras). Then for each discovered device it will deploy one pod able to access the resource.


## ONVIF

### description
ONVIF is the leading standard for security-related devices such as cameras, doors, badge readers, etc. This IP-based protocol allows Akri to discover those kind of resources, allowing the k8s cluster to deploy pods that will access the video streams, log door access, etc.

Note: the documentation is especially oriented toward IP cameras, it's possible Akri doesn't support other ONVIF devices, who are defined by [one or more profiles](https://www.onvif.org/profiles/). 


### configuration

```bash
helm upgrade akri akri-helm-charts/akri \
    $AKRI_HELM_CRICTL_CONFIGURATION \
    --set onvif.discovery.enabled=true \
    --set onvif.configuration.enabled=true \
    --set onvif.configuration.brokerPod.image.repository="myimage" \
    --set onvif.configuration.brokerPod.image.tag="latest"
```
This configuration will try to find ANY ONVIF-compatible device on the network and deploy an image on it. It's possible to filter what portion of the network will be searched, however.


## OPC-UA

### description
OPC-UA is a platform-independent protocol oriented toward industrial equipment and interoperability. This allows the Kubernetes cluster to discover the installed industrial equipment in order to deploy pods that will interact with those, for example by piloting or data collection.


### configuration
Example taken from use case:


```bash
helm upgrade akri akri-helm-charts/akri \
     $AKRI_HELM_CRICTL_CONFIGURATION \
     --set opcua.discovery.enabled=true \
     --set opcua.configuration.enabled=true \
     --set opcua.configuration.name=myconf_opcua \
     --set opcua.configuration.brokerPod.image.repository="myimage" \
     --set opcua.configuration.brokerPod.image.tag="latest" \
     --set opcua.configuration.discoveryDetails.discoveryUrls[0]="opc.tcp://x.x.x.x:port/"
```
This configuration will tell Akri to start discovering opcua servers, with the url specified. If a correct application is detected, then we will deploy a new pod using the opctest:latest image.

In the OPC-UA standard, the url endpoint is either an application server or a local discovery server (containing links to application servers). In any case, akri will do its best to discover  **applications** , and you can mix both in the configuration. 

Note: the pod knows the url of the application using the OPCUA_DISCOVERY_URL environment variable that is passed to the pod.

*****