
The Cumulocity IoT Edge Kubernetes Operator automates the deployment and management of the Cumulocity IoT Edge on Kubernetes. The Operator manages a [Custom Resource Definition (CRD)](https://raw.githubusercontent.com/SoftwareAG/edge-k8s-operator-docs/main/crd/v1/edge.cumulocity.com_edges.yaml) to extend the Kubernetes API for Cumulocity IoT Edge.

You can deploy and manage the Cumulocity IoT Edge on a Kubernetes cluster by updating Cumulocity IoT Edge Custom Resource (CR). Instead of making changes to the deployment by hand, you specify changes in the Cumulocity IoT Edge CR file and use `kubectl apply` to apply these changes. The Operator picks up the changes and does what it needs to do to make them happen.

This documentation includes a sample manifest [Cumulocity IoT Edge Manifest](https://raw.githubusercontent.com/SoftwareAG/edge-k8s-operator-docs/main/samples/cr/v1/cumulocity-iot-edge-manifest.yaml) you can use to deploy Edge on Kubernetes.

Henceforth, Cumulocity IoT Edge will be referred to as Edge.
