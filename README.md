# DeepBeginner

## how to use gpu

Dockerに

### ホスト環境でのGPUの確認

ホスト環境で`nvidia-smi`を用いてGPUの認識を確認する。

```console
$ nvidia-smi
Thu Jul 16 10:18:01 2026
+-----------------------------------------------------------------------------------------+
| NVIDIA-SMI 590.57                 Driver Version: 591.86         CUDA Version: 13.1     |
+-----------------------------------------+------------------------+----------------------+
| GPU  Name                 Persistence-M | Bus-Id          Disp.A | Volatile Uncorr. ECC |
| Fan  Temp   Perf          Pwr:Usage/Cap |           Memory-Usage | GPU-Util  Compute M. |
|                                         |                        |               MIG M. |
|=========================================+========================+======================|
|   0  NVIDIA GeForce RTX 3060        On  |   00000000:09:00.0  On |                  N/A |
|  0%   47C    P0             45W /  170W |    2732MiB /  12288MiB |      0%      Default |
|                                         |                        |                  N/A |
+-----------------------------------------+------------------------+----------------------+

+-----------------------------------------------------------------------------------------+
| Processes:                                                                              |
|  GPU   GI   CI              PID   Type   Process name                        GPU Memory |
|        ID   ID                                                               Usage      |
|=========================================================================================|
|  No running processes found                                                             |
+-----------------------------------------------------------------------------------------+
```

### コンテナ環境でのGPUの確認

```console
$ docker run --rm --gpus all nvidia/cuda:13.0.1-base-ubuntu24.04 nvidia-smi
Unable to find image 'nvidia/cuda:13.0.1-base-ubuntu24.04' locally
13.0.1-base-ubuntu24.04: Pulling from nvidia/cuda
Status: Downloaded newer image for nvidia/cuda:13.0.1-base-ubuntu24.04
docker: Error response from daemon: could not select device driver "" with capabilities: [[gpu]]

Run 'docker run --help' for more information
```

Docker自体がGPUを使えていないことが分かる。

### DockerのGPUオプションを確認


```console
$ docker info | grep -i runtime -A5
Runtimes: runc io.containerd.runc.v2
Default Runtime: runc
Init Binary: docker-init
containerd version:
runc version:
init version:
Security Options:
```

nvidiaの文字が無いのでdockerがnvidiaランタイムを認識していない。

### Nvidia Runtimeのインストール

Docker Desktopの場合、Nvidia Runtimeをインストールしなくても良いケースがある。  
今回は、WSL2のLinuxにインストールされているdocker-ceを用いる。

まずは、NVIDIA Container Toolkitを確認する。

```console
$ dpkg -l | grep nvidia-container
（何も表示されない）
```

`nvidia-container`が入っていないことで、dockerは`--gpus all`を解釈できない。


[手順](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html)は公式に準じる。
