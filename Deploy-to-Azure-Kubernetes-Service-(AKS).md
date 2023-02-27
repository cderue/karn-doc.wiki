> **CONTENT**

- [Specifications](#specifications)
- [Pre-Requisites](#Pre-Requisites)
  - [Valid Azure Subscription](#Valid-Azure-Subscription)
  - [Install PowerShell](#Install-PowerShell)
  - [Install Azure CLI](#Install-Azure-CLI)
  - [Install HashiCorp Waypoint](#Install-HashiCorp-Waypoint)
  - [Install Kubectl](#Install-Kubectl)
- [Create The Kubernetes Cluster in AKS](#create-the-kubernetes-cluster-in-aks)
- [Configure Kubectl](#Configure-Kubectl)
- [Install Helm](#install-helm)
- [Install Traefik Kubernetes Ingress](#Install-Traefik-Kubernetes-Ingress)
- [Install KARN Using Waypoint and Helm](#Install-KARN-Using-Waypoint-and-Helm)
  - [Deploy Public Images From DockerHub](#Deploy-Public-Images-From-DockerHub)
  - [Deploy Your Local Images](#deploy-your-local-images)  
  - [Check Deployment Status](#Check-Deployment-Status)
- [Explore KARN](#explore-karn)
- [Optional / Customize The Deployment](#Optional-/-Customize-The-Deployment)
  - [Delete Deployments](#Delete-Deployments)
  - [Configure RBAC security for K8s dashboard service-account](#configure-rbac-security-for-k8s-dashboard-service-account)
  - [Using Consul Connect as Service Mesh (Advanced Scenario)](#using-conul-connect-as-service-mesh-advanced-scenario)  
  - [Using Specific DNS](#using-specific-dns)
  - [Not deploying infrastructure containers](#not-deploying-infrastructure-containers)
  - [Providing your own configuration](#providing-your-own-configuration)
  - [Using Azure storage for Kubernetes Persistent Volumes](#using-azure-storage)


## Specifications 

We have upgraded K8s scripts to work on the latest versions of *Kubernetes* with AKS. Current `dev` branch has been tested with the following specifications :

| Component                | Versions |
|--------------------------|----------|
| Azure CLI                | 2.9.1    |
| kubectl                  | 1.22.5     |
| Kubernetes Services      | AKS      |
| Container Registry       | ACS      |
| Kubernetes Version       | 1.21.7  |
| Kubernetes-Dashboard     | 2.0      |
| Helm                     | 3.8.0    |
| Traefik Ingress controller |     |
| Traefik                    |     |

## Pre-Requisites

### Install PowerShell
If you don't have `powershell` on your machine you can get that from the [official documentation](https://docs.microsoft.com/en-us/powershell/scripting/install/installing-powershell?view=powershell-7)

**Note:** If you want you can use `bash` shell as well for the deployment.

### Valid Azure Subscription

If you already have an access to Azure Subscription that's good or else, signup for a [free account](https://azure.microsoft.com/en-us/free/)

### Install Azure CLI

You can follow [official documentation](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli?view=azure-cli-latest) to complete the installation.

### Install Kubectl

If you already don't have `kubectl` tool in your local machine you can install that using this [official documentation](https://kubernetes.io/docs/tasks/tools/install-kubectl/).

## Create The Kubernetes Cluster in AKS

You can create the AKS cluster by using two ways:

- **A.** Use Azure CLI: Follow a procedure using [Azure CLI like here](https://docs.microsoft.com/en-us/azure/aks/kubernetes-walkthrough), but you need to make sure you of the following items :
  - **enable RBAC** with `--enable-rbac` 
  - **enable application routing** with `--enable-addons http_application_routing` in `az aks create` command.

- **B.** Use Azure's portal

The following steps are using the Azure portal to create the AKS cluster:

- Start the process by providing the general data, like in the following screenshot:

  ![image](./images/Deploy-to-Azure-Kubernetes-Service-(AKS)/create-k8s-cluster-basics-latest.png)

- Select default node pool related settings:

  ![image](./images/Deploy-to-Azure-Kubernetes-Service-(AKS)/create-k8s-cluster-node-pools-latest.png)

- Then important is to set authentication method and enable RBAC:

  ![image](./images/Deploy-to-Azure-Kubernetes-Service-(AKS)/create-k8s-cluster-auth-latest.png)

- To **Enable http routing** make sure to check the checkbox "Http application routing" on "Networking" settings. For more info, read the [documentation](https://docs.microsoft.com/en-us/azure/aks/http-application-routing)

    You can use **basic network** settings since for a test you don't need integration into any existing VNET.

  ![image](./images/Deploy-to-Azure-Kubernetes-Service-(AKS)/create-k8s-cluster-basic-http-routing-latest.png)

    **Note:** In case if you have missed out on setting **http routing** during the creation of the cluster, you would need to run below command once the cluster is up and running.

    ```powershell
    az aks enable-addons -a http_application_routing -g <resource-group-name> -n <aks-cluster-name>
    ```

- You can also enable monitoring:

  ![image](./images/Deploy-to-Azure-Kubernetes-Service-(AKS)/create-k8s-cluster-monitoring.png)
  
  **Note:** You can choose your preconfigured *Azure Container Registry* as well but for that in the "Authentication" configuration step you would need to choose an authentication method as "System-assigned managed identity". For e.g :

  ![image](./images/Deploy-to-Azure-Kubernetes-Service-(AKS)/create-k8s-cluster-auth-system-mi.png)

- Finally once all validations are passed, create the cluster. It'll take a few minutes for it to be ready.

  ![image](./images/Deploy-to-Azure-Kubernetes-Service-(AKS)/create-k8s-cluster-final.png)  

## Configure Kubectl 

Once the cluster is up and running, you'll need to configure your local `kubectl` tool to access AKS cluster. You can do that by running the following command. 

```powershell
az aks get-credentials --resource-group <resource-group-name> --name <k8s-cluster-name>
```
**Note** Check your `kubectl` configuration to see if it's pointing to the correct cluster context. You can do that using the below command. 

```powershell
kubectl config get-contexts
```

## Install Helm

[Helm](https://helm.sh/) is the package manager for Kubernetes.

- For detailed installation steps, please refer [official documentation page](https://helm.sh/docs/intro/install/).

- After successful installation, `helm` version can be seen as per below :

  ![](images/Deploy-to-Local-Kubernetes/helm-version-output.png)

Please note, `helm 3` onwards **Tiller Server** component has been removed. So you wouldn't need to install client and server separately.

## Install Traefik Kubernetes Ingress

[Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/) is an API object that allows access to your clustered services from the outside. It's like a reverse proxy, that can handle load balancing, TLS, virtual hosting, and the like.

[Traefik Kubernetes Ingress](https://doc.traefik.io/traefik/providers/kubernetes-ingress/) is the Ingress controller used for KARN.

To install the Traefik Ingress controller, run the following command:

```powershell
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.1.1/deploy/static/provider/cloud/deploy.yaml
```
Alternatively, you can also install using Helm. Refer to the [Quick Start Guide](https://kubernetes.github.io/ingress-nginx/deploy/#quick-start) for details.

Navigate to the folder **deploy\k8s\nginx-ingress** and run the following command:

```powershell
kubectl apply -f .\local-cm.yaml
```
The above command will set the proxy-buffer size to `128k` which is required by the identity service.

## Install eShopOnContainers Using Helm

Go to the **deploy/k8s/helm** folder in your local copy of the eShopOnContainers repo.

At this point you have two options for installing eShopOnContainers:

1. Use the [public images from DockerHub (eshop)](https://hub.docker.com/u/eshop/) with tag `linux-dev` 
2. **Or** Use your local images with tag `linux-latest`  

### Deploy Public Images From DockerHub

The easiest way to setup *eshop* on AKS is to use public images. For that you would require to run below scripts:
  
  - For Windows :

    ```powershell
    .\deploy-all.ps1 -externalDns aks -aksName <aks-cluster-name> -aksRg <resource-group-name> -imageTag linux-dev -useMesh $false
    ```

  - For Mac :

    ```powershell
    .\deploy-all-mac.ps1 -externalDns aks -aksName <aks-cluster-name> -aksRg <resource-group-name> -imageTag linux-dev -useMesh $false    
    ```

### Deploy Your Local Images

If you have done some local changes in the *karn* application and want to deploy that to the cluster, you can do that by building and publishing your local docker images to your private container registry.

- Setup a container registry. In this scenario `ACS` has been used.

  ![](images/Deploy-to-Azure-Kubernetes-Service-(AKS)/create-acs-validation-final-step.png)

  Alternatively, you can use [Azure CLI to set up ACS](https://docs.microsoft.com/en-us/azure/container-registry/container-registry-get-started-azure-cli)

- Go to the `src` directory of your local repo and below command :

  ```powershell
  waypoint build
  ```
- Login to your container registry. 

  ```powershell
  docker login <container-registry-name>.azurecr.io
  ```

- Then tag those images and publish them to the `ACS registry`.

  ```powershell
  docker tag karn/karn-engine:linux-latest <acs-registry-name>.azurecr.io/karn/karn-engine:linux-latest
  docker tag karn/karn-agent:linux-latest <acs-registry-name>.azurecr.io/karn/karn-agent:linux-latest
  ....
  ....
  ```

  ```powershell
  docker push <acs-registry-name>.azurecr.io/karn/karn-engine:linux-latest
  docker push <acs-registry-name>.azurecr.io/karn/karn-agent:linux-latest
  ....
  ....
  ```

- After completion, your container registry should look like below :

  ![](images/Deploy-to-Azure-Kubernetes-Service-(AKS)/acs-repositories-latest.png)

- To use your own images instead of the public ones, you have to pass following additional parameters to the `deploy-all.ps1` script:

  * `registry`: Login server for the Docker registry
  * `dockerUser`: User login for the Docker registry
  * `dockerPassword`: User password for the Docker registry

  For e.g :

  -  Windows :

    ```powershell
    .\deploy-all.ps1 -externalDns aks -aksName <aks-cluster-name> -aksRg <resource-group> -imageTag linux-latest -registry <container-registry>.azurecr.io -dockerUser <container-registry-user-name> -dockerPassword <container-registry-user-password> -useMesh $false
    ```

  -  Mac :

    ```powershell
    .\deploy-all-mac.ps1 -externalDns aks -aksName <aks-cluster-name> -aksRg <resource-group> -imageTag linux-latest -registry <container-registry>.azurecr.io -dockerUser <container-registry-user-name> -dockerPassword <container-registry-user-password> -useMesh $false    
    ```

### Check Deployment Status

Once the script is run, you should see following output when using `kubectl get deployment`:

```console
NAME                             READY   UP-TO-DATE   AVAILABLE   AGE

```

Every public service is exposed through its own ingress resource, as you can see if using `kubectl get ing`:

```console

```

**Note:** Ingresses are automatically configured to use the public DNS of the AKS provided by the "https routing" addon.

## Explore KARN

### Delete Deployments

To delete *eShop* related deployments you can use this command:

```powershell
helm uninstall $(helm ls --filter karn -q)
```

Before performing actual delete if you want to perform a dry run, below command is useful. 

```powershell
helm uninstall $(helm ls --filter karn -q) --dry-run
```

### Configure RBAC security for K8s dashboard service-account

In order NOT to get errors in the Kubernetes dashboard, you'll need to set the following service-account steps.

Here you can see the errors you might see:
![image](./images/Deploy-to-Azure-Kubernetes-Service-(AKS)/rbac-kubernetes-dashboard.png)

- Because the cluster is using RBAC, you need to grant needed rights to the Service Account `kubernetes-dashboard` with this kubectl command:

`kubectl create clusterrolebinding kubernetes-dashboard -n kube-system --clusterrole=cluster-admin --serviceaccount=kube-system:kubernetes-dashboard`


Now, just run the Azure CLI command to browse the Kubernetes Dashboard:

`az aks browse --resource-group pro-eshop-aks-helm-linux-resgrp --name pro-eshop-aks-helm-linux`

![image](./images/Deploy-to-Azure-Kubernetes-Service-(AKS)/kubernetes-dashboard.png)


### Using Consul Connect as Service Mesh (Advanced Scenario)

There is the possibility to install KARN ready to run with the [Consul Connect](https://developer.hashicorp.com/consul/docs/connect) [Service Mesh](Resiliency-and-Service-Mesh). To use Consul Connect, you must complete the following steps:

1. Install Consul on your AKS cluster. The process is described in the [Consul installation documentation](https://developer.hashicorp.com/consul/tutorials/kubernetes-deploy/kubernetes-aks-azure).
2. Then install KARN as per the procedure described above, but using this command:
    ```powershell
    .\deploy-all.ps1 -externalDns aks -aksName <aks-cluster-name> -aksRg <resource-group-name> -imageTag linux-dev -useMesh $true
    ```

Once KARN is installed you can check that all non-infrastructure pods have two containers:

![Pods with two containers](./images/Deploy-to-Azure-Kubernetes-Service-(AKS)/pods.png)

Now you can use the Consul UI (https://developer.hashicorp.com/consul/docs/connect/observability/ui-visualization) to show the topology of the service mesh.

For more information read the [Resiliency and Service Mesh](Resiliency-and-Service-Mesh) page in the wiki.

### Using Specific DNS

The `-externalDns` parameter controls the DNS bounded to ingresses. You can pass a custom DNS (like `my.server.com`), or the `aks` value to autodiscover the AKS DNS. For autodiscover to work you also need to pass which AKS is, using the `-aksName` and `-aksRg` parameters.
Autodiscovering works using Azure CLI under the hood, so ensure that Azure CLI is logged and pointing to the right subscription.

If you don't pass any external DNS at all, ingresses isn't bound to any DNS, and you have to use public IP to access the resources.

### Not deploying infrastructure containers

If you want to use external resources, use `-deployInfrastructure $false` to not deploy infrastructure containers. However **you still have to manually update the scripts to provide your own configuration** (see next section).

### Providing your own configuration

The file `inf.yaml` contains the description of the infrastructure used. That file is documented so take a look at it to understand all of its entries. If using external resources you need to edit this file according to your needs. You'll need to edit:
