# Deploy minimal Django App to Kubernetes 

This deployment is tested on a multinode `Kind` cluster, and the domain `iamboss.hack` is setup using `dnsmasq`.

For reference Dnsmasq with Kind check this [link](https://web.archive.org/web/20240423080219/https://mya.sh/blog/2020/10/21/local-ingress-domains-kind/) 

The main configuration are dnsmasq.conf

```
address=/iamboss.hack/127.0.0.1
server=8.8.8.8
server=8.8.4.4
```
And after that you have to add:

```
cat <<EOF | sudo tee /etc/resolver/iamboss.hack
domain iamboss.hack
search iamboss.hack
nameserver 127.0.0.1
EOF
```

The local domain ingress setting is basically pointing `django.iamboss.hack` to `minimal-django-app` service. 

Nginx is used as ingress controller here and it's deployed with 

```
helm upgrade --install ingress-nginx ingress-nginx --repo https://kubernetes.github.io/ingress-nginx --namespace ingress-nginx --create-namespace
```

Now, in order to share postgres credentials and connection string we can use Mozilla `sops`, which help us to encrypt secrets values. At deploy time, we can use `sops` to decrypt them. I think this is one of the simple ways to expose environment values securely. 

As an example:
```
# create the Kubernetes secret
kubectl create secret generic credentials \
    --from-literal user='postgres' \
    --from-literal password='postgres' \
    --from-literal host='minimal-django-app-postgres.default.svc.cluster.local' \
    --from-literal port='5432' \
    -o yaml \
    --dry-run=client > credentials.encoded.yml

# print the contents of credentials.encoded.yml
cat credentials.encoded.yml

# Now let's use sops to encrypt the values

# encrypt credentials.encoded.yml using SOPS
sops --encrypt --encrypted-regex '^(data|stringData)$' > credentials.encrypted.yml

# print the contents of credentials.encrypted.yml
cat credentials.encrypted.yml

```

This just a draft of how the deployment of minimal django app should be. Improvement points are for example:
- Write script to spin the Kind cluster up
- Add Nginx ingress 
- Create postgres instance with initial data loaded
- Package using helm 
- 
