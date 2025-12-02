## Vagrant (Development)

- **Requirements:** VirtualBox, Vagrant, Ansible.
- **Setup:** `cp .env.vagrant.example .env`
- **Run:** `cd vagrant && vagrant up`
- **Access:** App at `http://localhost:5000`

### Troubleshooting
If you encounter `VERR_VMX_IN_VMX_ROOT_MODE` (often caused by Docker Desktop running in parallel):
1. Stop Docker Desktop.
2. Run: `sudo rmmod kvm_intel` (or `kvm_amd`)
3. Run `vagrant up` again.