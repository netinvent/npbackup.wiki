## What is it ?

NPBackup has an integrated autoupgrade function that allows clients to fetch newer binaries.

## Setup

Easiest way to setup the upgrade server is to download it from git and setup a separate python virtual environment for it, using a dedicated user:

```sh
export USERNAME=npbackup
export SERVER_ROOT=/var/npbackup_upgrade_server
export PYTHON_ROOT=/opt/upgrade_server

# Create service user
useradd --no-create-home --system ${USERNAME}
cd /tmp
git clone https://github.com/netinvent/npbackup
mkdir -p "${SERVER_ROOT}/dist"
mkdir -p "${PYTHON_ROOT}"
cp -R npbackup/upgrade_server -R "${SERVER_ROOT}"
python -m venv "${PYTHON_ROOT}/venv"
"${PYTHON_ROOT}/venv/bin/python" -m pip install -r "${SERVER_ROOT}/upgrade_server/requirements.txt"
```
$
Once you're done, setup the upgrade_server conf file
```sh
cp /tmp/npbackup/examples/upgrade_server/npbackup_upgrade_server.conf.dist /etc/npbackup_upgrade_server.conf
```

Setup adequate rights
```sh
chown ${USERNAME}:${USERNAME} "${SERVER_ROOT}"
chmod 775 -R "${SERVER_ROOT}"
chmod 775 -R "${PYTHON_ROOT}"
chown ${USERNAME}:${USERNAME} /etc/npbackup_upgrade_server.conf
```

At this point, you should customize the server conf file, at least for http server `username` and `password` entries.  
Once you're done, you can setup a systemd service with

```sh
cp /tmp/npbackup/examples/systemd/npbackup_upgrade_server.service /etc/systemd/system
systemctl enable npbackup_upgrade_server
systemctl start npbackup_upgrade_server
```

The server now running, you can check it with the following
```
curl localhost:8080/status
```


## Using the upgrade server

