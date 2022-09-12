
> **CAUTION**
>
> Eary access release of the Cumulocity IoT Edge Kubernetes Operator is not ready for production deployments. Software AG doesn't support upgrades of the Edge deployments done using this version of the Operator.

## System Requirements

The Edge Kubernetes Operator deploys and manages Cumulocity IoT Edge, version 1014.0.x.

The Operator is supported on the following lightweight Kubernetes distributions:
* K3s version 1.21.x
* K3d version 5.2.x

### K3s

K3s is a certified lightweight Kubernetes distribution for IoT * Edge computing. K3s is packaged as a single <50MB binary that reduces the dependencies and steps needed to install, run and auto-update a production Kubernetes cluster. Refer to [Installing K3s](https://rancher.com/docs/k3s/latest/en/installation/) for the installation instructions.

### K3d

K3d is a lightweight wrapper to run K3s in docker. K3d makes it very easy to create single-node K3s clusters in docker, e.g. for local development on Kubernetes. Refer to [Installing K3d](https://k3d.io/v5.3.0/#installation) for the installation instructions.

> **INFO**
>
> If you want to manage the Kubernetes cluster from a remote machine, you will need `kubectl` installed on your client machine. Refer to [Installing kubectl](https://kubernetes.io/docs/tasks/tools/#kubectl) for the installation instructions. Ensure you verify and update the [kubectl configuration](https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/#verify-kubectl-configuration) after installation.


## Install Operator

A Helm chart is provided for installing the Edge Kubernetes Operator. To begin, create a new **single node** Kubernetes cluster with the Kubernetes distribution of your choice, and configure kubectl to use that cluster. See the [System Requirements page](#system-requirements) for the supported Kubernetes distributions and versions.


> **INFO**
>
> To use Helm charts, you need to install Helm v3. Refer to [Installing Heml](https://helm.sh/docs/intro/install/) for the installation instructions.

### Requirements

For installing the Operator, you need a license key and credentials to access the Cumulocity IoT Edge repository. Please contact Andrej Schreiner (email: Andrej.Schreiner@softwareag.com), Product Manager, to get the necessary details.

### Get Helm Charts

Run this command after replacing `<EDGE_REPO_USERNAME>` and `<EDGE_REPO_PASSWORD>` with the Edge repository credentials you received, to add the Operator Helm charts repository to your helm and fetch the charts.

```bash
#
# Add the Operator Helm charts repository to your helm.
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

By default, the Operator is deployed in `edge-k8s-operator-system` namespace. However, you can override by providing the `--namespace` and `--create-namespace` _(to create namespace if not present)_ options to the command.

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
# Pass --namespace and --create-namespace options to deploy in a specific namespace
helm install edge-k8s-operator edge_repo/edge-operator --version ${EDGE_OPERATOR_VERSION} --set "imageCredentials.username=${EDGE_REPO_USERNAME}" --set "imageCredentials.password=${EDGE_REPO_PASSWORD}"
```

> **INFO**
>
> We recommend not using the Edge Custom Resource (CR) name as Kubernetes Operator's namespace, as it is used for deploying one of the Edge components.


## Install Edge

To use the Edge Kubernetes Operator to deploy Cumulocity IoT Edge, create an Edge Custom Resource (CR) file which describes the Edge deployment. Then use `kubectl` to apply that configuration file to your Kubernetes cluster.

### Requirements

Before deploying the Cumulocity IoT Edge, you must [Install Operator](#install-operator) on your Kubernetes cluster using Helm.

### Domain Name System (DNS) setup

Kubernetes doesn't use CoreDNS server to resolve hostnames, rather it uses DNS servers listed in the `/etc/resolv.conf` of the Operating System. As the Cumulocity Core Platform needs DNS to resolve the microservices registry (Docker registry) host, you need to update `/etc/resolv.conf` file to add the IP address of the CoreDNS server to the top of the nameserver list.

Add `nameserver <IP address of CoreDNS>` to `/etc/resolv.conf` file.

If you are using Ubuntu 18.04 or later, the resolv.conf file is actually a symbolic link managed by Resolve daemon. In this case, you need to disable ResolveD before updating the file.

```bash
# Stop ResolveD service
sudo systemctl disable systemd-resolved.service
sudo systemctl stop systemd-resolved

# Remove the symbolic link created by the ResolveD
rm /etc/resolv.conf

# Create a new resolv.conf
touch /etc/resolv.conf
echo "nameserver <IP address of CoreDNS>" >> /etc/resolv.conf
echo "nameserver 8.8.8.8" >> /etc/resolv.conf
```

### Label Kubernetes node

Cumulocity core deployment needs kubernetes node to be labeled correctly. Node needs to have the label `nodetype=core`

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

Create Secrets to supply the Edge repository credentials, license, admin user credentials and other details securely to the Edge Operator.

Sample secret manifest files can be downloaded from [Secret manifest files](https://github.com/SoftwareAG/edge-k8s-operator-docs/tree/main/samples/secret)

> **INFO** The Operator fetches the secrets from the namespace with the name of the Edge CR. Create these secrets before deploying or updating the Edge.

> **CAUTION**
>
> Kubernetes Secrets are, by default, stored unencrypted in the API server's underlying data store (etcd). Anyone with API access can retrieve or modify a Secret, and so can anyone with access to etcd. Additionally, anyone who is authorized to create a Pod in a namespace can use that access to read any Secret in that namespace; this includes indirect access such as the ability to create a Deployment.
>
> Follow the approach recommended by the Kubernetes distribution you are using to secure the secrets.

* Secret for supplying the Software AG Registry (registry.c8y.io) credentials to the Cumulocity IoT Edge Operator.
  The Operator explicitly searches for the secret named `sag-registry-credentials`, so you can't change its name. See [Software AG Registry Credentials Secret](04-edge-custom-resource-definition#software-ag-registry-credentials-secret) for details.

* Secret for supplying the Edge license key to the Cumulocity IoT Edge Operator.
  Name of this secret should be supplied to `spec.licenseSecretName` field of Edge CR. See [License Secret](04-edge-custom-resource-definition#license-secret) for details.

* Secret for supplying the management/edge tenant's admin credentials to the Cumulocity IoT Edge Operator.
  Name of this secret should be supplied to `spec.adminCredentialsSecretName` field of Edge CR. See [Admin Credentials Secret](04-edge-custom-resource-definition#admin-credentials-secret) for details.

* Secret for supplying the TLS Key/Certificates to the Cumulocity IoT Edge Operator.This secret is optional. If not provided the Operator generates and assigns self-signed certificates.
  Name of this secret should be supplied to `spec.tlsSecretName` field of Edge CR. See [TLS Secret](04-edge-custom-resource-definition#tls-secret) for details.

* Secret for supplying credentials to connect to an externally hosted MongoDB server, to the Cumulocity IoT Edge Operator. This secret is optional. Only required if you want this Edge deployment to use an externally hosted MongoDB server.
  Name of this secret should be supplied to `mongoDb.credentialsSecretName` field of Edge CR. See [MongoDB Credentials Secret](04-edge-custom-resource-definition#mongodb-credentials-secret) for details.

* Secret for supplying credentials to connect to an externally hosted Docker Registry (used to store Cumulocity microservice images) to the Cumulocity IoT Edge Operator. This secret is optional. Only required if you want this Edge deployment to use an externally hosted Docker Registry.
  Name of this secret should be supplied to `microservicesRegistry.credentialsSecretName` field of Edge CR. See [Microservices registry credentials secret](04-edge-custom-resource-definition#microservices-registry-credentials-secret) for details.

* Secret for supplying server certificate of an externally hosted Docker Registry (used to store Cumulocity microservice images) to the Cumulocity IoT Edge Operator. This secret is optional. Only required if you want this Edge deployment to use an externally hosted Docker Registry.
  Name of this secret should be supplied to `microservicesRegistry.tlsSecretName` field of Edge CR. See [Microservices Registry TLS secret](04-edge-custom-resource-definition#microservices-registry-tls-secret) for details.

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
  company: iot.com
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

For example, you can deploy `cumulocity-iot-edge-cr.yaml` file with

```bash
kubectl apply -f cumulocity-iot-edge-cr.yaml
```

### Create Services and Ingress routes

TODO:

### Verify Edge deployment

TODO:

## Connect to Edge

TODO:

## Accessing logs

TODO:

## Troubleshooting

TODO:

