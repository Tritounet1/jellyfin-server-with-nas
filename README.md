# Jellyfin Server with nas

Self-hosted media server using Docker and Jellyfin. 

Configure jellyfin server with a NAS.

## Run on windows

```sh
docker compose -f windows.docker-compose.yml up -d
```

### Prerequisites: Mount Network Folders in WSL (Ubuntu or other distro)

**1. Install CIFS utilities:**

```bash
sudo apt update
sudo apt install -y cifs-utils
```

**2. Create mount points:**

```bash
sudo mkdir -p /mnt/nas/films
sudo mkdir -p /mnt/nas/series
```

**3. Mount network shares:**

```bash
sudo mount -t cifs //YOUR_NAS_IP/Films /mnt/nas/films -o guest,uid=1000,gid=1000
sudo mount -t cifs //YOUR_NAS_IP/Series /mnt/nas/series -o guest,uid=1000,gid=1000
```

**4. Verify mounts:**

```bash
ls /mnt/nas/films
ls /mnt/nas/series
```

**5. Make mounts persistent (optional):**

Edit `/etc/fstab`:

```bash
sudo nano /etc/fstab
```

Add these lines at the end:

```
//YOUR_NAS_IP/Films /mnt/nas/films cifs guest,uid=1000,gid=1000,_netdev 0 0
//YOUR_NAS_IP/Series /mnt/nas/series cifs guest,uid=1000,gid=1000,_netdev 0 0
```

Test the configuration:

```bash
sudo umount /mnt/nas/films /mnt/nas/series /mnt/nas/usb
sudo mount -a
ls /mnt/nas/films
```

---

## Run on Linux

```sh
docker compose -f linux.docker-compose.yml up -d
```

### Prerequisites

**Install CIFS utilities:**

```bash
sudo apt update
sudo apt install -y cifs-utils
```

**Note:** Network shares are mounted automatically by Docker volumes.

---

## Access Jellyfin

Open your browser and navigate to:

```
http://localhost:8096
```

Follow the setup wizard to:
1. Create an admin account
2. Add media libraries
3. Configure metadata providers

---

## Configuration

### Jellyfin Paths (Inside Container)

- Films: `/media/films`
- Series: `/media/series`
- Config: `/config`

---

## Troubleshooting

### Docker: Permission Denied

Add your user to the docker group:

```bash
sudo usermod -aG docker $USER
```

Log out and log back in, then verify:

```bash
docker ps
```

### Jellyfin: Media Not Visible

Check if mounts are visible inside the container:

```bash
docker exec -it jellyfin ls /media/films
docker exec -it jellyfin ls /media/series
```

If empty, verify:
1. Network shares are mounted on the host (WSL for Windows)
2. Docker container has restarted after mounting
3. Paths in docker-compose.yml are correct

### WSL: Docker Command Not Found (on windows)

Enable WSL integration in Docker Desktop:
1. Open Docker Desktop
2. Go to Settings → Resources → WSL Integration
3. Enable integration with Ubuntu
4. Click "Apply & Restart"
