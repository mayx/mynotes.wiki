I've just installed Ubuntu 20.04 Desktop on my new laptop, so now I need to set up docker and kubernetes on it. I used docker desktop on OSX and Windows 10, and minikube on OSX, but this time I wanted to try microk8s. Here's what I did to run the containerized version of hpcc platform on it.

### 1. Install docker engine:

```
sudo snap install docker
```

### 2. Install microk8s:

```
sudo snap install microk8s --classic
```

### 3. Make microk8s more convenient to use:

Add your user to the microk8s group so that you don't have to sudo:

```
sudo usermod -a -G microk8s $USER
sudo chown -f -R $USER ~/.kube
su - $USER
```

Add the following to ~/.bashrc to create aliases to save some typing:

```
alias k="microk8s kubectl"
alias h="microk8s helm"
alias m="microk8s"
```

Then

```
source ~/.bashrc
```

### 4. Enable add-on's needed:

```
m enable dashboard, dns, helm, ingress, storage
```

Check the add-on's are really enabled:

```
m status
```

### 5. Make necessary changes to your values.yaml

microk8s doesn't support LoadBalancer for a single node, so it's better to always use ClusterIP. In your copy of values.yaml, change esp's "public" and roxie's "external" attributes to "false".

This won't cause any issue unless you want to access esp or roxie from another box. 

### 6. Install the helm chart:

```
h install --name mycluster --values myvalues.yaml hpcc
```

### 7. If you do need to access esp (eclwatch and ws_ecl) and roxie cluster from another box, just create an ingress:

Create an ingress.yaml file that looks like this:

```
apiVersion: networking.k8s.io/v1beta1
kind: Ingress
metadata:
  name: esp
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  rules:
  - http:
      paths:
      - path: /eclwatch
        pathType: Prefix
        backend:
          serviceName: eclwatch
          servicePort: 8010
      - path: /wsecl
        pathType: Prefix
        backend:
          serviceName: eclqueries
          servicePort: 8002
```

Create the ingress with kubectl:


```
k apply -f ingress.yaml
```

8. Access eclwatch with url http://ClusterIP:8010, or if you created the ingress, http://localhost/eclwatch

