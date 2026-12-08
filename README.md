# Hadoop Chart

This chart is modified from [stable/hadoop](https://github.com/helm/charts/tree/master/stable/hadoop) and [mgit-at/helm-hadoop-3](https://github.com/mgit-at/helm-hadoop-3) and has been updated to:

- use a multi-architecture Docker image and
- use the currently latest version of Hadoop.

This chart is primarily intended to be used for YARN and MapReduce job execution where HDFS is just used as a means to transport small artifacts within the framework and not for a distributed filesystem. Data should be read from cloud-based datastores such as Google Cloud Storage, S3, or Swift.

## Chart Details

## Installing the Chart

### Option 1: Install from the Helm Repository (Kubernetes < 1.25)

To install the chart with the release name `hadoop` using Helm 3:

```bash
helm repo add pfisterer-hadoop https://pfisterer.github.io/apache-hadoop-helm/
helm repo update
helm install hadoop pfisterer-hadoop/hadoop
```

### Option 2: Install from Source on Modern Kubernetes (Kubernetes $\ge$ 1.25)

Because the upstream chart defines `PodDisruptionBudget` resources using the deprecated `policy/v1beta1` API (removed in Kubernetes 1.25+), clone the chart locally and patch the API version to `policy/v1` before installing:

```bash
git clone https://github.com/pfisterer/apache-hadoop-helm.git
cd apache-hadoop-helm

# Linux (GNU sed):
sed -i 's|policy/v1beta1|policy/v1|g' templates/*.yaml

# macOS (BSD sed):
# sed -i '' 's|policy/v1beta1|policy/v1|g' templates/*.yaml

helm install hadoop .
```

*(Note: When installed with the release name `hadoop`, pod and service names are prefixed with `hadoop-hadoop-`, e.g., `hadoop-hadoop-yarn-rm-0`.)*

## Configuration

The following table lists the configurable parameters of the Hadoop chart and their default values.

| Parameter                              | Description                                                    | Default                                                           |
| -------------------------------------- | -------------------------------------------------------------- | ----------------------------------------------------------------- |
| `image.repository`                     | Hadoop image                                                   | `farberg/apache-hadoop`                                           |
| `image.tag`                            | Hadoop image tag                                               | `3.4.1`                                                           |
| `image.pullPolicy`                     | Pull policy for the images                                     | `IfNotPresent`                                                    |
| `hadoopVersion`                        | Version of Hadoop libraries being used                         | `3.4.1`                                                           |
| `antiAffinity`                         | Pod anti-affinity, `hard` or `soft`                            | `hard`                                                            |
| `hdfs.nameNode.pdbMinAvailable`        | PDB for HDFS NameNode                                          | `1`                                                               |
| `hdfs.nameNode.resources`              | Resources for the HDFS NameNode                                | `requests:memory=256Mi,cpu=10m,limits:memory=2048Mi,cpu=1000m`    |
| `hdfs.dataNode.replicas`               | Number of HDFS DataNode replicas                               | `1`                                                               |
| `hdfs.dataNode.pdbMinAvailable`        | PDB for HDFS DataNode                                          | `1`                                                               |
| `hdfs.dataNode.resources`              | Resources for the HDFS DataNode                                | `requests:memory=256Mi,cpu=10m,limits:memory=2048Mi,cpu=1000m`    |
| `hdfs.webhdfs.enabled`                 | Enable WebHDFS REST API                                        | `true`                                                            |
| `yarn.resourceManager.pdbMinAvailable` | PDB for the YARN ResourceManager                               | `1`                                                               |
| `yarn.resourceManager.resources`       | Resources for the YARN ResourceManager                         | `requests:memory=256Mi,cpu=10m,limits:memory=2048Mi,cpu=1000m`    |
| `yarn.nodeManager.pdbMinAvailable`     | PDB for the YARN NodeManager                                   | `1`                                                               |
| `yarn.nodeManager.replicas`            | Number of YARN NodeManager replicas                            | `1`                                                               |
| `yarn.nodeManager.parallelCreate`      | Create all NodeManager StatefulSet pods in parallel (K8s 1.7+) | `false`                                                           |
| `yarn.nodeManager.resources`           | Resource limits and requests for YARN NodeManager pods         | `requests:memory=2048Mi,cpu=1000m,limits:memory=2048Mi,cpu=1000m` |
| `persistence.nameNode.enabled`         | Enable/disable persistent volume                               | `false`                                                           |
| `persistence.nameNode.storageClass`    | Name of the StorageClass to use per your volume provider       | `-`                                                               |
| `persistence.nameNode.accessMode`      | Access mode for the volume                                     | `ReadWriteOnce`                                                   |
| `persistence.nameNode.size`            | Size of the volume                                             | `50Gi`                                                            |
| `persistence.dataNode.enabled`         | Enable/disable persistent volume                               | `false`                                                           |
| `persistence.dataNode.storageClass`    | Name of the StorageClass to use per your volume provider       | `-`                                                               |
| `persistence.dataNode.accessMode`      | Access mode for the volume                                     | `ReadWriteOnce`                                                   |
| `persistence.dataNode.size`            | Size of the volume                                             | `200Gi`                                                           |

---

## Customized Hadoop Base Docker Image

This image is modified from [comcast/kube-yarn](https://github.com/Comcast/kube-yarn/tree/add-hadoop-image-versions) and [mgit-at/helm-hadoop-3](https://github.com/mgit-at/helm-hadoop-3). Currently, native libraries are not included.

### Build and Push the Docker Image

```bash
# Set version
export HADOOP_VERSION=3.4.1

# Build
docker buildx build --push --platform "linux/arm64,linux/amd64" -t farberg/apache-hadoop:latest -t farberg/apache-hadoop:$HADOOP_VERSION .
```

### Testing with Minikube

If you are running locally with Minikube and want to try your images without pushing them to a registry, point your shell to the Minikube Docker daemon first:

```bash
eval $(minikube docker-env)
# Use the build command from above (without --push)
```

---

## Development

Help is always appreciated. Please create pull requests.

### Open Issues

- Include native libraries
- List of ports needs to be updated (cf. https://www.oreilly.com/library/view/big-data-analytics/9781788628846/5c5821cc-4a3d-498a-a3eb-23256cd79c8b.xhtml)

### Upload a New Version of the Chart

```bash
helm lint
helm package .
mv hadoop*.tgz docs/
helm repo index docs/ --url https://pfisterer.github.io/apache-hadoop-helm/
git add docs/
git commit -a -m "Updated helm repository"
git push origin master
```

## Changes

Version 1.3.0
- Update to Apache Hadoop 3.4.1

Version 1.2.0
- Initial release of this chart
- Use multi-architecture base image
- Apache Hadoop 3.3.2