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

# Code hosting and automatic deploys (GitHub)

* App code: `git@github.com:bslandandhomeit-ctrl/bs-land.git` (`main` = production, `uat` = development)
* The web server pulls the app using its own read-only GitHub deploy key.
  Set it up once (prints a public key to paste into bs-land > Settings > Deploy keys):

```bash
ansible-playbook github_deploy_key.yml --vault-pass-file=~/.bsland_vault
```

* Deploys run from GitHub Actions (`bs-land/.github/workflows/deploy.yml`) on a
  self-hosted runner inside the network, because 10.3.0.51 has no public address.
  The runner computer needs: Ansible + the `community.crypto` collection, and SSH
  access as `itadmin` to the servers with `~/.ssh/id_ed25519` (see ansible.cfg).
  Install the runner from bs-land > Settings > Actions > Runners > New self-hosted
  runner, and give it the label `bsland-prod`.

* To deploy manually from the vendor's GitLab instead (during handover):

```bash
ansible-playbook --tags=web_app site.yml --vault-pass-file=~/.bsland_vault \
  -e app_repo_url=git@gitlab.com:boreypp/bs-land.git \
  -e app_repo_key_file=/home/itadmin/.ssh/id_ed25519
```
