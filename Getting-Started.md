# Getting Started with Kermoo

Hello there! 🌟 Ready to explore Kermoo? This guide will help you get started smoothly and efficiently.

## 🛠️ Prerequisites
Before diving in, ensure you've checked off these essentials:
- A compatible environment or cluster (e.g., local machine, VM, Kubernetes)
- Familiarity with YAML configurations 📜
- 🍿 Snacks (because, why not?)

## 🧭 Quick Setup
1. **Choose Your Installation**: Whether you're a Docker fan, like the flexibility of Docker Compose or Docker Swarm, use Kubernetes, lean towards Helm Chart, or prefer a binary – we've got you covered.
2. **Launch Kermoo**: Start it with your chosen configuration.

Configuring Kermoo is straightforward:
- Default configuration path: `~/.kermoo/config.yaml`:
```bash
kermoo start
```
- Specify a different configuration path:
```bash
kermoo start -f /path/to/config.yaml
```
- Input configuration via [stdin](https://en.wikipedia.org/wiki/Standard_streams#Standard_input_(stdin)) (using `cat`, `echo`, etc.):
```bash
kermoo start -f - <<EOL
  # Your YAML/JSON here
EOL
```

## 🐋 Docker
Grab our official images from [DockerHub](https://hub.docker.com/r/evryn/kermoo), [GitHub Packages](https://github.com/evryn/kermoo/pkgs/container/kermoo), or [RedHat Quay.io](https://quay.io/repository/evryn/kermoo).

Pull the image:
```bash
docker pull evryn/kermoo
```

Run with a basic configuration:
```bash
docker run evryn/kermoo start -f - <<EOL
  process:
    exit:
      after: 2s
      code: 5
EOL
```

More configurations? Check [Config Examples](https://github.com/evryn/kermoo/wiki/Config-Examples) and [Config Reference](https://github.com/evryn/kermoo/wiki/Config-Reference).

## 🐋 Docker Compose
Orchestrate Kermoo with Docker Compose is simple as:

Get sample definition files from [docs/examples/docker-compose](https://github.com/evryn/kermoo/tree/main/docs/examples/docker-compose) or clone and get there:
```bash
git clone https://github.com/evryn/kermoo
cd kermoo/docs/examples/docker-compose
```

Then run:
```bash
docker compose up # or docker-compose for older versions
```

More configurations? Check [Config Examples](https://github.com/evryn/kermoo/wiki/Config-Examples) and [Config Reference](https://github.com/evryn/kermoo/wiki/Config-Reference).

## 🌊 Docker Swarm
Orchestrate Kermoo Swarm with Docker Compose is simple as:

Get sample definition files from [docs/examples/docker-swarm](https://github.com/evryn/kermoo/tree/main/docs/examples/docker-swarm) or clone and get there:
```bash
git clone https://github.com/evryn/kermoo
cd kermoo/docs/examples/docker-swarm
```

Add a new Docker configuration from the file above:
```bash
docker config create kermoo-config ./config.yaml
```

Then deploy the stack:
```bash
docker stack deploy -c stack.yaml kermoo-stack
```

> Note: When you change the configuration, you need to redeploy the stack. It won't take the changes automatically.

More configurations? Check [Config Examples](https://github.com/evryn/kermoo/wiki/Config-Examples) and [Config Reference](https://github.com/evryn/kermoo/wiki/Config-Reference).

## ☸️ Kubernetes: Kustomization
Orchestrate Kubernetes is simple as:

Get sample definition files from [docs/examples/kubernetes-manifests](https://github.com/evryn/kermoo/tree/main/docs/examples/kubernetes-manifests) or clone and get there:
```bash
git clone https://github.com/evryn/kermoo
cd kermoo/docs/examples/kubernetes-manifests
```
Apply the manifests using Kustomization plugin:
```bash
kubectl apply -k .
```

> Note: When you change the configuration, you need to redeploy the deployment since a config update doesn't trigger a redeployment.

More configurations? Check [Config Examples](https://github.com/evryn/kermoo/wiki/Config-Examples) and [Config Reference](https://github.com/evryn/kermoo/wiki/Config-Reference).

## ☸️ Kubernetes: Helm Chart
Deploy Kermoo in your Kubernetes cluster with Helm. (TODO: Details to be added.)

More configurations? Check [Config Examples](https://github.com/evryn/kermoo/wiki/Config-Examples) and [Config Reference](https://github.com/evryn/kermoo/wiki/Config-Reference).


## 💽 Binary
Grab a binary suitable for your OS from our [Releases](https://github.com/evryn/kermoo/releases). Here's a quick guide for Debian/Ubuntu and version 1.0.0-beta of the app:
```bash
wget https://github.com/evryn/kermoo/releases/download/v1.0.0-beta/kermoo_1.0.0-beta_linux_amd64.tar.gz
tar -xvf kermoo_1.0.0-beta_linux_amd64.tar.gz
mv ./kermoo /usr/bin/kermoo 
chmod +x /usr/bin/kermoo
```

To run:
```bash
kermoo start -f - <<EOL
  process:
    exit:
      after: 2s
      code: 5
EOL
```

More configurations? Check [Config Examples](https://github.com/evryn/kermoo/wiki/Config-Examples) and [Config Reference](https://github.com/evryn/kermoo/wiki/Config-Reference).