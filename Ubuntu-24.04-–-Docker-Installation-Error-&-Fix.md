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
sudo rm /etc/apt/sources.list.d/docker.list >/dev/null 2>&1

sudo apt install -y ca-certificates curl gnupg

sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
  | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
https://download.docker.com/linux/ubuntu noble stable" \
| sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt update
```

## 3) Install Docker correctly

```
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

## 4) Enable Docker and add your user

```
sudo systemctl enable --now docker
sudo usermod -aG docker $USER
```

## 5) Reboot

```
sudo reboot
```

## 6) Verify installation

```
docker --version
docker compose version
```

## Summary

- Problem: `docker.io` conflicts with `containerd.io` on Ubuntu 24.04  
- Fix: Remove Ubuntu Docker packages  
- Then install official Docker CE packages  
- Install these packages:
  - `docker-ce`
  - `docker-ce-cli`
  - `containerd.io`
  - `docker-buildx-plugin`
  - `docker-compose-plugin`

## Quick Fix (copy & paste)

```
sudo apt-get remove -y docker.io containerd.io containerd
sudo apt --fix-broken install -y
sudo apt update
sudo apt install -y ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
https://download.docker.com/linux/ubuntu noble stable" \
| sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl enable --now docker
sudo usermod -aG docker $USER
```