# Practical Security Enhancements

While following standard security practices is crucial, applying additional security enhancements can further protect your Linux system. This lecture will cover practical security improvements, including securing logs, hardening user accounts, enhancing application-level security, and implementing secure backup and recovery strategies.

## 1. Securing Logs

System logs contain valuable information about system events, user activities, and potential security incidents. Ensuring that these logs are stored securely is essential for maintaining system integrity and privacy.

### 1.1 Secure Log Storage

By default, logs are stored in `/var/log/`. It’s important to ensure that this directory is protected from unauthorized access and that logs are rotated and archived properly.

#### Example: Securing the Log Directory

1. Leave the log directory itself as the distribution ships it. On Ubuntu `/var/log` is `drwxrwxr-x root syslog` (mode 0775, group `syslog`), and that is deliberate: `rsyslog` runs as the unprivileged `syslog` user and must be able to write there, while the `adm` group needs read access for administrators and tools. Tightening the directory to `700 root:root` stops rsyslog writing and breaks logging altogether.

   Harden the sensitive files instead, which is where the exposure actually is:
   ```bash
   sudo chmod 640 /var/log/auth.log
   sudo chgrp adm /var/log/auth.log
   ```

2. Implement log rotation using `logrotate` to prevent log files from growing too large and to ensure old logs are archived or deleted securely.

#### Example: Configuring `logrotate` for Secure Log Rotation

1. Edit or create a configuration file in `/etc/logrotate.d/`:
   ```bash
   /var/log/syslog {
       daily
       missingok
       rotate 7
       compress
       delaycompress
       notifempty
       create 0640 root adm
       sharedscripts
       postrotate
           /usr/lib/rsyslog/rsyslog-rotate
       endscript
   }
   ```

2. Test the `logrotate` configuration:
   ```bash
   sudo logrotate -d /etc/logrotate.conf
   ```

### 1.2 Centralized Logging

Centralized logging involves sending logs from multiple systems to a central log server for easier monitoring and analysis. This can be especially useful in larger environments where tracking security events across multiple machines is necessary.

#### Example: Configuring `rsyslog` for Remote Logging

1. On the log server, configure `rsyslog` to accept logs from remote hosts:
   ```bash
   sudo nano /etc/rsyslog.conf
   ```
   Uncomment the following lines:
   ```bash
   module(load="imudp")
   input(type="imudp" port="514")
   module(load="imtcp")
   input(type="imtcp" port="514")
   ```

2. On the client machines, configure `rsyslog` to send logs to the remote server:
   ```bash
   sudo nano /etc/rsyslog.d/remote.conf
   ```
   Add the following line, using `@@` for TCP rather than a single `@`, which would send the logs as plaintext UDP:
   ```bash
   *.* @@192.168.1.100:514
   ```

3. Restart the `rsyslog` service on both the server and client:
   ```bash
   sudo systemctl restart rsyslog
   ```

## 2. Hardening User Accounts

Ensuring that user accounts are properly configured and secured is a critical aspect of system security. This includes removing unnecessary accounts, implementing account lockout policies, and monitoring user activities.

### 2.1 Removing or Disabling Unnecessary User Accounts

Unnecessary user accounts pose a security risk as they can be exploited by attackers to gain access to the system. It’s essential to remove or disable accounts that are no longer needed.

#### Example: Listing and Removing User Accounts

1. List all user accounts:
   ```bash
   getent passwd | cut -d: -f1
   ```
   - `getent` queries every configured name service, so it also shows accounts that come from SSSD, LDAP, or `systemd-userdb`. Reading `/etc/passwd` directly misses all of those.

2. Remove an unnecessary user account:
   ```bash
   sudo userdel username
   ```

3. Alternatively, disable the user account without deleting it:
   ```bash
   sudo usermod -L -e 1 username
   ```
   - `-L` on its own only locks the password, which does not stop SSH public-key authentication: a key already in the account's `authorized_keys` still logs in, and that is the realistic way back into a "disabled" account. Adding `-e 1` expires the account itself, which does block it. Setting the login shell to `/usr/sbin/nologin` is the other common way to close it off.

### 2.2 Implementing Account Lockout Policies

Account lockout policies help prevent brute force attacks by locking an account after a certain number of failed login attempts.

#### Example: Configuring PAM for Account Lockout

`pam_tally2` was removed from Linux-PAM in version 1.5.0 and is no longer shipped, so a stanza naming it makes PAM fail to load the module. Use `pam_faillock` instead.

