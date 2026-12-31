# Introduction to Security Tools and Best Practices

Linux offers a wide array of security tools designed to help protect your system from threats, detect potential vulnerabilities, and respond to security incidents. In this lecture, we'll cover key security tools and best practices, focusing on system auditing, intrusion detection, and basic penetration testing.

## 1. Auditing and Monitoring Tools

System auditing and monitoring tools are essential for tracking system activity, detecting suspicious behavior, and maintaining system integrity.

### 1.1 `auditd` - Auditing System Activity

`auditd` (Audit Daemon) is a powerful tool for tracking system activity and generating logs of security-relevant events. It's particularly useful for monitoring access to sensitive files and tracking system changes.

#### Example: Installing and Configuring `auditd`

- **Debian/Ubuntu**:
  ```bash
  sudo apt-get install auditd
  ```

- **CentOS/RHEL**:
  ```bash
  sudo yum install audit
  ```

1. Start the `auditd` service:
   ```bash
   sudo systemctl start auditd
   ```
2. Configure rules to monitor specific files:
   ```bash
   sudo auditctl -w /etc/passwd -p wa -k passwd_changes
   ```
   - This command logs any write or attribute changes to the `/etc/passwd` file.

3. View audit logs:
   ```bash
   sudo ausearch -k passwd_changes
   ```

### 1.2 `AIDE` - File Integrity Monitoring

AIDE (Advanced Intrusion Detection Environment) is a file integrity monitoring tool that checks for changes to files and directories by comparing them to a database of known-good states.

#### Example: Installing and Configuring AIDE

- **Debian/Ubuntu**:
  ```bash
  sudo apt-get install aide
  ```

- **CentOS/RHEL**:
  ```bash
  sudo yum install aide
  ```

1. Initialize the database and install it in one step. The `aide-common` package ships `aideinit` for exactly this:
   ```bash
   sudo aideinit
   ```
   - Doing it by hand instead means running `sudo aide --init` and then moving the result into place. The packaged configuration sets `database_in=file:/var/lib/aide/aide.db` and `database_out=file:/var/lib/aide/aide.db.new`, with no `.gz` suffix on either path even though `gzip_dbout=yes` means the contents are gzip-compressed - AIDE just never appends the extension. So `file` on the database reports gzip compressed data and `zcat` reads it, while plain `cat` or `grep` will only give you binary noise:
   ```bash
   sudo mv /var/lib/aide/aide.db.new /var/lib/aide/aide.db
   ```
2. Run a check to compare the current system state to the database:
   ```bash
   sudo aide --check
   ```
   - The package also installs a `dailyaidecheck.timer`, so once the database is initialised this comparison runs daily on its own and mails the report.

## 2. Basic Intrusion Detection and Prevention

Intrusion Detection Systems (IDS) monitor network traffic and system activity for signs of potential security breaches. In addition to detection, some tools can prevent attacks by blocking suspicious activity.

### 2.1 `fail2ban` - Blocking Brute Force Attacks

`fail2ban` is a simple yet effective intrusion prevention tool that monitors log files for repeated failed login attempts and blocks the offending IP addresses.

#### Example: Installing and Configuring `fail2ban`

- **Debian/Ubuntu**:
  ```bash
  sudo apt-get install fail2ban
  ```

- **CentOS/RHEL**:
  ```bash
  sudo yum install fail2ban
  ```

1. Start the `fail2ban` service:
   ```bash
   sudo systemctl start fail2ban
   ```
2. Configure `fail2ban` to monitor SSH logins:
   - Edit the `/etc/fail2ban/jail.local` file to include:
     ```bash
     [sshd]
     enabled = true
     port = ssh
     maxretry = 5
     ```
   - No `logpath` is set here on purpose. On Debian and Ubuntu, `paths-debian.conf` sets `sshd_backend = systemd` because these services log to the journal, and the systemd backend reads the journal instead of a file, so `logpath` is ignored. Set it only alongside an explicit `backend = polling`, and then only if you have configured rsyslog to write `/var/log/auth.log`.
3. Restart the `fail2ban` service:
   ```bash
   sudo systemctl restart fail2ban
   ```

