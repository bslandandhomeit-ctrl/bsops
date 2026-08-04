# Tools installation

* [Python](https://docs.astral.sh/uv/getting-started/installation)
* [Ansible](https://docs.ansible.com/projects/ansible/latest/installation_guide/intro_installation.html)
* [WSL] For window user

# Generate SSH key If don't have one

```bash
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519 -C "your_name"
```

# Save Vault password

```bash
# Create vault pass file
touch ~/.bsland_vault
chmod 600 ~/.bsland_vault

# Copy vault password into the file
export BSLAND_VAULT_PASS="change_vault_pass_here"
echo "$BSLAND_VAULT_PASS" > ~/.bsland_vault 
```

# Bootstap servers provision

```bash
ansible-playbook bootstrap.yml --vault-pass-file=~/.bsland_vault
```

# Postgres database installation 

```bash
ansible-playbook db.yml --vault-pass-file=~/.bsland_vault
```

# Issue web server SSL certificate

```bash
ansible-playbook certificate.yml --vault-pass-file=~/.bsland_vault
```

# Up and running web server

```bash
ansible-playbook --tags=web_server site.yml --vault-pass-file=~/.bsland_vault
```

# Deploy web application 

```bash
ansible-playbook --tags=web_app site.yml --vault-pass-file=~/.bsland_vault
```

# Encrypt/Decrypt/Edit sensitive files

```bash
-- Encrypt
ansible-vault encrypt group_vars/*  --vault-pass-file=~/.bsland_vault
ansible-vault encrypt roles/web_app/files/web_app.env --vault-pass-file=~/.bsland_vault
```

```bash
-- Decrypt 
ansible-vault decrypt group_vars/*  --vault-pass-file=~/.bsland_vault
ansible-vault decrypt roles/web_app/files/web_app.env --vault-pass-file=~/.bsland_vault
```

```bash
-- Edit 
ansible-vault edit roles/web_app/files/web_app.env --vault-pass-file=~/.bsland_vault
```
