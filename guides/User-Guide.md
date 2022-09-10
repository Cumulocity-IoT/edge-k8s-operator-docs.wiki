
# Getting Started

# Edge Custom Resource Definition

Edge deployment settings are in the Edge Custom Resource (CR) YAML file. You can edit this file to make changes to your Edge deployment.

The [Custom Resource Definition (CRD)](https://raw.githubusercontent.com/SoftwareAG/edge-k8s-operator-docs/main/crd/v1/edge.cumulocity.com_edges.yaml) specifies the CR the Operator uses to manage Edge.

## Configuration

The initial part of the CR defines the CRD details, and the Edge deployment's name, referred to in this document as **`EDGE-CR-NAME`**.

```
apiVersion: edge.cumulocity.com/v1
kind: Edge
metadata:
  name: <EDGE-CR-NAME>
```

## Spec

The spec section defines the Edge deployment's configurations.

Field | Required | Type | Default | Description
----- | -------- | ---- | ------- | -----------
version | Yes | String |  | Cumulocity IoT Edge version to deploy.
licenseSecretName | Yes | String |  | Name of the Kubernetes Secret containing the Edge license key. See [License Secret](#license-secret) for details. <p>**Note:** The Operator fetches this secret from the namespace with the name of the Edge CR. Create this secret before deploying or updating the Edge.
company | Yes | String |  | Name of the edge tenant, e.g. the company's name.
domain | Yes | String |  | A fully qualified domain name. <p>For example, “myown.iot.com”. Here, you must have the Edge license for the domain name iot.com or myown.iot.com.
tlsSecretName| No | String | The Operator generates and assigns self-signed certificates. | Name of the Kubernetes Secret containing the TLS key and certificates for the name specified in the `spec.domain` field. See [TLS Secret](#tls-secret) for details. <p>**Note:** The Operator fetches this secret from the namespace with the name of the Edge CR. Create this secret before deploying or updating the Edge.
adminCredentialsSecretName| Yes | String |  | Name of the Kubernetes Secret containing the management/edge tenant's admin credentials. See [Admin Credentials Secret](#admin-credentials-secret) for details. <p>**Note:** The Operator fetches this secret from the namespace with the name of the Edge CR. Create this secret before deploying or updating the Edge.
core | Yes | Structure |  | Cumulocity IoT platform configurations. See [Cumulocity IoT Core configurations](#cumulocity-iot-core-configurations) for details.
microservices. | No | Array of Structure | The Operator deploys all the default Cumulocity microservices, which include the Apama, Smart Rules, SSL Management Server, Device Simulator and OPCUA Management Server microservices. |  Specify resources to allocate to a Cumulocity microservice and also to skip deploying the Device Simulator and/or OPCUA Management Server. See [Microservices](#microservices) for details.
applications | No | Array of Structure | The Operator deploys all default applications, which include the Administration, Cockpit, Device Management and Apama Streaming Analytics applications. | Specify the applications to skip deploying. For example, Apama Streaming Analytics application.  See [Applications](#applications) for details.
mongoDb | No | Structure | The Operator deploys a MongoDB server. |  See [MongoDB](#mongodb) for details.
microservicesRegistry | No | Structure | The Operator deploys a Docker registry (used to store Cumulocity microservice images). | See [Microservices Registry](#microservices-registry) for details.

## License Secret

Specifies the name of the Kubernetes Secret containing the Edge license key. The Operator fetches this secret from the namespace with the name of the Edge CR. Create this secret before deploying or updating the Edge. 

See sample [License secret manifest](https://raw.githubusercontent.com/SoftwareAG/edge-k8s-operator-docs/main/samples/secret/license-secret.yaml) file.

This secret should contain the fields described in the table below.

Field | Required | Type | Default | Description
----- | -------- | ---- | ------- | -----------
licence | Yes | String |  | Edge license key.

## TLS Secret

Specifies the name of the Kubernetes Secret containing the TLS Key/Certificates for the domain. The Operator fetches this secret from the namespace with the name of the Edge CR. Create this secret before deploying or updating the Edge.

See sample [TLS secret manifest](https://raw.githubusercontent.com/SoftwareAG/edge-k8s-operator-docs/main/samples/secret/tls-secret.yaml) file.

This secret should contain the fields described in the table below.

Field | Required | Type | Default | Description
----- | -------- | ---- | ------- | -----------
key | Yes | String |  | Private key for the domain.
certificateChain | Yes | String |  | Certificate chain of the private key for the domain.

## Admin Credentials Secret

Specifies the name of the Kubernetes Secret containing the management/edge tenant's admin credentials. The Operator fetches this secret from the namespace with the name of the Edge CR. Create this secret before deploying or updating the Edge.

See sample [Admin credentials secret manifest](https://raw.githubusercontent.com/SoftwareAG/edge-k8s-operator-docs/main/samples/secret/admin-credentials-secret.yaml) file.

This secret should contain the fields described in the table below.

Field | Required | Type | Default | Description
----- | -------- | ---- | ------- | -----------
username | Yes | String |  | admin username of the management and edge tenants.
password | Yes | String |  | admin user's password.
email | Yes | String |  | admin user's email id.

## Cumulocity IoT Core configurations

Core spec specifies the fields to configure Cumulocity IoT Core node and its resource limits.

Field | Required | Type | Default | Description
----- | -------- | ---- | ------- | -----------
coreValues | No | Structure |  | Cumulocity IoT Core node configurations. See [Cumulocity IoT Core values](#cumulocity-iot-core-values) for details
resources | No | Structure | Defaults to CPU Limit: 4000m, Memory Limit: 6G, CPU Requests: 1000m, Memory Requests: 1G | Specify resource limits for the Cumulocity IoT Core node container. See [Resource Limits Spec](#resource-limits-spec) for details.

## Cumulocity IoT Core values

Core values spec specifies the fields to configure Cumulocity IoT Core node.

Field | Required | Type | Default | Description
----- | -------- | ---- | ------- | -----------
managementTenantAllowedIPBlocks | No | Array of String | Defaults to allow all | Specify the IP address blocks to allow access to the Management tenant from only a specific range of IP addresses. Allowed to add multiple blocks. For example, 10.0.0.0/8
edgeTenantAllowedIPBlocks | No | Array of String | Defaults to allow all | Specify the IP address blocks to allow access to the Edge tenant from only a specific range of IP addresses. Allowed to add multiple blocks.

## Microservices

Microservices spec allows to specify resources to allocate to a Cumulocity microservice and also to skip deploying the Device Simulator and/or OPCUA Management Server. If not specified, the Operator deploys all the default Cumulocity microservices, which include the Apama, Smart Rules, SSL Management Server, Device Simulator and OPCUA Management Server microservices.

Field | Required | Type | Default | Description
----- | -------- | ---- | ------- | -----------
name | Yes | String |  | Name of the Cumulocity microservice. Allowed values are apama-ctrl, smartrule, ssl-management-server, device-simulator and opcua-mgmt-service
disable | No | boolean | false | Specify 'true' to, not deploy or undeploy the microservice. <p>**Note:** Only device-simulator and opcua-mgmt-service services can be undeployed, as the rest of the services are essential for the functioning of the Cumulocity IoT Platform.  
resources | No | Structure | | Specify resource limits for the microservice container. See [Resource Limits Spec](#resource-limits-spec) for details.

## Applications
Applications spec allows to specify the applications to skip deploying. For example, Apama Streaming Analytics application. If not specified, the Operator deploys all default applications, which include the Administration, Cockpit, Device Management and Apama Streaming Analytics applications.

Field | Required | Type | Default | Description
----- | -------- | ---- | ------- | -----------
name | Yes | String |  | Name of the Cumulocity application. Allowed value is streaming-analytics
disable | No | boolean | false | Specify 'true' to, not deploy or undeploy the application. <p>**Note:** Only streaming-analytics application can be undeployed, as the rest of the applications are essential for the functioning of the Cumulocity IoT Platform.

## MongoDb

This field is necessary when this Edge deployment needs to be configured to use an externally hosted MongoDB server or to specify resource limits for the MongoDB server containers deployed by the Operator.

Field | Required | Type | Default | Description
----- | -------- | ---- | ------- | -----------
host | No | String | The Operator deploys a MongoDB server. | Hostname/connection string to connect to an externally hosted MongoDB server.
credentialsSecretName | No | String |  | Name of the Kubernetes Secret containing the credentials and sharded key to connect to an externally hosted MongoDB server. See [MongoDB Credentials Secret](#mongodb-credentials-secret) for details. <p>**Note:** The Operator fetches this secret from the namespace with the name of the Edge CR. Create this secret before deploying or updating the Edge.
mongosResources | No | Structure | Defaults to CPU Limit: 4000m, Memory Limit: 6G, CPU Requests: 1000m, Memory Requests: 1G | Specify resource limits for the mongos container. See [Resource Limits Spec](#resource-limits-spec) for details.
configSvrResources | No | Structure | Defaults to CPU Limit: 4000m, Memory Limit: 6G, CPU Requests: 1000m, Memory Requests: 1G | Specify resource limits for the config server container. See [Resource Limits Spec](#resource-limits-spec) for details.
shardSvrResources | No | Structure | Defaults to CPU Limit: 4000m, Memory Limit: 6G, CPU Requests: 1000m, Memory Requests: 1G | Specify resource limits for the shard server container. See [Resource Limits Spec](#resource-limits-spec) for details.
arbiterResources | No | Structure | Defaults to CPU Limit: 4000m, Memory Limit: 6G, CPU Requests: 1000m, Memory Requests: 1G | Limits the Specify resource limits for the arbiter container. See [Resource Limits Spec](#resource-limits-spec) for details.

## MongoDB Credentials Secret

Specifies the name of the Kubernetes Secret containing the credentials to connect to an externally hosted MongoDB server. The Operator fetches this secret from the namespace with the name of the Edge CR. Create this secret before deploying or updating the Edge.

See sample [MongoDB credentials secret manifest](https://raw.githubusercontent.com/SoftwareAG/edge-k8s-operator-docs/main/samples/secret/mongodb-credentials-secret.yaml) file.

This secret should contain the fields described in the table below.

Field | Required | Type | Default | Description
----- | -------- | ---- | ------- | -----------
username | Yes | String |  | Username to connect to an externally hosted MongoDB server.
password | Yes | String |  | Password to connect to an externally hosted MongoDB server.
shardedKey | Yes | String |  | Sharded key to connect to an externally hosted MongoDB server.

## Microservices Registry

This field is necessary when this Edge deployment needs to be configured to use an externally hosted Docker registry or to specify resource limits for the Docker registry containers deployed by the Operator.

Field | Required | Type | Default | Description
----- | -------- | ---- | ------- | -----------
url | No | String | The Operator deploys a Docker registry. | URL to connect to an externally hosted Docker registry.
credentialsSecretName | No | String |  | Name of the Kubernetes Secret containing the credentials to connect to an externally hosted Docker registry. See [Microservices registry credentials secret](#microservices-registry-credentials-secret) for details. <p>**Note:** The Operator fetches this secret from the namespace with the name of the Edge CR. Create this secret before deploying or updating the Edge.
tlsSecretName | No | String |  | Name of the Kubernetes Secret containing the server certificate of an externally hosted Docker registry. See [Microservices Registry TLS secret](#microservices-registry-tls-secret) for details. <p>**Note:** The Operator fetches this secret from the namespace with the name of the Edge CR. Create this secret before deploying or updating the Edge.
resources | No | Structure | Defaults to CPU Limit: 4000m, Memory Limit: 6G, CPU Requests: 1000m, Memory Requests: 1G | Specify resource limits for the Docker Registry container. See [Resource Limits Spec](#resource-limits-spec) for details.

## Microservices Registry Credentials Secret

Specifies the name of the Kubernetes Secret containing the credentials to connect to an externally hosted Docker registry (used to store Cumulocity microservice images). The Operator fetches this secret from the namespace with the name of the Edge CR. Create this secret before deploying or updating the Edge.

See sample [Microservices registry credentials secret manifest](https://raw.githubusercontent.com/SoftwareAG/edge-k8s-operator-docs/main/samples/secret/microservices-registry-credentials-secret.yaml) file.

This secret should contain the fields described in the table below.

Field | Required | Type | Default | Description
----- | -------- | ---- | ------- | -----------
username | Yes | String |  | Username to connect to an externally hosted Docker registry.
password | Yes | String |  | Password to connect to an externally hosted Docker registry.

## Microservices Registry TLS Secret

Specifies the name of the Kubernetes Secret containing the server certificate of an externally hosted Docker registry. The Operator fetches this secret from the namespace with the name of the Edge CR. Create this secret before deploying or updating the Edge.

See sample [Microservices registry TLS secret manifest](https://raw.githubusercontent.com/SoftwareAG/edge-k8s-operator-docs/main/samples/secret/microservices-registry-tls-secret.yaml) file.

This secret should contain the fields described in the table below.

Field | Required | Type | Default | Description
----- | -------- | ---- | ------- | -----------
certificate | Yes | String |  | Externally hosted Docker Registry's server certificate.

## Resource Limits Spec

Structure for specifying the resource limits for the Operator deployed containers.

Field | Required | Type | Default | Description
----- | -------- | ---- | ------- | -----------
limitCpu | No | String |  | Specific CPU limit in cpu units. For example, 1000m or 1
limitMemory | No | String |  | Specific memory limit in memory units. For example, 1000M or 1G
requestsCpu | No | String |  | Specific CPU requests in cpu units. For example, 1000m or 1
requestsMemory | No | String |  | Specific memory requests in memory units. For example, 1000M or 1G

## Software AG Registry Credentials Secret

This secret named `sag-registry-credentials` is required to supply the Software AG Registry (registry.c8y.io) credentials to the Operator. The Operator explicitly searches for the secret named `sag-registry-credentials`, so you can't change its name. Create this secret before deploying or updating the Edge.

See sample [Software AG Registry Credentials Secret manifest](https://raw.githubusercontent.com/SoftwareAG/edge-k8s-operator-docs/main/samples/secret/sag-registry-credentials-secret.yaml) file.

This secret should contain the fields described in the table below.

Field | Required | Type | Default | Description
----- | -------- | ---- | ------- | -----------
username | Yes | String |  | Edge Repo username you received.
password | Yes | String |  | Edge Repo password you received.

# Management

## Modify Edge deployment

The Edge Kubernetes Operator makes it easier for you to use Edge on Kubernetes. Instead of making changes to the Edge deployment by hand, you specify changes in the Edge CR file, then use `kubectl apply` to apply these changes. The Operator picks up on the changes and does what it needs to do in order to make them happen.

For this example assume that the Edge was deployed using the file [Sample CR](https://raw.githubusercontent.com/SoftwareAG/edge-k8s-operator-docs/main/samples/cr/v1/cumulocity-iot-edge-cr.yaml).

### Example Configuration Change

Change the `spec.domain` field to `edge.myown.iot.com` and if required update the [License Secret](#license-secret) accordingly.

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
  domain: edge.myown.iot.com
  adminCredentialsSecretName: admin-credentials-secret
```

Save the CR file, then use `kubectl` to apply the change.

```bash
kubectl apply -f cumulocity-iot-edge-cr-updated.yaml
```

Post this, follow the steps in [Verify Edge deployment](#verify-edge-deployment) to verify the Edge deployment.

## Version upgrade

The Operator follows the recreate update strategy to upgrade of the Edge deployment. 

The recreate update strategy is an all-or-nothing process that updates all aspects of the system at once with a brief downtime period. The Operator selects all outdated Pods and deactivates them at once. Once all old Pods are deactivated, the Operator creates updated Pods for the entire system. Edge is inoperable starting at the old Pod’s deactivation and ending once the final updated Pod is created.

For this example assume that cluster is deployed using the file [Sample CR](https://raw.githubusercontent.com/SoftwareAG/edge-k8s-operator-docs/main/samples/cr/v1/cumulocity-iot-edge-cr.yaml).

### Start the Upgrade

To upgrade the Edge deployment, change the `sepc.version` field in the Edge CR to the desired version.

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
  version: 1014.0.1
  licenseSecretName: license-secret
  company: iot.com
  domain: myown.iot.com
  adminCredentialsSecretName: admin-credentials-secret
```

Save the CR file, then use `kubectl` to apply the change.

```bash
kubectl apply -f cumulocity-iot-edge-cr-updated.yaml
```

Post this, follow the steps in [Verify Edge deployment](#verify-edge-deployment) to verify the Edge deployment.

## Undeploy Edge

You can undeploy Edge either by using the Edge CR file, or by deleting the cluster directly as you usually would.

Use `kubectl delete` to delete the Edge deployment using its CR file.

For example, you can undeploy `cumulocity-iot-edge` by executing this command.

```bash
kubectl delete -f cumulocity-iot-edge-cr.yaml
```

# Upgrade Operator
To upgrade the Operator you need to update the local edge-repo by following the steps described in [Get Helm Charts](#get-helm-charts).

Run this command after replacing `<EDGE-REPO-USERNAME>` and `<EDGE-REPO-PASSWORD>` with the credentials you received to deploy the Operator.

```bash
#
# Deploy the Cumulocity IoT Edge Kubernetes Operator.
#

# Replace <USERNAME> and <PASSWORD> with the credentials you received
EDGE-REPO-USERNAME=<USERNAME>
EDGE-REPO-PASSWORD=<PASSWORD>

# Resolves the latest version of the Operator
EDGE-OPERATOR-VERSION=$(helm search repo edge-repo -o json | jq -r '.[] | select(.name | contains("edge-operator")).version')

# Deploys the Operator
# Pass --namespace and --create-namespace options to deploy in a specific namespace
helm upgrade edge-k8s-operator edge-repo/edge-operator --version ${EDGE_VERSION} --set "imageCredentials.username=${EDGE-REPO-USERNAME}" --set "imageCredentials.password=${EDGE-REPO-PASSWORD}"
```

We recommend you to upgrade the Operator to the latest version. However, if you want to upgrade to a specific version, you can pass the version of the Operator to the `helm upgrade...` command via the option `--version`.
