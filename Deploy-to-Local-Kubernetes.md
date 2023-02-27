
> **CONTENT**

- [Specifications](#Specifications)
- [Previous Versions](#Previous-Versions)
- [Install Docker Desktop](#Install-Docker-Desktop)
- [Enable Kubernetes](#enable-kubernetes)
- [Install Helm](#install-helm)  
- [Install NGINX Ingress Controller](#Install-NGINX-Ingress-Controller)
- [Install KARN Using Waypoint and Helm](#Install-Karn-Using-Waypoint-And-Helm)
  - [Deploy Public Images From DockerHub](#Deploy-Public-Images-From-DockerHub)
  - [Deploy Your Local Images](#deploy-your-local-images)  
  - [Check Deployment Status](#Check-Deployment-Status)  
- [Known Behaviours](#Known-Behaviours)
- [Explore KARN](#explore-karn)
- [Optional](#optional)
  - [Delete deployments](#delete-deployments)
  - [Explore Internal Services](#Explore-Internal-Services)
  - [Install Kubernetes Dashboard UI](#Install-Kubernetes-Dashboard-UI)  
  - [Reset Kubernetes](#reset-kubernetes)
  - [Disable / Stop Kubernetes](#disable--stop-kubernetes)
- [Additional Resources](#additional-resources)

## Specifications

We have upgraded K8s scripts to work on the latest stable version of *Docker Desktop* and *Kubernetes*. Current `dev` branch has been tested with the following specifications :

| Component                | Versions                |
|--------------------------|-------------------------|
| OS                       | Windows 11/ macOS / Linux |
| Docker Desktop           | 4.4.4                  |
| Docker Engine            | 20.10.12                |
| kubectl                  | 1.22.5                  |
| Kubernetes               | 1.22.5                  |
| Kubernetes-Dashboard     | 2.0                     |
| Helm                     | 3.8.0                   |
| Nginx Ingress controller | 1.1.1                   |
| Nginx                    | 4.0.15                  |

## Install Docker Desktop

You can install `Docker Desktop` following :

- Install [Docker Desktop Of Windows](https://docs.docker.com/docker-for-windows/install/)
- Install [Docker Desktop On Mac](https://docs.docker.com/docker-for-mac/install/)


![](images/Deploy-to-Local-Kubernetes/docker-desktop.png)

## Enable Kubernetes

To enable Kubernetes (k8s) click the **Enable Kubernetes** checkbox in the **Kubernetes** tab in **Docker Settings** and then click the **"Apply"** button.

![](images/Deploy-to-Local-Kubernetes/enable-kubernetes-docker-desktop-updated.png)

If you also enable the "Show system containers" checkbox, you can see Kubernetes system containers running by using `docker ps`

![](images/Deploy-to-Local-Kubernetes/kubernetes-system-containers.png)


Your Docker Desktop Kubernetes installation already contains [kubectl](https://kubernetes.io/docs/reference/kubectl/overview/), which is the CLI to run Kubernetes commands and you'll need for the rest of steps here.

## Install Helm

[Helm](https://helm.sh/) is the package manager for Kubernetes.

- For detailed installation steps, please refer [official documentation page](https://helm.sh/docs/intro/install/).

- After successful installation, `helm` version can be seen as per below :

  ![](images/Deploy-to-Local-Kubernetes/helm-version-output.png)

Please note, `helm 3` onwards **Tiller Server** component has been removed. So you wouldn't need to install client and server separately.


## Install NGINX Ingress Controller

[Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/) is an API object that allows access to your clustered services from the outside. It's like a reverse proxy, that can handle load balancing, TLS, virtual hosting and the like.

[NGINX](https://github.com/kubernetes/ingress-nginx/blob/master/README.md) is the Ingress controller used for eShopOnContainers.

To install the NGINX Ingress controller, run the following command:

```powershell
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.1.1/deploy/static/provider/cloud/deploy.yaml
```
Alternatively, you can also install using Helm. Refer to the [Quick Start Guide](https://kubernetes.github.io/ingress-nginx/deploy/#quick-start) for details.

Navigate to the folder **deploy\k8s\nginx-ingress** and run the following command:

```powershell
kubectl apply -f .\local-cm.yaml
```
The above command will set the proxy-buffer size to `128k` which is required by the identity service.

## Install KARN Using Waypoint and Helm

Go to the **deploy/k8s/helm** folder in your local copy of the KARN repo.

At this point you have two options for installing KARN:

1. Use the [public images from DockerHub (karn)](https://hub.docker.com/u/karn/) with tag `linux-dev` 
2. **Or** Use your local images with tag `linux-latest`  

### Deploy Public Images From DockerHub

The easiest way to setup *karn* on k8s is to use public images. For that you would require to run below scripts:
  
  - For Windows :

    ```powershell
    .\deploy-all.ps1 -imageTag linux-dev -useLocalk8s $true
    ```

  - For Mac :

    ```powershell
    .\deploy-all-mac.ps1 -imageTag linux-dev -useLocalk8s $true
    ```

### Check Deployment Status

After running the deployment script you can check the deployment status with the command:

```powershell
kubectl get deployment
```

After a while (could be ~5 min) you should get an output similar to this one:

```console
NAME                             DESIRED   CURRENT   UP-TO-DATE   AVAILABLE   AGE
karn-agent                       1         1         1            1           2h
karn-engine                      1         1         1            1           2h
traefik                          1         1         1            1           2h
karn-nosql-data                  1         1         1            1           2h
karn-rabbitmq                    1         1         1            1           2h
karn-sql-data                   1         1         1            1           2h
```

To check the public service exposed, run:

```powershell
kubectl get ing
```

You should get an output similar to this one:

```console
NAME                 HOSTS       ADDRESS     PORTS     AGE
karn-engine          localhost   localhost   80        2h
eshop-agent          localhost   localhost   80        2h
```

Note that ingresses are bound to DNS localhost and the host is also "localhost".

As this is the Docker local k8s cluster, you can see also the containers running on your machine.

If you type the command:

```powershell
docker ps
```

You should see them all (something similar to this):

```console
CONTAINER ID        IMAGE                            COMMAND                  CREATED             STATUS              PORTS               NAMES
```

## Explore KARN

After a while, when all services are running OK, you should get to see something like this:

![](images/Deploy-to-Local-Kubernetes/kubernetes-webstatus.png)

- Consul: <http://localhost/consul>

## Optional :

### Delete Deployments

To delete KARN related deployments you can use this command:

```powershell
helm uninstall $(helm ls --filter karn -q)
```

Before performing actual delete if you want to perform a dry run, below command is useful. 

```powershell
helm uninstall $(helm ls --filter karn -q) --dry-run
```

### Explore Internal Services

You can expose internal services by using [NodePorts](https://kubernetes.io/docs/concepts/services-networking/service/#nodeport) (among some other options)

To expose the SQL Server service and the RabbitMQ admin port, when deploying to local Kubernetes, you can run the following commands, from the `k8s` folder:

```powershell
kubectl apply -f .\nodeports\rabbitmq-admin.yaml
kubectl apply -f .\nodeports\sql-service.yaml
```

This will expose the following infrastructure services:
- SQL Server (connect with [SSMS](https://docs.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms) to `tcp:localhost,31433` with `User Id=sa;Password=Pass@word;` and explore databases:
  - Identity: `Microsoft.eShopOnContainers.Service.IdentityDb`
  - Catalog: `Microsoft.eShopOnContainers.Services.CatalogDb`
  - Marketing: `Microsoft.eShopOnContainers.Services.MarketingDb`
  - Ordering: `Microsoft.eShopOnContainers.Services.OrdeingDb`
  - Webhooks: `Microsoft.eShopOnContainers.Services.WebhooksDb`
- RabbitMQ (Queue management): <http://localhost:31672/> (login with username=guest, password=guest)

### Install Kubernetes Dashboard UI

You can deploy Kubernetes Web UI (Dashboard) to monitor the cluster locally.

To enable the dashboard:

1. Go to the **k8s** folder in your local copy of the KARN repo.

2. Deploy the dashboard with this command:

    ```powershell
    kubectl apply -f https://raw.githubusercontent.com/kubernetes/dashboard/v2.0.0-beta6/aio/deploy/recommended.yaml
    ```

3. Create a sample admin user and role binding by running the script:

    ```powershell
    kubectl apply -f dashboard-adminuser.yaml
    ```

4. Execute the dashboard by running this command:

    ```powershell
    kubectl proxy
    ```

5. Get the bearer token to login to the dashboard by running this command:

    In PowerShell :

    ```powershell
    kubectl -n kubernetes-dashboard describe secret $(((kubectl -n kubernetes-dashboard get secret | Select-String 'admin-user') -split " ")[0])
    ```    
    Or in other Shell :

    ```bash
    kubectl -n kubernetes-dashboard describe secret $(kubectl -n kubernetes-dashboard get secret | grep admin-user | awk '{print $1}')
    ```

    You should get something like this:

    ```console
    Name:         admin-user-token-95nxr
    Namespace:    kube-system
    Labels:       <none>
    Annotations:  kubernetes.io/service-account.name=admin-user
                  kubernetes.io/service-account.uid=aec979a2-7cb4-11e9-96aa-00155d013633

    Type:  kubernetes.io/service-account-token

    Data
    ====
    ca.crt:     1025 bytes
    namespace:  11 bytes
    token:      eyJhbGciOiJSUzI1NiIsImtpZCI...(800+ characters)...FkM_tAclj9o8T7ALdPZciaQ
    ````

6. Copy the token and navigate to: <http://localhost:8001/api/v1/namespaces/kubernetes-dashboard/services/https:kubernetes-dashboard:/proxy/#/login>

7. Select "Token" and paste the copied the token in the "Enter token" filed: \
   \
   ![](images/Deploy-to-Local-Kubernetes/kubernetes-dashboard-login.png)

    You should see something like this:

    ![](images/Deploy-to-Local-Kubernetes/kubernetes-dashboard-web-ui.png)

    From there you can explore all the components of your cluster.

    **IMPORTANT** You have to manually start the dashboard and get a new login token every time you restart the cluster.

### Reset Kubernetes

To reset the Kubernetes cluster to the initial (new) state, you have to:

1. Click the "**Reset**" tab on the Kubernetes settings dialog
2. Click "**Reset Kubernetes Cluster...**"
3. Click the "**Reset**" button on the "**Reset Kubernetes cluster**" confirmation dialog.

As shown in the next image:

![](images/Deploy-to-Local-Kubernetes/reset-kubernetes-cluster-updated.png)

### Disable / Stop Kubernetes

If you ever want to stop Kubernetes from Docker Desktop, just disable Kubernetes in the **Settings > Kubernetes** page above and click *"Apply & Restart"*.

![](images/Deploy-to-Local-Kubernetes/disable-kubernetes-docker-desktop-latest.png)

## Additional Resources

- **Kubernetes Web UI setup** \
  <https://kubernetes.io/docs/tasks/access-application-cluster/web-ui-dashboard/>

- **Kubernetes Dashboard** \
<https://github.com/kubernetes/dashboard>

- **Kubernetes Port Forwarding** \
<https://kubernetes.io/docs/tasks/access-application-cluster/port-forward-access-application-cluster/>