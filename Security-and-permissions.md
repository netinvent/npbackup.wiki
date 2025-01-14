## Security and permissions

While it is really advisable to use a write only target (like `rest-server` with `--append-only` option or an S3 server with specific rules), NPBackup assumes that the Backup client might be highjacked, and thus tries to hide most information.

Repo URI and Repo password are encrypted in the config file.

## Manager Password

## Permissions