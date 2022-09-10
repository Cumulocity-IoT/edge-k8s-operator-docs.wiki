
## Modify Edge deployment

The Edge Kubernetes Operator makes it easier for you to use Edge on Kubernetes. Instead of making changes to the Edge deployment by hand, you specify changes in the Edge CR file, then use `kubectl apply` to apply these changes. The Operator picks up on the changes and does what it needs to do in order to make them happen.

For this example assume that the Edge was deployed using the file [Sample CR](https://raw.githubusercontent.com/SoftwareAG/edge-k8s-operator-docs/main/samples/cr/v1/cumulocity-iot-edge-cr.yaml).

### Example Configuration Change

Change the `spec.domain` field to `edge.myown.iot.com` and if required update the [License Secret](04-edge-custom-resource-definition#license-secret) accordingly.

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

Post this, follow the steps in [Verify Edge deployment](03-getting-started#verify-edge-deployment) to verify the Edge deployment.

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

Post this, follow the steps in [Verify Edge deployment](03-getting-started#verify-edge-deployment) to verify the Edge deployment.

## Undeploy Edge

You can undeploy Edge either by using the Edge CR file, or by deleting the cluster directly as you usually would.

Use `kubectl delete` to delete the Edge deployment using its CR file.

For example, you can undeploy `cumulocity-iot-edge` by executing this command.

```bash
kubectl delete -f cumulocity-iot-edge-cr.yaml
```

