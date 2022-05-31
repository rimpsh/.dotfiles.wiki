# Some docker setup stuff
## Move the data-root folder
From time to time it might be useful to move the docker data-root folder, located at: `/var/lib/docker`

### Step by step

* Stop the server:

``` bash
sudo systemctl stop docker.socket
sudo systemctl stop docker.service
```

* Edit the configuration file which can be found at /etc/docker/daemon.json (if the file is not there -> create it) and add the following:

```json
{
  "data-root": "/your/new/path/to/docker-data-root"
}
```

* Copy your data there:

```bash
sudo cp -r /var/lib/docker /your/new/path/to/docker-data-root
```

* Restart docker:

```bash
sudo systemctl start docker
```