# Installation and Deployment

lsMailServer can be installed directly on Windows or Linux, or deployed using Docker.

## Windows Installation

lsMailServer can run directly on Windows without a separate installer.

### 1. Install .NET 10 (ASP.NET Core Runtime)

lsMailServer requires the **.NET 10 ASP.NET Core Runtime** on Windows.

Download and install the [ASP.NET Core Runtime for .NET 10](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) from Microsoft.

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

Docker must be installed on the host system and configured to run Linux containers.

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

Initialize ownership of the new volume for the lsMailServer application user (UID/GID `1654`):

```bash
docker run --rm --user 0:0 -v lsmailserver-data:/data alpine sh -c 'chown 1654:1654 /data'
```

Both commands work in Linux/macOS Bash and Windows PowerShell.

The permission command only changes ownership of the volume's root directory. It does not change ownership of existing files within the volume. Run it for a new volume before starting lsMailServer. If restoring an existing volume, verify permissions of its contents separately.

**Note:** UID/GID `1654` must match the runtime user configured in the lsMailServer image.

### 3. Run the Container

Start lsMailServer in a detached Docker container with persistent storage.

**Linux / macOS (Bash):**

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

The `-v` option mounts the persistent Docker volume to the application's `Data` directory. These examples assume the image uses `/app/Data` as its persistent data path.

The `--restart unless-stopped` option configures Docker to restart the container after failures or host restarts unless it was explicitly stopped.

### 4. Updating lsMailServer

Download the latest Docker image:

```bash
docker pull ivx675/lsmailserver:latest
```

Stop and remove the existing container:

```bash
docker stop lsmailserver
docker rm lsmailserver
```

Recreate the container using the same `docker run` command from Step 3.

**Important:** Always use the same `lsmailserver-data` volume when recreating the container. The new container will reuse the existing persistent data, including mailboxes and configuration.

Back up the volume before upgrading, particularly if the new release changes stored data formats.

### 5. Persistent Data

Docker named volumes are independent of containers.

| Operation | Data preserved |
|-----------|----------------|
| Container restart | Yes |
| Container stop | Yes |
| Container removal | Yes |
| Image update | Yes |
| Container recreation using the same volume | Yes |
| Volume deletion | No |

**Important:** Removing a container does not remove its named volume. Deleting the volume removes its stored data unless a backup exists.

### 6. Docker Hub

The official Docker image is available at [ivx675/lsmailserver on Docker Hub](https://hub.docker.com/r/ivx675/lsmailserver).

---

## Linux Installation

lsMailServer can run directly on Linux or as a systemd service.

These instructions are intended for Linux distributions using systemd, such as Ubuntu and Debian.

### 1. Install .NET 10 (ASP.NET Core Runtime)

lsMailServer requires the **.NET 10 ASP.NET Core Runtime**.

Download and install the appropriate runtime for your Linux distribution from [Microsoft's .NET 10 downloads](https://dotnet.microsoft.com/en-us/download/dotnet/10.0).

The .NET SDK is not required.

Verify the installation:

```bash
dotnet --list-runtimes
```

### 2. Download lsMailServer

Download the latest Linux binaries from the [GitHub Releases](https://github.com/ivx675/lsMailServer/releases) page.

Extract the downloaded archive to your preferred installation directory, for example:

`/opt/lsmailserver`

### 3. Configure lsMailServer

Before starting the server, review the configuration file:

`Data/appsettings.json`

Configure network bindings, TLS certificates, authentication settings, and mail server options.

### 4. Linux Service Installation

From the extracted installation directory, run `_linux-install.sh` as root to install lsMailServer as a systemd service:

```bash
sudo bash _linux-install.sh
```

The installation script:

- Verifies the required environment.
- Creates a dedicated `lsmailserver` system account if necessary.
- Configures ownership of the `Data` directory.
- Registers the systemd service.
- Grants permission to bind to privileged ports below 1024.
- Enables automatic startup and starts the service.

The service uses the directory containing the installation script, so no fixed installation path is required.

### 5. Service Management

Check service status:

```bash
sudo systemctl status lsmailserver
```

Restart the service:

```bash
sudo systemctl restart lsmailserver
```

Stop the service:

```bash
sudo systemctl stop lsmailserver
```

View service logs:

```bash
sudo journalctl -u lsmailserver -f
```

### Linux Service Removal

Run `_linux-uninstall.sh` as root to remove the lsMailServer systemd service:

```bash
sudo bash _linux-uninstall.sh
```

The script stops and disables the service, removes its systemd registration, and reloads systemd.

**Application files, configuration, mailboxes, and other data in the `Data` directory are preserved.**
