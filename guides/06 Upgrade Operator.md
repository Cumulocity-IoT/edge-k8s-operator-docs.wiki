
To upgrade the Operator you need to update the local edge-repo by following the steps described in [Get Helm Charts](03-getting-started#get-helm-charts).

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
