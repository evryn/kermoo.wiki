# Getting Started with Kermoo

Hello there! 🌟 Ready to explore Kermoo? This guide will help you get started smoothly and efficiently.

## 🛠️ Prerequisites
Before diving in, ensure you've checked off these essentials:
- A compatible environment or cluster (e.g., local machine, VM, Kubernetes)
- Familiarity with YAML configurations 📜
- 🍿 Snacks (because, why not?)

## 🧭 Quick Setup
1. **Choose Your Installation**: Whether you're a Docker fan, like the flexibility of Docker Compose, lean towards Helm Chart, or prefer a binary – we've got you covered.
2. **Launch Kermoo**: Start it with your chosen configuration.

### Installation Options
Kermoo offers multiple installation paths:
- Docker 🐋
- Docker Compose 📑
- Helm Chart ⚓
- Executable Binary 💽

### Configuration Methods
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
kermoo start -f - <<<EOL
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

More configurations? Check [Advanced Configuration](LINK_HERE) and [Configuration Examples](LINK_HERE).

## 📑 Docker Compose
Orchestrate Kermoo with Docker Compose is simple as:
```config.yaml
# config.yaml
process:
  exit:
    after: 2s
    code: 5
```
```docker-compose.yml
# docker-compose.yaml
version: '3.7'
services:
  kermoo:
    image: evryn/kermoo
    command: start
    volumes:
      - "./config.yaml:~/.kermoo/config.yaml"
```

Then run:
```bash
docker compose up # or docker-compose for older versions
```

More configurations? Check [Advanced Configuration](LINK_HERE) and [Configuration Examples](LINK_HERE).


## ⚓ Helm Chart
Deploy Kermoo in your Kubernetes cluster with Helm. (Details to be added.)

More configurations? Check [Advanced Configuration](LINK_HERE) and [Configuration Examples](LINK_HERE).


## 💽 Binary
Grab a binary suitable for your OS from our [Releases](https://github.com/evryn/kermoo/releases). Here's a quick guide for Debian/Ubuntu:
```bash
wget [URL TO BINARY] -O /usr/bin/kermoo 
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

More configurations? Check [Advanced Configuration](LINK_HERE) and [Configuration Examples](LINK_HERE).

## Next Steps 🚀
All set up? Dive deeper with Kermoo:
- [Advanced Configurations](LINK_HERE)
- [Troubleshooting Guide](LINK_HERE)
- [Community Contributions](LINK_HERE)

Happy exploring, and may your systems run smoothly with Kermoo! 🚀
