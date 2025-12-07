# hackweek-2026-system-roles

## Evaluated Roles

### Squid Proxy

- **Upstream**: [ansible-role-squid](https://galaxy.ansible.com/ui/standalone/roles/robertdebock/squid/)
- **Fork**: [Spectro34/ansible-role-squid](https://github.com/Spectro34/ansible-role-squid)
- **SLES 16**: Compatible works on SLES 16
- **Changes**: Metadata only [pr](https://github.com/robertdebock/ansible-role-squid/pull/17)

### Apache

- **Upstream**: [ansible-role-apache](https://galaxy.ansible.com/ui/standalone/roles/geerlingguy/apache/)
- **Fork**: [Spectro34/ansible-role-apache](https://github.com/Spectro34/ansible-role-apache)
- **SLES 16**: Compatible works on SLES 16
- **Changes**: Fixes bugs and adds missing functionality for SLE 15/16 [pr](https://github.com/geerlingguy/ansible-role-apache/pull/266)

### NFS

- **Upstream**: [ansible-role-nfs](https://galaxy.ansible.com/ui/standalone/roles/geerlingguy/nfs/)
- **Fork**: [Spectro34/ansible-role-nfs](https://github.com/Spectro34/ansible-role-nfs/tree/sles-support)
- **SLES 16**: Compatible works on SLES 16
- **Changes**: Adds SLE 15/16 and openSUSE support by creating OS-specific task files, uses the correct package name and service name for SUSE systems. rpcbind config works correctly on SLES. Tested on SLE 15 SP7 and SLE16 [pr](https://github.com/geerlingguy/ansible-role-nfs/pull/55)

### Samba

- **Upstream**: [ansible-role-samba](https://galaxy.ansible.com/ui/standalone/roles/geerlingguy/samba/)
- **Fork**: [Spectro34/ansible-role-samba](https://github.com/Spectro34/ansible-role-samba/tree/master)
- **SLES 16**: Compatible works on SLES 16
- **Changes**: Adds SLE and openSUSE support by adding SUSE package installation task and creating a SUSE.yml with daemon name. Tested on SLE16 [pr](https://github.com/geerlingguy/ansible-role-samba/pull/15)

### Kea DHCP

- **Upstream**: [ansible-kea-dhcp](https://galaxy.ansible.com/ui/standalone/roles/mrlesmithjr/kea-dhcp/)
- **Fork**: [Spectro34/ansible-kea-dhcp](https://github.com/Spectro34/ansible-kea-dhcp/tree/master)
- **SLES 16**: Compatible works on SLES 16
- **Changes**: Adds SLES and openSUSE support using `kea` package. Configures service names to match SLES conventions (kea-dhcp4, kea-dhcp-ddns, kea-dhcp6). Includes SLES-specific package installation task and updates metadata. Tested on SLES 16 [pr](https://github.com/mrlesmithjr/ansible-kea-dhcp/pull/12)

### BIND

- **Upstream**: [ansible-role-bind](https://galaxy.ansible.com/ui/standalone/roles/bertvv/bind/)
- **Fork**: [Spectro34/ansible-role-bind](https://github.com/Spectro34/ansible-role-bind)
- **SLES 16**: Compatible works on SLES 16
- **Changes**: Adds SLES and openSUSE support to the role, includes SLES specific vars. All role features were tested on SLES16 [pr](https://github.com/bertvv/ansible-role-bind/pull/224)

### kdump

- **Upstream**: [linux-system-roles/kdump](https://github.com/linux-system-roles/kdump/tree/main)
- **Fork**: [Spectro34/kdump](https://github.com/Spectro34/kdump/tree/main)
- **SLES 16**: Compatible works on SLES 16
- **Changes**: Adds SLE16+ and openSUSE support. Introduces SUSE-specific variables for packages, config file, and service name. Uses `kdumptool commandline -u` instead of grubby for crashkernel updates on SLES 16+. Ensures kdump service is only started when no reboot is required [pr](https://github.com/linux-system-roles/kdump/pull/267)

### Snapper

- **Upstream**: [aisbergg/ansible-role-snapper](https://github.com/aisbergg/ansible-role-snapper)
- **Fork**: [Spectro34/ansible-role-snapper](https://github.com/Spectro34/ansible-role-snapper)
- **SLES 16**: Compatible works on SLES 16
- **Changes**: Enhanced with additional snapshot management features for SLES 16+ and openSUSE systems. Adds SUSE-specific package and service configurations. Role now supports advanced snapshot operations including rollbacks, comparisons, and hooks on SLES 16+ [commit](https://github.com/aisbergg/ansible-role-snapper/commit/4c1642e52bccf51f0e7dbed929bcdab7380d8153)

### tftpd

- **Upstream**: [ansible-role-tftpd](https://galaxy.ansible.com/ui/standalone/roles/robertdebock/tftpd/)
- **Fork**: [Spectro34/ansible-role-tftpd](https://github.com/Spectro34/ansible-role-tftpd)
- **SLES 16**: Compatible works on SLES 16
- **Changes**: Tested and confirmed to work on SLES 16. Role installs and configures TFTP server with compatibility for SLES 16 systems
