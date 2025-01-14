Easiest way to setup the upgrade server is to download it from git and setup a separate python virtual environment for it, using a dedicated user:

```sh
export USERNAME=npbackup
# Create service user
useradd --no-create-home --system ${USERNAME}
su ${USERNAME}
```

```sh
cd /tmp
git clone https://github.com/netinvent/npbackup
mkdir -p "${SERVER_ROOT}"
mkdir -p "${PYTHON_ROOT}"
cp -R npbackup/upgrade_server -R /var/www
python -m venv "${PYTHON_ROOT}/venv"
"${PYTHON_ROOT}/venv/bin/python" -m pip install -r "${SERVER_ROOT}/upgrade_server/requirements.txt"
```

Once you're done, setup the upgrade_server conf file
```
cp /tmp/npbackup/examples/upgrade_server/upgrade_server.conf.dist /etc/npbackup-upgrade_server.conf
cp /tmp/npbackup/e
