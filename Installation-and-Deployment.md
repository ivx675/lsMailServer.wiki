# Installation and Deployment

lsMailServer can be installed directly on Windows or deployed using Docker.

## Windows Installation

lsMailServer can run directly on Windows without a separate installer.

### 1. Install .NET 10 (ASP.NET Core Runtime)

lsMailServer requires **.NET 10 Runtime** to run on Windows.

Download and install the [.NET 10 Runtime](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) from Microsoft.

The .NET SDK is not required.

### 2. Download lsMailServer

Download the latest Windows binaries from the [GitHub Releases](https://github.com/ivx675/lsMailServer/releases) page.

### 3. Extract the Files

Extract the downloaded archive to your preferred installation directory, for example:

`C:\lsMailServer`

### 4. Windows Service Installation

Run `_windows-install.bat` as Administrator to install lsMailServer as a Windows service.

### Windows Service Removal

Run `_windows-uninstall.bat` as Administrator to remove the lsMailServer Windows service.

---

## Docker Deployment

lsMailServer is available as a Docker image, allowing deployment without manually installing .NET.

Docker must be installed on the host system.

### 1. Pull the Docker Image

Download the latest lsMailServer image:

```bash
docker pull ivx675/lsmailserver:latest
```

### 2. Create a Persistent Data Volume

lsMailServer stores its configuration, mailboxes, and other persistent data in the `Data` directory.

Create a Docker named volume to preserve this data when the container is updated or replaced:

```bash
docker volume create lsmailserver-data
```

The volume is managed by Docker and exists independently of the container.

### 3. Run the Container

Start lsMailServer in a detached Docker container with persistent storage.

**Linux / macOS:**

```bash
docker run -d \
  --name lsmailserver \
  --restart unless-stopped \
  -p 25:25 \
  -p 465:465 \
  -p 110:110 \
  -p 143:143 \
  -p 995:995 \
  -p 993:993 \
  -p 5001:5001 \
  -v lsmailserver-data:/app/Data \
  ivx675/lsmailserver:latest
```

**Windows PowerShell:**

```powershell
docker run -d `
  --name lsmailserver `
  --restart unless-stopped `
  -p 25:25 `
  -p 465:465 `
  -p 110:110 `
  -p 143:143 `
  -p 995:995 `
  -p 993:993 `
  -p 5001:5001 `
  -v lsmailserver-data:/app/Data `
  ivx675/lsmailserver:latest
```

The `-v` option mounts the persistent Docker volume to the application's `Data` directory.

The `--restart unless-stopped` option configures Docker to automatically restart the container after failures or host restarts, unless the container was explicitly stopped.

### 4. Updating lsMailServer

To update lsMailServer to the latest Docker image, first download the new image:

```bash
docker pull ivx675/lsmailserver:latest
```

Stop and remove the existing container:

```bash
docker stop lsmailserver
docker rm lsmailserver
```

Recreate the container using the same `docker run` command from Step 3.

**Important:** Always use the same `lsmailserver-data` volume when recreating the container.

The new container will use the existing persistent data, including mailboxes and configuration.

It is recommended to back up the data volume before upgrading.

### 5. Persistent Data

Docker volumes are independent of containers.

| Operation | Data preserved |
|-----------|----------------|
| Container restart | Yes |
| Container stop | Yes |
| Container removal | Yes |
| Image update | Yes |
| Container recreation using the same volume | Yes |
| Volume deletion | No |

**Important:** Removing a container does not remove its named volume. However, deleting the volume permanently removes the stored data unless a backup exists.

### 6. Docker Hub

The official Docker image is available at:

[ivx675/lsmailserver on Docker Hub](https://hub.docker.com/r/ivx675/lsmailserver)