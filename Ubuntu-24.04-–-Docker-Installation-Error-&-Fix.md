This page explains the common Docker installation error on Ubuntu 24.04 (Noble) and the exact fix to use every time you reinstall the system.

## The Error

When running:

```
sudo apt install -y docker.io docker-compose-plugin
```

You may see:

```
containerd.io : Conflicts: containerd
E: Error, pkgProblemResolver::Resolve generated breaks
```

### Why this happens

- Ubuntu 24.04 ships with its own `containerd`
- The `docker.io` package tries to install `containerd.io`
- These packages conflict with each other
- Result: Docker installation fails

## The Fix

Remove Ubuntu’s Docker packages and install Docker from the official Docker repository.

## 1) Remove conflicting/old packages

```
sudo apt-get remove -y docker.io containerd.io containerd
sudo apt --fix-broken install -y
```

## 2) Add Docker’s official repository

```
sudo apt update
sudo rm /etc/apt/sources.list.
```