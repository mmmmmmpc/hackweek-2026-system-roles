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
