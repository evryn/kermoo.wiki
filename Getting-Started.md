# Getting Started with Kermoo

Hello there! 🌟 Ready to explore Kermoo? This guide will ensure you embark on your journey smoothly.

## 🛠️ Prerequisites
Ensure you're equipped with the following before diving in:
- A compatible environment or cluster (e.g., local machine, VM, Kubernetes).
- Familiarity with YAML configurations 📜.
- 🍿 Optional: Snacks for a delightful setup experience!

## 🧭 Quick Setup
1. **Choose Your Installation Method**: Be it Docker, Docker Compose, Docker Swarm, Kubernetes, Helm Chart, or binary – we've got you covered.
2. **Launch Kermoo** with your chosen configuration - by your desired way!

**Default Config Path**:

Put your config in one of these locations (`~` means your home directory):
- `~/.kermoo/config.[yaml|yml|json]`
- `~/.config/kermoo/config.[yaml|yml|json]`

```bash
kermoo start
```

**Config File Path**:

Using a path different than the default ones above? Pass the path!
```bash
kermoo start /path/to/config.yaml
```

**Direct Feed:**

Don't wanna deal with files? Pass the raw config content!
```bash
kermoo start "
  # Your YAML/JSON here
"
```

**Standard Input ([stdin](https://en.wikipedia.org/wiki/Standard_streams#Standard_input_(stdin))):**

Using other utilities such as `cat`, `echo`, etc.? Pipe your command and specify that little `-` character! Some examples:
```bash
kermoo start - <<EOL
  # Your YAML/JSON here
EOL

# curl https://raw.githubusercontent.com/evryn/kermoo/main/docs/examples/docker-compose/file-based/config.yaml | kermoo start -
# cat config.yaml | kermoo start -
```

**Environment Variable**:

For any reason, want to use environment variables? Put your multi-line config in `KERMOO_CONFIG` variable!
```bash
kermoo start
```

## <img src="https://kubernetes.io/images/kubernetes-192x192.png" height="40" width="40"/> Kubernetes: Kubectl
Wanna have the simplest deployment instructions on Kubernetes? Then run:
```bash
kubectl run --image=evryn/kermoo --port=80 kermoo-5 -- start "
process:
  exit:
    after: 10s
    code: 5
"
```

You may add `--dry-run=client -o yaml` to `kubectl run` to get the YAML output of the Pod manifest.

For additional configurations, refer to [Config Examples](https://github.com/evryn/kermoo/wiki/Config-Examples) and [Config Reference](https://github.com/evryn/kermoo/wiki/Config-Reference).

## <img src="https://kubernetes.io/images/kubernetes-192x192.png" height="40" width="40"/> Kubernetes: Kustomization
Deploying on Kubernetes is hassle-free:

Access sample definition files from [kubernetes/kustomization](https://github.com/evryn/kermoo/tree/main/docs/examples/kubernetes/kustomization) or clone the repository:
```bash
git clone https://github.com/evryn/kermoo
cd kermoo/docs/examples/kubernetes/kustomization
```
Apply the manifests using the Kustomization plugin:
```bash
kubectl apply -k .
```

> Note: Configuration changes necessitate a redeployment since updates don't automatically trigger one.

For additional configurations, refer to [Config Examples](https://github.com/evryn/kermoo/wiki/Config-Examples) and [Config Reference](https://github.com/evryn/kermoo/wiki/Config-Reference).

## <img src="https://helm.sh/img/apple-touch-icon-precomposed.png" height="45" width="45"/> Kubernetes: Helm Chart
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


## <img src="https://www.docker.com/wp-content/uploads/2023/04/cropped-Docker-favicon-180x180.png" height="40" width="40"/> Docker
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

## <img src="https://www.docker.com/wp-content/uploads/2023/04/cropped-Docker-favicon-180x180.png" height="40" width="40"/> Docker Compose
Setting up Kermoo with Docker Compose is a breeze:

Fetch sample definition files from [docker-compose/file-based](https://github.com/evryn/kermoo/tree/main/docs/examples/docker-compose/file-based), [docker-compose/inline](https://github.com/evryn/kermoo/tree/main/docs/examples/docker-compose/inline), or clone the repository:
```bash
git clone https://github.com/evryn/kermoo
cd kermoo/docs/examples/docker-compose/inline
```

Then, to run:
```bash
docker compose up # or docker-compose for older versions
```

For additional configurations, refer to [Config Examples](https://github.com/evryn/kermoo/wiki/Config-Examples) and [Config Reference](https://github.com/evryn/kermoo/wiki/Config-Reference).

## <img src="https://www.docker.com/wp-content/uploads/2023/04/cropped-Docker-favicon-180x180.png" height="40" width="40"/> Docker Swarm
Orchestrating Kermoo with Docker Swarm is straightforward:

Obtain sample definition files from either [docker-swarm/config-based](https://github.com/evryn/kermoo/tree/main/docs/examples/docker-swarm/config-based), [docker-swarm/inline](https://github.com/evryn/kermoo/tree/main/docs/examples/docker-swarm/inline), or clone the repository.

For config-based one, run:
```bash
git clone https://github.com/evryn/kermoo
cd kermoo/docs/examples/docker-swarm/config-based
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

## Debugging
Kermoo is not working as intended? Use the debugging mode to let it scream more verbosely in the logs. You can specify a log level like `debug` (good for debugging dubiously!), `info` (default), `warning`, `error`, `fatal` by:
- Specifying `-v LEVEL` flag.
- Setting `KERMOO_VERBOSITY` environment variable.