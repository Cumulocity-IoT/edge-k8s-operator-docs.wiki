
> **CAUTION**
>
> Eary access release of the Cumulocity IoT Edge Kubernetes Operator is not ready for production deployments. Software AG doesn't support upgrades of the Edge deployments done using this version of the Operator.

## System Requirements

The Edge Kubernetes Operator deploys and manages Cumulocity IoT Edge, version 1014.0.x.

The Operator is tested on the following lightweight Kubernetes distributions:
* K3s version 1.21.x
* K3d version 5.2.x

Ideally, the Operator should work on any Cloud Native Computing Foundation (CNCF) certified Kubernetes distribution.

### K3s

K3s is a certified lightweight Kubernetes distribution for IoT * Edge computing. K3s is packaged as a single <50MB binary that reduces the dependencies and steps needed to install, run and auto-update a production Kubernetes cluster. Refer to [Installing K3s](https://rancher.com/docs/k3s/latest/en/installation/) for the installation instructions.

### K3d

K3d is a lightweight wrapper to run K3s in docker. K3d makes it very easy to create single-node K3s clusters in docker, e.g. for local development on Kubernetes. Refer to [Installing K3d](https://k3d.io/v5.3.0/#installation) for the installation instructions.

> **INFO**
>
> If you want to manage the Kubernetes cluster from a remote machine, you will need `kubectl` installed on your client machine. Refer to [Installing kubectl](https://kubernetes.io/docs/tasks/tools/#kubectl) for the installation instructions. Ensure you verify and update the [kubectl configuration](https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/#verify-kubectl-configuration) after installation.


## Install Operator

A Helm chart is available for installing the Edge Kubernetes Operator. To begin, create a new **single node** Kubernetes cluster with the Kubernetes distribution of your choice, and configure kubectl to use that cluster. See the [System Requirements page](#system-requirements) for the supported Kubernetes distributions and versions.


> **INFO**
>
> To use Helm charts, you need to install Helm v3. Refer to [Installing Heml](https://helm.sh/docs/intro/install/) for the installation instructions.

### Requirements

For installing the Operator, you need a license key and credentials to access the Cumulocity IoT Edge repository. Please contact Andrej Schreiner (email: Andrej.Schreiner@softwareag.com), the Product Manager, to get the necessary details.

### Get Helm Charts

Run this command after replacing `<EDGE_REPO_USERNAME>` and `<EDGE_REPO_PASSWORD>` with the Edge repository credentials you received to add the Operator Helm charts repository to your Helm and fetch the charts.

```bash
#
# Add the Operator Helm charts repository to your Helm.
#

# Replace <USERNAME> and <PASSWORD> with the credentials you received
EDGE_REPO_USERNAME=<USERNAME>
EDGE_REPO_PASSWORD=<PASSWORD>

# This adds edge chart repository to your helm
helm repo add edge_repo https://registry.c8y.io/chartrepo/edge --username ${EDGE_REPO_USERNAME} --password ${EDGE_REPO_PASSWORD}

# This fetches all the Helm charts available in the repo.
helm repo update
```

### Deploy Edge Kubernetes Operator

Run this command after replacing `<EDGE_REPO_USERNAME>` and `<EDGE_REPO_PASSWORD>` with the credentials you received to deploy the Operator.

By default, the Operator is deployed in `edge-k8s-operator-system` namespace. However, you can override by providing the `--namespace` and `--create-namespace` _(to create namespace if not present)_ options to the command. You can also change the Operator name in the command from `edge-k8s-operator` to a name relevant for you. 

```bash
#
# Deploy the Cumulocity IoT Edge Kubernetes Operator.
#

# Replace <USERNAME> and <PASSWORD> with the credentials you received
EDGE_REPO_USERNAME=<USERNAME>
EDGE_REPO_PASSWORD=<PASSWORD>

# Resolves the latest version of the Operator
EDGE_OPERATOR_VERSION=$(helm search repo edge_repo -o json | jq -r '.[] | select(.name | contains("edge-operator")).version')

# Deploys the Operator
# If necessary, change the Operator name from edge-k8s-operator to a name relevant for you
# Pass --namespace and --create-namespace options to deploy in a specific namespace
helm install edge-k8s-operator edge_repo/edge-operator --version=${EDGE_OPERATOR_VERSION} --username=${EDGE_REPO_USERNAME} --password=${EDGE_REPO_PASSWORD}
```

> **INFO**
>
> We recommend not using the Edge Custom Resource (CR) name as Kubernetes Operator's namespace, as it is used for deploying one of the Edge components.

Use `kubectl get pods --all-namespaces` to check and ensure the status of the `edge-k8s-operator-controller-manager` pod is "Running" before continuing with the subsequent steps.

## Install Edge

To use the Edge Kubernetes Operator to deploy Cumulocity IoT Edge, create an Edge Custom Resource (CR) file which describes the Edge deployment. Then use `kubectl` to apply that configuration file to your Kubernetes cluster.

### Requirements

Before deploying the Cumulocity IoT Edge, you must [Install Operator](#install-operator) on your Kubernetes cluster using Helm.

### Configure Kubernetes with private registry

For hosting microservices, the Cumulocity IoT Core Platform needs a Docker registry to store and deliver the microservice images to Kubernetes cluster. Hence, the Kubernetes cluster in which you plan to deploy the Edge needs to be configured to connect to this registry (even for the externally hosted Docker registry scenario).

#### K3s

Upon startup, K3s checks to see if a `registries.yaml` file exists at `/etc/rancher/k3s/` and instructs containerd to use any registries defined in the file. You need to create a `registries.yaml` file with the registry details, and it needs to be **created as root** on the node that uses the registry.

For connecting to the registry installed by the Operator, you can use [registries.yaml](https://raw.githubusercontent.com/SoftwareAG/edge-k8s-operator-docs/main/samples/registry/registries.yaml). Replace `cumulocity-iot-edge` in the file with the Edge CR name you plan to deploy.

> **INFO**
>
> In order for the registry changes to take effect, you need to restart K3s on each node.

For more details, refer to [Private Registry Configuration](https://rancher.com/docs/k3s/latest/en/installation/private-registry/)

#### K3d

You can add registries by specifying them in a `registries.yaml` and referencing it at creation time: `k3d cluster create mycluster --registry-config "my-registries.yaml"`.

For more details refer to [Using Image Registries](https://k3d.io/v5.2.1/usage/registries/)

### Domain Name System (DNS) setup

Kubernetes doesn't use its CoreDNS service to resolve hostnames, rather, it uses DNS servers listed in the `/etc/resolv.conf` of the Operating System. As the Cumulocity IoT Core Platform needs DNS to resolve the microservices registry (Docker registry) host, you need to update `/etc/resolv.conf` file to add the cluster IP address of the CoreDNS service at the top of the nameserver list.

Execute this command to find the cluster IP of the CoreDNS or kube-dns (K3s cluster) service.

```bash
kubectl get services -A   # Use the cluster IP of the CoreDNS or kube-dns service
```

Add `nameserver <cluster IP address of CoreDNS or kube-dns service>` to `/etc/resolv.conf` file.

If you are using Ubuntu 18.04 or later, the resolv.conf file is a symbolic link managed by the Resolve daemon. In this case, you need to disable ResolveD before updating the file.

```bash
# Stop ResolveD service
sudo systemctl disable systemd-resolved.service
sudo systemctl stop systemd-resolved

# Remove the symbolic link created by the ResolveD
rm /etc/resolv.conf

# Create a new resolv.conf
touch /etc/resolv.conf

# Use the cluster IP of the CoreDNS or kube-dns service
echo "nameserver <cluster IP address of CoreDNS or kube-dns service>" >> /etc/resolv.conf 
```

> **INFO**
>
> Refer to [Advanced settings configuration in WSL](https://learn.microsoft.com/en-us/windows/wsl/wsl-config) for configuring DNS in Windows Subsystem for Linux (WSL2).

### Label Kubernetes node

Cumulocity IoT Core deployment needs kubernetes node to be labelled correctly. The node needs to have the label `nodetype=core`

Run this command to label the first node (in case your cluster has multiple nodes) returned by the 'get nodes' command.

```bash
# Labels the first node returned by the 'get nodes' command with nodetype=core
kubectl label nodes $(kubectl get nodes -o=jsonpath='{.items[0].metadata.name}') nodetype=core
```

### Prepare namespace

You need to create a namespace with Edge CR name and Kubernetes Secrets in that namespace necessary before deploying Edge.

#### Create namespace

Run this command after replacing `<EDGE-CR-NAME>` with Edge CR name, to create a Kubernetes namespace.

```bash
#
# Create a Kubernetes namespace
# Replace <EDGE-CR-NAME> with Edge CR name.
#
kubectl create namespace <EDGE-CR-NAME>
```

#### Create Secrets

Create Secrets to securely supply the Edge repository credentials, license, admin user credentials and other details to the Edge Operator.

Sample secret manifest files can be downloaded from [Secret manifest files](https://github.com/SoftwareAG/edge-k8s-operator-docs/tree/main/samples/secret)

> **INFO**
> 
> The Operator fetches the secrets from the namespace with the name of the Edge CR. Create these secrets before deploying or updating the Edge.

> **CAUTION**
>
> Kubernetes Secrets are, by default, stored unencrypted in the API server's underlying data store (etcd). Anyone with API access can retrieve or modify a Secret, and so can anyone with access to etcd. Additionally, anyone who is authorized to create a Pod in a namespace can use that access to read any Secret in that namespace; this includes indirect access such as the ability to create a Deployment.
>
> Follow the approach recommended by the Kubernetes distribution you are using to secure the secrets.

* Secret for supplying the Software AG Registry (registry.c8y.io) credentials to the Cumulocity IoT Edge Operator.
  The Operator explicitly searches for the secret named `sag-registry-credentials`, so you can't change its name. See [Software AG Registry Credentials Secret](04-edge-custom-resource-definition#software-ag-registry-credentials-secret) for details.

* Secret for supplying the Edge license key to the Cumulocity IoT Edge Operator.
  The name of this secret should be supplied to `spec.licenseSecretName` field of Edge CR. See [License Secret](04-edge-custom-resource-definition#license-secret) for details.

* Secret for supplying the management/edge tenant's admin credentials to the Cumulocity IoT Edge Operator.
  The name of this secret should be supplied to `spec.adminCredentialsSecretName` field of Edge CR. See [Admin Credentials Secret](04-edge-custom-resource-definition#admin-credentials-secret) for details.

* Secret for supplying the TLS Key/Certificates to the Cumulocity IoT Edge Operator.This secret is optional. If not provided the Operator generates and assigns self-signed certificates.
  The name of this secret should be supplied to `spec.tlsSecretName` field of Edge CR. See [TLS Secret](04-edge-custom-resource-definition#tls-secret) for details.

* Secret for supplying credentials to connect to an externally hosted MongoDB server, to the Cumulocity IoT Edge Operator. This secret is optional. Only required if you want this Edge deployment to use an externally hosted MongoDB server.
  The name of this secret should be supplied to `mongoDb.credentialsSecretName` field of Edge CR. See [MongoDB Credentials Secret](04-edge-custom-resource-definition#mongodb-credentials-secret) for details.

* Secret for supplying credentials to connect to an externally hosted Docker Registry (used to store Cumulocity microservice images) to the Cumulocity IoT Edge Operator. This secret is optional. Only required if you want this Edge deployment to use an externally hosted Docker Registry.
  The name of this secret should be supplied to `microservicesRegistry.credentialsSecretName` field of Edge CR. See [Microservices registry credentials secret](04-edge-custom-resource-definition#microservices-registry-credentials-secret) for details.

* Secret for supplying server certificate of an externally hosted Docker Registry (used to store Cumulocity microservice images) to the Cumulocity IoT Edge Operator. This secret is optional. Only required if you want this Edge deployment to use an externally hosted Docker Registry.
  The name of this secret should be supplied to `microservicesRegistry.tlsSecretName` field of Edge CR. See [Microservices Registry TLS secret](04-edge-custom-resource-definition#microservices-registry-tls-secret) for details.

Create a manifest file with the required secrets and run this command passing the file you created.

```bash
#
# Create Secrets to provide the Edge repository credentials, license, admin user credentials to the Edge Operator.
# 
kubectl apply -f <PATH-TO-FILE>/secrets.yaml
```

### Create Edge Custom Resource (CR)

Refer to the [Edge Custom Resource Definition](04-edge-custom-resource-definition) for structure of the Edge custom resource (CR) YAML file you need to create. You can edit the CR file at any time to make changes and manage the Edge deployment.

Find below a [Sample CR](https://raw.githubusercontent.com/SoftwareAG/edge-k8s-operator-docs/main/samples/cr/v1/cumulocity-iot-edge-cr.yaml).

```
---
#
# This CR deploys Edge version 1014.0.0 named 'cumulocity-iot-edge', with the below details
#  - myown.iot.com domain with self-signed tls certificates
#  - Cumulocity IoT Core and related pods in 'cumulocity-iot-edge' namespace
#  - MongoDB in the 'cumulocity-iot-edge-mongodb' namespace
#  - Docker Registry in the 'cumulocity-iot-edge-microservices-registry' namespace
#  - Logging components in the 'cumulocity-iot-edge-logging' namespace
#  - Apama, Smart Rules, Device Simulator and OPCUA Management Server microservices in the 'cumulocity-iot-edge-microservices' namespace
#  - Administration, Cockpit, Device Management and Apama Streaming Analytics applications
#

apiVersion: edge.cumulocity.com/v1
kind: Edge
metadata:
  name: cumulocity-iot-edge
spec:
  version: 1014.0.0
  licenseSecretName: license-secret
  company: IoT Company
  domain: myown.iot.com
  adminCredentialsSecretName: admin-credentials-secret
```

This CR deploys Edge version 1014.0.0 named **"cumulocity-iot-edge"**, with the below details
* myown.iot.com domain with self-signed tls certificates
* Cumulocity IoT Core and related pods in `cumulocity-iot-edge` namespace
* MongoDB in the `cumulocity-iot-edge-mongodb` namespace
* Docker Registry in the `cumulocity-iot-edge-microservices-registry` namespace
* Logging components in the `cumulocity-iot-edge-logging` namespace
* Apama, Smart Rules, Device Simulator and OPCUA Management Server microservices in the `cumulocity-iot-edge-microservices` namespace
* Administration, Cockpit, Device Management and Apama Streaming Analytics applications

### Deploy Edge

Use the custom resource YAML file you created to deploy Edge.

For example, you can deploy [cumulocity-iot-edge-cr.yaml](https://raw.githubusercontent.com/SoftwareAG/edge-k8s-operator-docs/main/samples/cr/v1/cumulocity-iot-edge-cr.yaml) file with

```bash
kubectl apply -f cumulocity-iot-edge-cr.yaml
```

### Create Services 

Kubernetes Service is an abstract way to expose an application running on a set of Pods as a network service. In the case of Edge, the Cumulocity Core pods need to be exposed as services for you to access the Platform over HTTP and MQTT.

Sample Service definitions are available in [Service definitions](https://github.com/SoftwareAG/edge-k8s-operator-docs/tree/main/samples/service)

For example, you can create services in [cumulocity-iot-edge-service-http.yaml](https://raw.githubusercontent.com/SoftwareAG/edge-k8s-operator-docs/main/samples/service/cumulocity-iot-edge-service-http.yaml) and [cumulocity-iot-edge-service-mqtt.yaml](https://raw.githubusercontent.com/SoftwareAG/edge-k8s-operator-docs/main/samples/service/cumulocity-iot-edge-service-mqtt.yaml) files with

```bash
kubectl apply -f cumulocity-iot-edge-service-http.yaml
kubectl apply -f cumulocity-iot-edge-service-mqtt.yaml
```

### Create Ingress routes

Kubernetes Ingress is an API object that manages external access to the services in a cluster, typically HTTP. In the case of Edge, you need to create an Ingress object for the `http-service` you created in the previous step.

You must have an Ingress controller to satisfy an Ingress. Only creating an Ingress resource has no effect. K3s and K3d installations by default deploy [Traefik](https://doc.traefik.io/traefik/providers/kubernetes-ingress/) ingress controller is deployed by default when starting the server in K3s and K3d installations. 

For example, you can create Ingress in [cumulocity-iot-edge-ingress-traefik.yaml](https://raw.githubusercontent.com/SoftwareAG/edge-k8s-operator-docs/main/samples/ingress/cumulocity-iot-edge-ingress-traefik.yaml), a sample Ingress definition for Edge using Traefik with,

```bash
kubectl apply -f cumulocity-iot-edge-ingress-traefik.yaml
```

### Verify Edge deployment

Use `kubectl get pods --all-namespaces` to check the pods to confirm the status. It may take several minutes for the pods to provision resources, initialize, and start running. Before you continue, please wait for the pods in the `cumulocity-iot-edge*` namespaces to switch to the Running state.

**Sample output:**
```
NAMESPACE                                   NAME                                                              READY   STATUS      RESTARTS      AGE
kube-system                                 helm-install-traefik-crd-p2h5r                                    0/1     Completed   0             48m
kube-system                                 helm-install-traefik-xsfd2                                        0/1     Completed   1             48m
kube-system                                 svclb-traefik-c459eb22-9n62v                                      2/2     Running     2 (44m ago)   48m
kube-system                                 local-path-provisioner-7b7dc8d6f5-f5bx9                           1/1     Running     2 (43m ago)   48m
kube-system                                 coredns-b96499967-2jftr                                           1/1     Running     1 (44m ago)   48m
edge-k8s-operator-system                    edge-k8s-operator-controller-manager-6bcb6bd68d-fcrw9             2/2     Running     2 (31m ago)   42m
kube-system                                 traefik-7cd4fcff68-wx2hq                                          1/1     Running     1 (44m ago)   48m
kube-system                                 metrics-server-668d979685-znzsl                                   1/1     Running     2 (43m ago)   48m
cumulocity-iot-edge-logging                 logging-operator-6b5fcd96c8-fg8kr                                 1/1     Running     0             28m
cumulocity-iot-edge-logging                 eventtailer-event-tailer-0                                        1/1     Running     0             28m
cumulocity-iot-edge-logging                 logging-fluentd-configcheck-2d952d7b                              0/1     Completed   0             28m
cumulocity-iot-edge-logging                 logging-fluentbit-95hjf                                           1/1     Running     0             28m
cumulocity-iot-edge-logging                 logging-fluentd-0                                                 2/2     Running     0             28m
cumulocity-iot-edge-mongodb                 edge-mongodb-sharded-configsvr-0                                  1/1     Running     0             28m
cumulocity-iot-edge-mongodb                 edge-mongodb-sharded-mongos-544b887465-srttl                      1/1     Running     0             28m
cumulocity-iot-edge-microservices-registry  internal-registry-6759dd6644-sm5bz                                1/1     Running     0             27m
cumulocity-iot-edge-mongodb                 edge-mongodb-sharded-shard0-data-0                                1/1     Running     0             28m
cumulocity-iot-edge                         c8ycore-sts-0                                                     3/3     Running     0             27m
cumulocity-iot-edge-microservices           smartrule-scope-management-deployment-5b794f9864-xzbkz            1/1     Running     0             22m
cumulocity-iot-edge-microservices           device-simulator-scope-management-deployment-65545fccb8-kcwz8     1/1     Running     0             18m
cumulocity-iot-edge-microservices           apama-ctrl-scope-edge-deployment-6778648fb4-vddhl                 1/1     Running     0             12m
kube-system                                 svclb-cumulocity-iot-edge-mqtt-d7d0acf8-wlcm6                     2/2     Running     0             10m
cumulocity-iot-edge-microservices           ssl-management-server-scope-management-deployment-7dbdb979zr8dq   1/1     Running     0             12m
```

## Accessing Edge

To connect to Edge, you need to find the IP address on which Ingress is running. Use `kubectl get ingress --all-namespaces` to list all Ingress controllers running in the cluster. You can connect to the Edge on the IP address of the Ingress you deployed in the [Create Ingress routes](#create-ingress-routes) step.

Below is the sample output of the get ingress command.

```
NAMESPACE             NAME                          CLASS    HOSTS   ADDRESS              PORTS   AGE
cumulocity-iot-edge   cumulocity-iot-edge-ingress   <none>   *       X.X.X.X **REDACTED   80      16s
```

### Configuring access through domain name

The Cumulocity IoT Edge is accessible using the domain name configured as part of the deployment in the Edge CR. In the [Sample CR](https://raw.githubusercontent.com/SoftwareAG/edge-k8s-operator-docs/main/samples/cr/v1/cumulocity-iot-edge-cr.yaml), we used `myown.iot.com`.

There are two ways to configure the accessibility with the domain names

1. Add an entry of the domain name and IP mapping in the DNS servers.
2. Add the host name alias in `/etc/hosts` or `C:\Windows\System32\drivers\etc\hosts` to access Edge through the domain name. This needs to be performed on each client host from which the Edge is accessed.

> **INFO**
> 
> The first option is always preferable so that the Edge is accessible over LAN.

### Accessing through domain name

Enter the URL `https://myown.iot.com` in the browser.

The Edge login screen appears. Log in with your credentials provided during the installation in [admin-credentials-secret.yaml](https://raw.githubusercontent.com/SoftwareAG/edge-k8s-operator-docs/main/samples/secret/admin-credentials-secret.yaml).

> **INFO**
> 
> Please refer to [Device integration using MQTT](https://cumulocity.com/guides/10.14.0/device-sdk/mqtt/) for connecting your devices over MQTT.

## Accessing logs

The Operator deploys and configures a Fluent Bit daemonset on the node to collect container and application logs from the node file system. Fluent Bit queries the Kubernetes API, enriches the logs with metadata about the pods (in the Edge Namespaces), and transfers both logs and metadata to Fluentd. Fluentd receives, filters, and persists the logs in the node's file system.

You can find the logs, including the ones from the Edge Operator, at `/var/log/cumulocity-iot-edge/<EDGE-CR-NAME>`. Logs for the sample deployment can be found under `/var/log/cumulocity-iot-edge/cumulocity-iot-edge` folder.

## Troubleshooting