### 2.2 `Suricata` - Network Intrusion Detection System

Suricata is a powerful, open-source network intrusion detection system (NIDS) that can detect and alert you to potential network attacks. It is the IDS packaged by Debian, Ubuntu, and Fedora, and it reads the same rule format as Snort.

#### Example: Installing and Configuring Suricata

1. **Install Suricata**:
   - **Debian/Ubuntu**:
     ```bash
     sudo apt-get install suricata
     ```

   - **CentOS/RHEL**:
     ```bash
     sudo dnf install suricata
     ```

2. **Configure Suricata**:
   - Edit the configuration file `/etc/suricata/suricata.yaml` to specify your network settings, the interface to watch, and alert outputs.
   - Fetch and update the rule set:
     ```bash
     sudo suricata-update
     ```

3. **Start Suricata** in IDS mode:
   ```bash
   sudo suricata -c /etc/suricata/suricata.yaml -i enp3s0
   ```
   - This command runs Suricata against the named interface. Alerts are written to `/var/log/suricata/fast.log` and, in JSON form, to `eve.json`.

Snort is the other well-known NIDS in this space. Snort 2 has reached end of life, and Snort 3 is configured through a Lua file (`snort.lua`) rather than the older `snort.conf`. Neither is packaged in the Ubuntu archive, so Snort 3 has to be installed from upstream.

## 3. Basic Penetration Testing Tools

Penetration testing (pen testing) involves simulating attacks on your system to identify vulnerabilities before malicious attackers do. Several tools can help with basic pen testing and vulnerability assessments.

### 3.1 `nmap` - Network Scanning

`nmap` is a widely used network scanning tool that can help you discover open ports, services, and potential vulnerabilities.

#### Example: Scanning a Network for Open Ports

```bash
nmap -sS -p- 192.168.1.0/24
```

- `-sS`: Performs a TCP SYN scan.
- `-p-`: Scans all ports on the target network.

### 3.2 `Metasploit` - Exploitation Framework

Metasploit is a powerful framework for discovering vulnerabilities, developing exploits, and executing attacks in a controlled environment.

#### Example: Installing and Running Metasploit

Metasploit is not in the Ubuntu or Debian archive and never has been, so there is no `apt` package to install. It comes preinstalled on security-oriented distributions such as Kali and Parrot; elsewhere, install it with Rapid7's own installer from the Metasploit website, which adds the project's repository and keeps the framework updated.

1. Start the Metasploit console:
   ```bash
   sudo msfconsole
   ```
2. Use Metasploit to search for and exploit vulnerabilities:
   ```bash
   search apache
   ```

### 3.3 `Nikto` - Web Server Scanner

`Nikto` is a web server scanner that can identify potential vulnerabilities in web servers and web applications.

#### Example: Scanning a Web Server with Nikto

```bash
nikto -h http://192.168.1.100
```

- This command scans the web server at the specified IP address for known vulnerabilities.

## 4. Best Practices for Security

In addition to using security tools, following best practices is essential for maintaining a secure Linux environment.

### 4.1 Regular System Updates

Keep your system up to date by regularly applying security patches and updates. Automated updates can be configured to ensure your system stays protected against the latest threats.

### 4.2 Least Privilege Principle

Limit user privileges to only what is necessary for their role. Avoid using the root account for day-to-day activities and rely on `sudo` for administrative tasks.

### 4.3 Monitoring and Reviewing Logs

Regularly review system logs for suspicious activity. Automated log monitoring tools can alert you to potential security issues in real-time.

### 4.4 Implementing Defense in Depth

Use a layered security approach that combines multiple security measures, such as firewalls, intrusion detection systems, and regular auditing, to protect your system from various attack vectors.

## Conclusion

Linux offers a wide range of security tools to help protect your system from threats. By implementing auditing with `auditd`, intrusion detection with `fail2ban` and Suricata, and using penetration testing tools like `nmap` and Metasploit, you can strengthen your security posture. Following best practices like regular updates, monitoring logs, and applying the principle of least privilege will further enhance your system's security. In the next lecture, we'll focus on practical security enhancements that can be applied to your Linux environment.