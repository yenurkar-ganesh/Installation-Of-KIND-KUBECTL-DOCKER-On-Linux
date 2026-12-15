\

## Installation Of KIND, DOCKER, Kubectl for K8S

### 1. Install KIND
Download the pre-built binary from the official kind releases:

#### * Update the System First 
```bash 
~ sudo apt update -y 
```

#### 1. Download and install kind (automatically detects x86_64 vs aarch64):bash
```bash
[ $(uname -m) = x86_64 ] && curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.33.0/kind-linux-amd64 
[ $(uname -m) = aarch64 ] && curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.33.0/kind-linux-arm64 chmod +x ./kind 
sudo mv ./kind /usr/local/bin/kind
```

#### 2. Verify kind Version 
#### Using version
```bash
kind version
```

###  2. Install Docker

#### 1. Install the Docker.io 
```bash
~ sudo apt install docker.io 
~ sudo systemctl enable docker
~ sudo systemctl start docker 
~ sudo systemctl status docker 
~ sudo -i
```
#### 2. Verify the Docker status
```bash
~ sudo systemctl status docker 
~ sudo -i
```
#### 3. Verify the Docker version

```bash
~ sudo systemctl docker version
```
#### 4. Switch to Root User 

```bash
~ sudo -i
```

###  3. Install Kubectl
Download the latest stable kubectl binary directly from the official Kubernetes release channel:

#### 1.Download the binary (automatically detects amd64 vs arm64):
```bash
ARCH=$(dpkg --print-architecture)
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/${ARCH}/kubectl"
```
#### 2. Install it into /usr/local/bin:
```bash
~ sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
~ rm kubectl

```

#### 2. Verify the installation:
```bash
~ kubectl version --client

```

