# Themes:

### Theme 01: Basic Time Sync and Account Policy Enforcement

Summary: Learn core admin tasks and simple hardening.

* System Admin (All Servers)
   * Enforce time synchronization: Configure NTP (Linux) and ensure Windows Time Service is running.
   * Validate and configure correct DNS settings on every host.
* System Hardening (All Servers)
   * Set SSH crypto policy (Ciphers) on Rocky servers to modern standards.
   * Block SMB inbound traffic on Windows firewall.
* AD DS GPO Hardening (Windows Domain Members)
   * Enforce password complexity via registry edits.
   * Set maximum password age to 60 days via Ansible win_regedit.
   * Disable guest account through registry or security policy settings.

Screenshot of that part of the playbook:

Screenshot of it running:

### Theme 02: SSH & Firewall Refinement Lab

Summary: Focus on hardening remote access and network exposure.

* System Admin (All Servers)
   * Test Ansible ping connectivity from Controller to all nodes.
   * List open network ports using netstat or PowerShell equivalents.
* System Hardening (All Servers)
   * Configure Rocky hosts' firewall to allow SSH only from management subnet.
   * Disable PowerShell remoting on Windows workstations but keep it on MGMT01.
* AD DS GPO Hardening (Windows Domain Members)
   * Enforce Windows Defender real-time protection via registry.
   * Set screensaver timeout and password lock (user policy).
   * Disable storing passwords using reversible encryption.

Screenshot of that part of the playbook:

Screenshot of it running:

### Theme 03: Disk and File System Checks

Summary: Practice storage management and filesystem hardening.

* System Admin (All Servers)
   * Use Ansible to check disk layout (lsblk on Linux, Get-Partition on Windows).
   * Ensure there is at least 10% free space on all primary partitions.
* System Hardening (All Servers)
   * Disable automounting of new filesystems on Rocky servers.
   * Verify Windows BitLocker status (read-only, no enabling to avoid bandwidth/time hit).
* AD DS GPO Hardening (Windows Domain Members)
   * Prevent users from installing removable storage drivers
   * Redirect Documents folder to network share.
   * Enforce logoff after 15 minutes of inactivity.

Screenshot of that part of the playbook:

Screenshot of it running:

### Theme 04: User Access and Audit Controls

Summary: Enhance user access controls and auditing.

* System Admin (All Servers)
   * Create a new local admin account on each server (with random strong password).
   * Pull and display last 5 successful logins.
* System Hardening (All Servers)
   * Enable auditing of login attempts on Rocky servers.
   * Set Windows audit policies: success and failure for logon events.
* AD DS GPO Hardening (Windows Domain Members)
   * Disable anonymous SID enumeration.
   * Force Smart Card logon (optional, simulate via policy without requiring actual cards).
   * Restrict local logon to Administrators only.

Screenshot of that part of the playbook:

Screenshot of it running:

### Theme 05: Patch Baseline and Configuration Drift

Summary: Light patching validation and config consistency.

* System Admin (All Servers)
   * Use Ansible to check for pending updates without installing them (avoid bandwidth).
   * Validate OS version and build numbers across environment.
* System Hardening (All Servers)
   * Compare SSHD config file checksums to detect drift on Rocky servers.
   * Ensure Windows firewall rules haven’t changed (baseline vs. current).
* AD DS GPO Hardening (Windows Domain Members)
   * Enforce software restriction policy disallowing executables from temp folders.
   * Disable command prompt and script execution for users.
   * Force auto-update of Windows Defender signatures.

Screenshot of that part of the playbook:

Screenshot of it running:
