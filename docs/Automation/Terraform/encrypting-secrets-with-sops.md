# Encrypting projects with SOPS

!!! info "Source"
    Originally written by Seige for [HomelabCommunity/guides](https://github.com/HomelabCommunity/guides/blob/e29fe70/docs/guides/Automation%20%26%20Orchestration/Terraform/encrypting-secrets-with-sops.md).

### Installation \[pkg - direnv and age\]

```bash
sudo apt install direnv age
```

Installing sops with ansible for simplicity

```bash
ansible-playbook community.sops.install_localhost
```

### Setup age

Create a directory for storing your SOPS age keys. Then generate a private key and public key utilizing **age**.

```bash
mkdir -p ~/.config/sops/age
age-keygen -o ~/.config/sops/age/keys.txt
cat ~/.config/sops/age/keys.txt
```

### Creating a .envrc file to load into the shell

For **zsh** shell, you need to hook the process; look in: [https://direnv.net/docs/hook.html](https://direnv.net/docs/hook.html)

```bash
#shellcheck disable=SC2148,SC2155
export SOPS_AGE_KEY_FILE=$(expand_path ~/.config/sops/age/keys.txt)
```

!!! note
    The `shellcheck disable` line stops ShellCheck from flagging the direnv-specific syntax.

Load the age into the directory

```bash
direnv allow
```

!!! tip
    `grep -oP` needs GNU grep. On macOS, install it with `brew install grep` and use `ggrep`.

### Encrypting files

```bash
sops --encrypt --age $(cat $SOPS_AGE_KEY_FILE |grep -oP "public key: \K(.*)") -i file-to-encrypt.yaml
```

### Decrypting files

```bash
sops --decrypt --age $(cat $SOPS_AGE_KEY_FILE |grep -oP "public key: \K(.*)") -i file-to-encrypt.yaml
# OR
sops --decrypt --age $(cat $SOPS_AGE_KEY_FILE |grep -oP "public key: \K(.*)") -i file-to-encrypt.yaml > decrypted-file.yaml
```

### How to use

For Terraform, create a **terraform.sops.yaml** file that holds the variables you want to keep secret.

```hcl
#===============================================================================
# vSphere Provider
#===============================================================================

terraform {
  required_providers {
    sops = {
      source = "carlpett/sops"
         version = "0.7.2"
      }
   }
}

data "sops_file" "vsphere-secrets" {
   source_file = "terraform.sops.yaml"
}

# Configure the vSphere Provider
provider "vsphere" {
   vsphere_server = "${var.vsphere_vcenter}"
   user = data.sops_file.vsphere-secrets.data["vsphere_user"]
   password = data.sops_file.vsphere-secrets.data["vsphere_password"]

   allow_unverified_ssl = "${var.vsphere_unverified_ssl}"
}

# Configure the Vultr Provider
provider "vultr" {
   api_key = "${data.sops_file.vsphere-secrets.data["vultr_api_key"]}"
   rate_limit = 100
   retry_limit = 3
}
```
