__ansible.cvp__ comes with a set of different folders. One of the most important is `ansible_collections/arista/cvp` where all the ansible content take place.

# Documentation folder

Repository comes with a documentation folder. Every module is documented with inputs, outputs, and options:

- [cv_facts](https://github.com/aristanetworks/ansible-cvp/blob/master/docs/cv_facts.md)
- [cv_configlet](https://github.com/aristanetworks/ansible-cvp/blob/master/docs/cv_configlet.md)
- [cv_device](https://github.com/aristanetworks/ansible-cvp/blob/master/docs/cv_device.md)
- [cv_container](https://github.com/aristanetworks/ansible-cvp/blob/master/docs/cv_container.md)
- [cv_task](https://github.com/aristanetworks/ansible-cvp/blob/master/docs/cv_task.md)


# Collection structure

Collection uses Red Hat Ansible best practices:

```
ansible_collections
└── arista
    └── cvp
        ├── LICENSE
        ├── README.md
        ├── galaxy.yml
        ├── plugins
        │   ├── README.md
        │   ├── module_utils
        │   │   ├── __init__.py
        │   │   ├── cv_api2018.py
        │   │   ├── cv_api2019.py
        │   │   ├── cv_client.py
        │   │   └── cv_client_errors.py
        │   └── modules
        │       ├── cv_configlet.py
        │       ├── cv_container.py
        │       ├── cv_device.py
        │       ├── cv_facts.py
        │       └── cv_task.py
        └── tests
            ├── Makefile
            ├── README.md
            ├── ansible.cfg
            ├── inventory.ini
            ├── playbook.build.topology.yml
            └── playbook.reset.topology.yml
```

## Modules folder

The `ansible_collections/arista/cvp/plugins/modules` folder is where you will find all ansible modules with the following name structure: `<module_name>.py`

## Module Utils folder

The `ansible_collections/arista/cvp/plugins/module_utils` folder is where all the python backend take place. 

This content is mainly to communicate with CoudVision as required by any modules.

## Tests folder

This is where all the internal testing take place for development purpose. 2 different playbooks are here for workflow testing:

- `playbook.build.topology.yml`: Build a topology on CV using all available modules.
- `playbook.reset.topology.yml`: Reset lab to initial topology using all available modules.

Besides that, for any development related to a github issue, a playbook named `issue-<issueId>.yml` should be stored for easy testing.

This folder is also used by internal gitlab-ci to run automated testing on daily bassis.