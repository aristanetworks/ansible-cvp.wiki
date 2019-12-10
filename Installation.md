# Setup

You can install repository using different mechanismes.

- [Setup](#setup)
  - [Setup using Git for local testing.](#setup-using-git-for-local-testing)
  - [Use docker to test repository.](#use-docker-to-test-repository)
  - [Install collection from repository.](#install-collection-from-repository)

## Setup using Git for local testing.

1. Clone repository

```shell
# Clone repository
$ git clone https://github.com/aristanetworks/ansible-cvp.git

# Move to git folder
cd ansible-cvp
```

2. Install python virtual-environment

```shell
# Install virtualenv if not part of your system
$ python -m pip install virtualenv
```

3. Create virtual environment

```shell
# Create a virtual env named .venv
$ virtualenv --no-site-packages -p $(which python2.7) .venv

# Activate virtualenv
$ source .venv/bin/activate
```

4. Install collection requirements

```shell
# Install repsoitory requirements
$ pip install -r requirements.txt
```

5. (Optional) Update your ansible.cfg

Only if you want to use your own playbooks outside of [`examples/`]() folder of the repository.

```shell
# Get your current location
$ pwd
/path/to/your/project/

# Update your ansible.cfg
$ vim ansible.cfg
collections_paths = /path/to/your/project/
```

6. Run demo playbooks

Repository comes with an [`examples/`]() folder and different playbooks, you can use them after updating inventory file

```shell
# Move to examples folder
$ cd examples/

# Update inventory to point to your CV instance
$ vim inventory.ini

# Run playbook you want
$ ansible-playbook <playbook-to-test.yml>
```

> Note: All playbooks use a set of 3 devices named `veos{1-3}` that must be already part of your setup.

## Use docker to test repository.

A docker file is available for easy testing.

```shell
# Build docker image
$ make build-docker2.7

# Connect to docker
docker exec -it --rm ansible-cvp:latest2.7 sh

# Update inventory
$ vim inventory.ini
```

## Install collection from repository.

To install collection in your ansible setup, execute following commands:

```shell
# Clone repository
$ git clone https://github.com/aristanetworks/ansible-cvp.git

# Move to collection repository
$ cd ansible-cvp

# Build collection package
$ ansible-galaxy collection build --force ansible_collection/arista/cvp

# Install collection to your system
$ ansible-galaxy collection install arista-cvp-<VERSION>.tar.gz
```

Collection will be saved under `~/.ansible/collections/ansible_collection/`

