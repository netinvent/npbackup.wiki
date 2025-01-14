## Security and permissions

While it is really advisable to use a write only target (like `rest-server` with `--append-only` option or an S3 server with specific rules), NPBackup assumes that the Backup client might be highjacked, and thus tries to hide most information.

Repo URI and Repo password are encrypted in the config file.

## Manager Password

In order to protect the encrypted data, it is advised to set a manager password.  
In the GUI, use the configuration interface, in the destination tab, and use `set permissions`.  
This will allow you to choose between 3 permission levels, and provide a password.  
![{7506155E-CAA2-4E0D-8839-E4710055844D}](https://github.com/user-attachments/assets/bfa2ef58-b110-401e-8bcf-f795f7d35bfb)

Once set, the password will be invisible in the configuration file.  
Clues that a password exist are in the gui via `manager password initialized` or in the configuration file with via `is_protected: true` parameter.

The manager password is set at repo level, but keep in mind that every manager password can decrypt any repo in the same configuration file.

## Permissions