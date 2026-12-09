# Installation

## Deployment of iFIX Dashboard <a href="#deploy-mgramseva" id="deploy-mgramseva"></a>

Post infra setup (Kubernetes Cluster), the deployment has got 2 stages and 2 modes. We can see the stages first and then the modes.‌

### The 2 Modes of Deployment <a href="#the-2-modes-of-deployment" id="the-2-modes-of-deployment"></a>

Essentially,  iFix dashboard deployment means that we need to generate Kubernetes manifests for each service of the required OLAP components like a druid and metabase. We use the tool called Helm, which is an easy, effective and customizable packaging and deployment solution. So depending on where and which env you initiate the deployment there are 2 modes that you can deploy.‌

1. From[ **Local machine**](../../../installation/installation/local-setup.md) - whatever we are trying in this sample exercise so far.
2. Advanced: [**Setup CI/CD System**](ci-cd.md) like Jenkins - Depending on how you want to set up your CI/CD and the expertise the steps will vary, however here you can find how we eGov has set up an exemplar CI/CD on Jenkins and the pipelines are created automatically without any manual intervention.

You can choose the infra type and the env to either a [single fat server](https://druid.apache.org/docs/latest/operations/single-server.html) or a [distributed setup](https://druid.apache.org/docs/latest/tutorials/cluster.html) on Docker Compose or Kubernetes.