1. Set the options in `/etc/security/faillock.conf`:
   ```bash
   deny = 5
   unlock_time = 900
   ```
   - This configuration locks the account after 5 failed login attempts and unlocks it after 15 minutes.
2. Add the module to the authentication stack. On Debian and Ubuntu, add it through `pam-auth-update` or a local profile rather than editing `/etc/pam.d/common-auth` by hand, since that file is managed by `pam-auth-update` and local changes inside its markers are overwritten on upgrade:
   ```bash
   auth required pam_faillock.so preauth silent deny=5 unlock_time=900
   auth [default=die] pam_faillock.so authfail deny=5 unlock_time=900
   account required pam_faillock.so
   ```

### 2.3 Monitoring User Activity

Monitoring user activity is crucial for detecting suspicious behavior, especially on systems with multiple users or administrative accounts.

#### Example: Using `last` to View Login History

The `last` command displays a list of recent logins, showing which users accessed the system and when.

```bash
last
```

## 3. Securing Application-Level Configurations

In addition to securing the operating system, it’s important to harden the configuration of critical applications like web servers, databases, and other services that interact with the outside world.

### 3.1 Securing Web Servers (e.g., Apache, Nginx)

Web servers are often targeted by attackers. Properly configuring and securing these servers is essential for protecting the system and any hosted applications.

#### Example: Basic Apache Hardening

1. Disable unnecessary Apache modules:
   ```bash
   sudo a2dismod autoindex
   sudo a2dismod status
   ```

2. Enforce HTTPS by redirecting HTTP traffic to HTTPS. The redirect belongs in the enabled `*:80` site, which is `000-default.conf`; `default-ssl.conf` is the `:443` vhost, so a `<VirtualHost *:80>` block there would never serve the plaintext port:
   ```bash
   sudo nano /etc/apache2/sites-available/000-default.conf
   ```
   Add the following lines:
   ```bash
   <VirtualHost *:80>
       ServerName example.com
       Redirect permanent / https://example.com/
   </VirtualHost>
   ```
   Then make sure the site is enabled and reload Apache:
   ```bash
   sudo a2ensite 000-default
   sudo systemctl reload apache2
   ```

3. Enable the SSL module and restart Apache:
   ```bash
   sudo a2enmod ssl
   sudo systemctl restart apache2
   ```

### 3.2 Securing Databases (e.g., MySQL, PostgreSQL)

Databases store critical data and must be properly secured to prevent unauthorized access or data breaches.

#### Example: Basic MySQL Hardening

1. Run the MySQL secure installation script to configure basic security settings:
   ```bash
   sudo mysql_secure_installation
   ```

2. Restrict access to the MySQL service by binding it to the local interface:
   ```bash
   sudo nano /etc/mysql/my.cnf
   ```
   Set the following line:
   ```bash
   bind-address = 127.0.0.1
   ```

3. Create separate database users with limited privileges for different applications, rather than using a single superuser account.

## 4. Backup and Recovery Strategies

Having a robust backup and recovery strategy is crucial for ensuring that your data can be restored in the event of a disaster, data corruption, or a security breach.

### 4.1 Secure Backup Practices

Backups should be encrypted and stored in a secure location to protect them from unauthorized access or theft.

#### Example: Automating Encrypted Backups

1. Create a backup script that compresses and encrypts your data:
   ```bash
   #!/bin/bash
   tar -czvf /backup/backup.tar.gz /path/to/data
   gpg --output /backup/backup.tar.gz.gpg --symmetric /backup/backup.tar.gz
   rm /backup/backup.tar.gz
   ```

2. Schedule the script to run daily using `cron`:
   ```bash
   crontab -e
   ```
   Add the following line:
   ```bash
   0 0 * * * /path/to/backup_script.sh
   ```

### 4.2 Testing Backup and Recovery Processes

Regularly testing your backup and recovery processes ensures that you can successfully restore data when needed. This should be an integral part of your disaster recovery plan.

#### Example: Restoring Data from an Encrypted Backup

1. Decrypt the backup file:
   ```bash
   gpg --decrypt backup.tar.gz.gpg > backup.tar.gz
   ```

2. Extract the compressed data:
   ```bash
   tar -xzvf backup.tar.gz
   ```

## Conclusion

Practical security enhancements are an essential part of maintaining a secure Linux system. By securing logs, hardening user accounts, enhancing application-level security, and implementing secure backup and recovery strategies, you can significantly reduce the risk of security breaches and ensure that your data remains protected. These enhancements, combined with the tools and practices covered in earlier lectures, will help create a robust security framework for your Linux environment.