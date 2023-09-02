# Getting Started with Kermoo

Hello there! 🌟 Ready to explore Kermoo? This guide will ensure you embark on your journey smoothly.

## 🛠️ Prerequisites
Ensure you're equipped with the following before diving in:
- A compatible environment or cluster (e.g., local machine, VM, Kubernetes).
- Familiarity with YAML configurations 📜.
- 🍿 Optional: Snacks for a delightful setup experience!

## 🧭 Quick Setup
1. **Choose Your Installation Method**: Be it Docker, Docker Compose, Docker Swarm, Kubernetes, Helm Chart, or binary – we've got you covered.
2. **Launch Kermoo** with your chosen configuration.

**Default configuration path**: `~/.kermoo/config.yaml`
```bash
kermoo start
```
**Specify a different configuration path**:
```bash
kermoo start -f /path/to/config.yaml
```
**Input configuration via [stdin](https://en.wikipedia.org/wiki/Standard_streams#Standard_input_(stdin))** (using `cat`, `echo`, etc.):
```bash
kermoo start -f - <<EOL
  # Your YAML/JSON here
EOL
```

## 🐋 Docker
Fetch our official images from [DockerHub](https://hub.docker.com/r/evryn/kermoo), [GitHub Packages](https://github.com/evryn/kermoo/pkgs/container/kermoo), or [RedHat Quay.io](https://quay.io/repository/evryn/kermoo).

To pull the image:
```bash
docker pull evryn/kermoo
```

Run with a basic configuration:
```bash
docker run evryn/kermoo start "
process:
  exit:
    after: 2s
    code: 5
"
```

For additional configurations, refer to [Config Examples](https://github.com/evryn/kermoo/wiki/Config-Examples) and [Config Reference](https://github.com/evryn/kermoo/wiki/Config-Reference).

## 🐋 Docker Compose
Setting up Kermoo with Docker Compose is a breeze:

Fetch sample definition files from [docs/examples/docker-compose](https://github.com/evryn/kermoo/tree/main/docs/examples/docker-compose) or clone the repository:
```bash
git clone https://github.com/evryn/kermoo
cd kermoo/docs/examples/docker-compose
```

Then, to run:
```bash
docker compose up # or docker-compose for older versions
```

For additional configurations, refer to [Config Examples](https://github.com/evryn/kermoo/wiki/Config-Examples) and [Config Reference](https://github.com/evryn/kermoo/wiki/Config-Reference).

## 🌊 Docker Swarm
Orchestrating Kermoo with Docker Swarm is straightforward:

Obtain sample definition files from either [docs/examples/docker-swarm/config-based](https://github.com/evryn/kermoo/tree/main/docs/examples/docker-swarm/config-based), [docs/examples/docker-swarm/inline](https://github.com/evryn/kermoo/tree/main/docs/examples/docker-swarm/inline), or clone the repository.

For config-based one, run:
```bash
git clone https://github.com/evryn/kermoo
cd kermoo/docs/examples/docker-swarm
```

Add a new Docker configuration:
```bash
docker config create kermoo-config ./config.yaml
```

Deploy the stack:
```bash
docker stack deploy -c stack.yaml kermoo-stack
```

> Note: Updating the configuration requires a stack redeployment for changes to take effect.

For additional configurations, refer to [Config Examples](https://github.com/evryn/kermoo/wiki/Config-Examples) and [Config Reference](https://github.com/evryn/kermoo/wiki/Config-Reference).

## ☸️ Kubernetes: Kubectl
Wanna have the simplest deployment instructions on Kubernetes? then simply run:
```bash
kubectl run --image=evryn/kermoo --port=80 kermoo-5 -- start -f "
process:
  exit:
    after: 10s
    code: 5
"
```

You may add `--dry-run=client -o yaml` to `kubectl run` to get the YAML output of the Pod manifest.

For additional configurations, refer to [Config Examples](https://github.com/evryn/kermoo/wiki/Config-Examples) and [Config Reference](https://github.com/evryn/kermoo/wiki/Config-Reference).

## ☸️ Kubernetes: Kustomization
Deploying on Kubernetes is hassle-free:

Access sample definition files from [docs/examples/kubernetes-manifests](https://github.com/evryn/kermoo/tree/main/docs/examples/kubernetes-manifests) or clone the repository:
```bash
git clone https://github.com/evryn/kermoo
cd kermoo/docs/examples/kubernetes-manifests
```
Apply the manifests using the Kustomization plugin:
```bash
kubectl apply -k .
```

> Note: Configuration changes necessitate a redeployment since updates don't automatically trigger one.

For additional configurations, refer to [Config Examples](https://github.com/evryn/kermoo/wiki/Config-Examples) and [Config Reference](https://github.com/evryn/kermoo/wiki/Config-Reference).

## ☸️ Kubernetes: Helm Chart
Deploy Kermoo on your Kubernetes cluster using Helm.

Simply add our self-hosted repository:
```bash
helm repo add kermoo https://evryn.github.io/kermoo
```

Then see the available chart options (`configuration` and `services` are probably the two you like to change):
```bash
helm show values kermoo/kermoo-chart
```

And install it - don't forget to add your changed values if needed:
```bash
helm install kermoo-1 kermoo/kermoo-chart
```

Wanna delete it?
```bash
helm uninstall kermoo-1
```

For additional configurations, refer to [Config Examples](https://github.com/evryn/kermoo/wiki/Config-Examples) and [Config Reference](https://github.com/evryn/kermoo/wiki/Config-Reference).

## 💽 Binary
Download a binary tailored for your OS from our [Releases](https://github.com/evryn/kermoo/releases). Below is a guide for Debian/Ubuntu using version 1.2.0:

```bash
wget https://github.com/evryn/kermoo/releases/download/v1.2.0/kermoo_1.2.0_linux_amd64.tar.gz
tar -xvf kermoo_1.2.0_linux_amd64.tar.gz
mv ./kermoo /usr/bin/kermoo 
chmod +x /usr/bin/kermoo
```

To start:
```bash
kermoo start "
  process:
    exit:
      after: 2s
      code: 5
"
```

For additional configurations, refer to [Config Examples](https://github.com/evryn/kermoo/wiki/Config-Examples) and [Config Reference](https://github.com/evryn/kermoo/wiki/Config-Reference).
