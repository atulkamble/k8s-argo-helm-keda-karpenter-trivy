# Helm on AKS — NGINX and WordPress

Run these steps in **Windows PowerShell**, in order. I checked the Helm and AKS commands against their documentation. The chart checks below confirm whether your Helm client can fetch the exact versions. Deployment readiness must be checked on your AKS cluster.

## 1. Install Helm and verify the tools

Run the Chocolatey installation in an Administrator PowerShell window. This assumes Chocolatey and Azure CLI are already installed. [Helm](https://helm.sh/docs/intro/install/?utm_source=chatgpt.com)

```powershell
choco install kubernetes-helm -y

helm version
az version
kubectl version --client
```

If `kubectl` is missing, `az aks install-cli` installs both `kubectl` and `kubelogin`. Reopen PowerShell if a newly installed command is unavailable. [Microsoft Learn](https://learn.microsoft.com/en-us/cli/azure/aks?++view=azure-cli-latest\&view=azure-cli-latest\&utm_source=chatgpt.com)

## 2. Select the Azure subscription and connect to AKS

Replace `<subscription-id>` with your actual subscription ID. Confirm the current context is `myk8` and the nodes show `Ready` before installing anything. [Microsoft Learn](https://learn.microsoft.com/en-in/azure/aks/entra-id-control-plane-authentication?utm_source=chatgpt.com)

```powershell
az login
az account set --subscription "<subscription-id>"
az account show --query "{Name:name, Subscription:id}" -o table

az aks get-credentials --resource-group RG --name myk8 --overwrite-existing

kubectl config current-context
kubectl get nodes
```

## 3. Add the Bitnami repository and check the exact chart versions

Each `helm show chart` command should print metadata for the requested version. If either check fails, resolve that chart’s availability before running its install command.

```powershell
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update bitnami

helm show chart bitnami/nginx --version 25.2.20
helm show chart bitnami/wordpress --version 34.2.13
```

## 4. Install NGINX, then WordPress

If WordPress is already installed, use `helm list -n default` to confirm the release name and continue to step 5.

```powershell
helm install my-nginx bitnami/nginx --version 25.2.20 -n default --wait --timeout 10m
helm install my-wordpress bitnami/wordpress --version 34.2.13 -n default --wait --timeout 10m
```

## 5. Verify the releases and Kubernetes resources

Check that both releases show `deployed` and their pods are `Running` with all containers ready. If an install times out, check the events for the cause.

```powershell
helm list -n default
kubectl get deployments,statefulsets,pods,services,pvc -n default
kubectl get secret my-wordpress -n default
```

```powershell
kubectl get events -n default --sort-by=.lastTimestamp
```

## 6. Retrieve the WordPress admin password

Paste this block as **three separate lines**. PowerShell uses `::` with no backslashes and decodes the Secret without a separate `base64` command. The chart’s default username is `user` unless you changed `wordpressUsername`. [GitHub](https://github.com/bitnami/charts/blob/main/bitnami/wordpress/values.yaml?utm_source=chatgpt.com)

```powershell
$encoded = kubectl get secret my-wordpress -n default -o 'jsonpath={.data.wordpress-password}'
$password = [System.Text.Encoding]::UTF8.GetString([System.Convert]::FromBase64String($encoded))
Write-Output $password
```

## 7. Open the WordPress admin page

```powershell
kubectl get svc my-wordpress -n default
```

If the service has an external IP, open `http://<external-ip>/wp-admin/`. For local access, keep the following command running in PowerShell and open [http://localhost:8080/wp-admin/](http://localhost:8080/wp-admin/).

```powershell
kubectl port-forward svc/my-wordpress 8080:80 -n default
```
