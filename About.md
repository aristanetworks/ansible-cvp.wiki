
This is an overview of __arista.cvp__ ansible collection to help you understand what features are provided by the collection as well as how to use modules in your own playbooks and roles. __ansible.cvp__ collection gives you a set of modules to interact with [CloudVision](https://www.arista.com/en/products/eos/eos-cloudvision) to provision and manage [Arista EOS](https://www.arista.com/en/products/eos) devices configuration. They use REST API provided by CloudVision to `add`/`update`/`delete` content on CV and execute generated tasks.

# What is ansible.cvp collection

__ansible.cvp__ is an Ansible collection to manage [Arista EOS](https://www.arista.com/en/products/eos) devices via [CloudVision](https://www.arista.com/en/products/eos/eos-cloudvision) (CV) solution. It uses REST API exposed by CV to execute actions configured in your roles and/or playbooks.

This collection focuses only on provisioning section of [CloudVision](https://www.arista.com/en/products/eos/eos-cloudvision) and support following items:

- _Static Configlets management_: Allow you to create, update and delete configlets on CV side based on content you generated previously with ansible or any other solution.

- Containers topology: CloudVision supports a container tree definition to make it easier to sort your topology and create an inheritance model with configlet. Collection support methods to create / update / delete containers.

- _Device configuration_: A device shall be attached to a container and can have a list of configlet. This collection allow you to manage devices information to bind configlets and attached them to their destination container.

- _Run pending tasks on CV side_: To apply changes on the network, pending tasks must be executed on CV side to apply new changes to devices. This collection support tasks execution and cancellation.

# What can it do?

__Generic Features__
* [x] Collect Facts from CV server to support intended approach in all modules.
* [x] Run tasks available on CV side with an optional execution timer.
* [x] Support tasks cancellation.

__Containers Topology__
* [x] Build a user defined containers topology.
* [x] Automatically remove unused containers from topology.

__Configlets Management__
* [x] Create configlet defined by user and update their content.
* [x] Allow configlet filtering to only target a set of configlet based on name.

__Devices management__
* [x] Attach a list of configlet to devices
* [x] Remove unlisted configlet attached to targetted devices.
* [x] Support device filtering to target only a subset of devices.
* [x] Move devices to destination container.

# What modules are included ?

__arista.cvp__ collection provides a list of modules to support features listed above:

- __`arista.cvp.cv_facts`__: Collect facts from CV.
- __`arista.cvp.cv_task`__: Manage tasks on CloudVision.
- __`arista.cvp.cv_configlet`__: Manage configlets on CloudVision.
- __`arista.cvp.cv_container`__: Containers topology management.
- __`arista.cvp.cv_device`__: Manage devices on CloudVision.

_Note:_ This collection has been tested with ansible `2.9` and above.