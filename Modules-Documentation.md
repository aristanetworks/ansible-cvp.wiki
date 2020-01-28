# Modules documentation

- [Modules documentation](#modules-documentation)
  - [List of available modules.](#list-of-available-modules)
  - [Collection overview](#collection-overview)
  - [Connection parameters.](#connection-parameters)
  - [Collect Facts from CloudVision.](#collect-facts-from-cloudvision)
  - [Manage devices in CloudVision.](#manage-devices-in-cloudvision)
  - [Manage Configlets in CloudVision.](#manage-configlets-in-cloudvision)
  - [Manage containers for network provisioning.](#manage-containers-for-network-provisioning)
  - [Execute tasks on CloudVision](#execute-tasks-on-cloudvision)

## List of available modules.

`ansible.cvp` collection provides a set of modules to manage CloudVision provisioning system:

- __arista.cvp.cv_facts__ - Collect CVP facts from server like list of containers, devices, configlet and tasks.
- __arista.cvp.cv_configlet__ -  Manage configlet configured on CVP.
- __arista.cvp.cv_container__ -  Manage container topology and attach configlet and devices to containers.
- __arista.cvp.cv_device__ - Manage devices configured on CVP
- __arista.cvp.cv_task__ - Run tasks created on CVP.

## Collection overview

This collection is built using an idempotency approach meaning that inputs will be a user's description of what it should be on CloudVision and `arista.cvp` modules will compare information from `arista.cvp.cv_facts` with expected topology to execute changes.

This approach requires to refresh facts when you configure Cloudvision with a specific set of elements and then use them to your devices. It is an expected behavior and should be done only during provisioning phase and not during run phases.


## Connection parameters.

`arista.cvp` collection rely on [`HTTPAPI`](https://docs.ansible.com/ansible/latest/plugins/httpapi.html) connection plugin for authentication. These elements shall be declared using this plugin mechanism and are automatically shared with `arista.cvp.cv_*` modules.

```ini
[development]
cvp_foster  ansible_host= 1.1.1.1 ansible_httpapi_host=1.1.1.1

[development:vars]
# Username to use for connection
ansible_user=cvpadmin
# Password to use for connection
ansible_password=ansible

# Generic parameters that should not been changed
ansible_connection=httpapi
ansible_network_os=eos
ansible_httpapi_port=443
ansible_httpapi_use_ssl=True
ansible_httpapi_validate_certs=False
```

Authentication principles are similar to user login via CV web interface: Tasks execution require your username has access to switches in write mode to deploy new configuration.

## Collect Facts from CloudVision.

Collecting facts from CloudVision is required for modules to build list of actions to execute on CV side to create what you describe in each modules. Module supports inactive devices and 3rd part devices: When `gather_subset: config` is defined, only devices with flag `"streamingStatus": "active"` have their configuration collected into the facts.


Default behavior is to collect list of following information:
- List of devices from CloudVision with their configlets, imgage information, and parent container.
- List of containers with attached configlets, image bundles, and attached devices.
- List of configlets and their content.
- List of all tasks.

```yaml
tasks:
  - name: "Gather CVP facts {{inventory_hostname}}"
      arista.cvp.cv_facts:
  
  - name: "Print out facts from CVP"
      debug:
      msg: "{{ansible_facts}}"
```

This module supports 2 different options:

- __`facts`__: to target only a specific set of facts. This option is a list with at least one of these items: `devices`, `configlets`, `containers`, `tasks`. Default is to collect all.

```yaml
tasks:
  - name: "Gather CVP facts {{inventory_hostname}}"
    arista.cvp.cv_facts:
      facts:
        devices
  - name: "Print out facts from CVP"
    debug:
      msg: "{{ansible_facts}}"
```

- - __`gather_subset`__: Allow user to extract an optional element from CloudVision.
    - `config`: Add device configuration in device facts. If not set, configuration is skipped. (applicable if `devices` is part of __facts__)
    - `tasks_pending`: Collect only facts from pending tasks on CloudVision. (applicable if `tasks` is part of __facts__)
    - `tasks_failed`: Collect only failed tasks information. (applicable if `tasks` is part of __facts__)
    - `tasks_all`: Collect all tasks information from CVP. (applicable if `tasks` is part of __facts__)

```yaml
tasks:
  - name: "Gather CVP facts {{inventory_hostname}}"
    arista.cvp.cv_facts:
      facts:
        configlets
  - name: "Print out facts from CVP"
    debug:
      msg: "{{ansible_facts}}"
```

## Manage devices in CloudVision.

`arista.cvp.cv_device` module manages devices from a Cloudvision stand point. It takes an intended list of devices with their configlets name and image bundle and parent container, then compare against facts from [`arista.cvp.cv_facts`]() and then __attach__, __remove__ elements from/to devices.

To manage devices information, a list of options are required:

- __`devices`__: List of devices to manage.
- __`cvp_facts`__: Current facts collecting from CVP by a previous task
- __`devices_filter`__: Filter to apply intended mode on a set of configlet. If not used, then module only uses ADD mode. device_filter list devices that can be modified or deleted based on configlets entries.
- __`state`__: . Provide an option to delete devices from topology and reset devices to undefined container. Default value is `present` and it is an optional field.
    - `absent`: Reset devices no matter what is its configuration. Devices will reboot in Zero Touch Provisioning mode with initial configuration.
    - `present`: Configure devices following your inputs.
- __`configlet_fitler`__: Allow user to select behaviour to apply on configlets attached to a device:
    - `override`: (default) Configure list provided by user and remove any other configlets attached to device.
    - `merge`: add configlets listed by user to the device and do not touch existing configlets.
    - `delete`: Remove list of configlets from device and let other unchanged.


```yaml
tasks:
  - name: 'Collecting facts from CVP {{inventory_hostname}}.'
    arista.cvp.cv_facts:
    register: cvp_facts

  - name: "Configure devices on {{inventory_hostname}}"
    arista.cvp.cv_device:
      devices: "{{devices_inventory}}"
      cvp_facts: '{{cvp_facts.ansible_facts}}'
      device_filter: ['veos']
      state: present
```

![Devices](data/devices.png)

Strcuture to use for __devices inventory__ is a dictionary like below:

```yaml
vars:
  devices_inventory:
    veos01:
      name: veos01
      configlets:
        - cv_device_test01
        - SYS_TelemetryBuilderV2_172.23.0.2_1
        - veos01-basic-configuration
        - SYS_TelemetryBuilderV2
      parentContainerName: DC1_VEOS
      imageBundle: []
```

If you want to add a configlet to a given device:

```yaml
vars:
  devices_inventory:
    veos01:
      name: veos01
      configlets:
        - my_new_service
      parentContainerName: DC1_VEOS
      imageBundle: []

tasks:
  - name: 'Collecting facts from CVP {{inventory_hostname}}.'
    arista.cvp.cv_facts:
    register: cvp_facts

  - name: "Configure devices on {{inventory_hostname}}"
    arista.cvp.cv_device:
      devices: "{{devices_inventory}}"
      cvp_facts: '{{cvp_facts.ansible_facts}}'
      device_filter: ['veos']
      configlet_filter: merge
      state: present
```

And if you want to remove a configlet from a given device:

```yaml
vars:
  devices_inventory:
    veos01:
      name: veos01
      configlets:
        - my_old_service
      parentContainerName: DC1_VEOS
      imageBundle: []

tasks:
  - name: 'Collecting facts from CVP {{inventory_hostname}}.'
    arista.cvp.cv_facts:
    register: cvp_facts

  - name: "Configure devices on {{inventory_hostname}}"
    arista.cvp.cv_device:
      devices: "{{devices_inventory}}"
      cvp_facts: '{{cvp_facts.ansible_facts}}'
      device_filter: ['veos']
      configlet_filter: delete
      state: present
```


## Manage Configlets in CloudVision.

Static configlets on CV can be created / updated / deleted with one module named `arista.cvp.cv_configlet`. All its activities are based on result of a CV facts result like any other module related to CloudVision.

Options available with this module are:

- __`configlets`__: List of configlets to manage.
- __`cvp_facts`__: Current facts collecting on CVP by a previous task
- __`configlet_filter`__: Filter to apply configlet management. If configured, module will add/update/delete configlets matching entries. If not matching, module will ignore configlet configured on CVP. If option is not set, module will only work in `add` mode
- __`state`__: Provide an option to delete configlets from CloudVision. Default value is `present` and it is an optional field.
    - `present`: Create / update configlets from CV.
    - `absent`: remove configlets from CV.

```yaml
tasks:
  - name: 'Collecting facts from CVP {{inventory_hostname}}.'
    arista.cvp.cv_facts:
    register: cvp_facts

- name: 'Create configlets on CVP {{inventory_hostname}}.'
    arista.cvp.cv_configlet:
      cvp_facts: "{{cvp_facts.ansible_facts}}"
      configlets: "{{configlet_list}}"
      configlet_filter: ["AVD"]
```
![Configlets](data/configlet.png)

Strcuture to use for __configlet management__ is a list like below:

```yaml
vars:
  configlet_list:
    # Content is directly part of the variable.
    Test_Configlet: "alias v99 show version"
    # Content is loaded from a file to variable.
    Test_DYNAMIC_Configlet: "{{ lookup('file', 'templates/configlet_'+inventory_hostname+'.txt') }}"
```

This module does not attend to render templates from `JINJA2` and only load content to CloudVision. If workflow needs to make rendering, then additional tasks shall be created before.

Module output provides diff when configlets are updated. Example below is an output example:

```json
{
    "msg": {
        "changed": true,
        "data": {
            "deleted": [],
            "new": [],
            "tasks": [],
            "updated": [
                {
                    "another_configlet": "success"
                },
                {
                    "common_configlet": "success"
                }
            ]
        },
        "diff": {
            "prepared": "another_configlet:\n
            --- CVP\n
            +++ Ansible\n
            @@ -1 +1 @@\n
            -alias a971 show version+alias b61 show version\n\n
            common_configlet:\n
            --- CVP\n
            +++ Ansible\n
            @@ -1 +1 @@\n-
            alias a971 show version+alias b61 show version"
        },
        "failed": false
    }
}
```

## Manage containers for network provisioning.

Containers topology in network provisioning are managed by a dedicated module named `arista.cvp.cv_container`. It takes an intended topology, compare against facts from [`arista.cvp.cv_facts`]() and then __create__, __delete__ containers before assigning existing configlets and optionaly moving devices to containers.

Options available with this module are:

- __`topology`__: Topology to build on Cloudvision.
- __`cvp_facts`__: Current facts collecting on CVP by a previous task
- __`save_topology`__: Boolean to save and create tasks on CVP.
- __`mode`__: Define how module should work with container topology. Value can be:
    - `merge`: Combine the new container topology with the existing topology.
    - `override`: Discard the entire existing container topology and replace it with the new topology.
    - `delete`: Discard the entire container topology provided in `topology` and keep other existing containers untouched.

```yaml
tasks:
  - name: "Gather CVP facts from {{inventory_hostname}}"
    arista.cvp.cv_facts:
    register: cvp_facts
    tags:
      - always

  - name: "Build Container topology on {{inventory_hostname}}"
    arista.cvp.cv_container:
      topology: '{{containers_provision}}'
      cvp_facts: '{{cvp_facts.ansible_facts}}'
      save_topology: true
      mode: merge
```

![Containers](data/containers.png)

Strcuture to use for __container management__ is a dictionary like below:

```yaml
vars:
  containers_provision:
    Fabric:
      parent_container: Tenant
    Spines:
      parent_container: Fabric
    Leaves:
      parent_container: Fabric
      configlets:
        - alias     # Alias must be created first.
      devices:
      - veos03      # Devices must be registered in CV first.
    MLAG01:
      parent_container: Leaves
      devices:
      - veos01
      - veos02
```

By design, your root container must use __Tenant__ as `parent_container` as CV does not support containers outside of __Tenant__ topolgy.

## Execute tasks on CloudVision

Some of previous modules can generate some tasks on CloudVision platform to apply changes to devices. That is the reason why collection has a module named `cv_tasks` that allows you to execute or cancel pending tasks on CV side.

This module can be use either from `cv_facts` or from any other modules by saving outputs and using it as input for `cv_tasks`

In every module, a structure is available to collect __tasks__ information that can be consumed by the module to run pending tasks. 

This module takes only 3 paramters as input:

- __tasks__: A list of tasks from CloudVision.
- __wait__: (Optional) - Timer to wait CV to inform task execution result.
- __state__: (Optional) - Used to define how to work with pending tasks: `executed` or `canceled`

Below is a short example about how to use it:

```yaml
tasks:
  - name: "Gather CVP facts from {{inventory_hostname}}"
    arista.cvp.cv_facts:
    register: cvp_facts

  - name: "Build Container topology on {{inventory_hostname}}"
    arista.cvp.cv_container:
      topology: '{{containers_provision}}'
      cvp_facts: '{{cvp_facts.ansible_facts}}'
      save_topology: true
    register: CVP_CONTAINERS_RESULT

  - name: Display tasks from cv_container
    debug:
      msg: "{{CVP_CONTAINERS_RESULT.data.tasks}}" 

  - name: 'Execute all pending tasks and wait for completion for 60 seconds'
    arista.cvp.cv_task:
      tasks: "{{ CVP_CONTAINERS_RESULT.data.tasks }}"
      wait: 60
```

In this example, `CVP_CONTAINERS_RESULT` migh have some tasks as displayed by task `msg: "{{CVP_CONTAINERS_RESULT.data.tasks}}" `:

```json
msg:
  - ccId: ''
    completedOnInLongFormat: 1577482714695
    createdBy: cvpadmin
    createdOnInLongFormat: 1577482709664
    currentTaskName: Submit
    currentTaskType: User Task
    data:
      APP_SESSION_ID: ''
      ERROR_IN_CAPTURING_DESIGN_CONFIG: ''
      ERROR_IN_CAPTURING_RUNNING_CONFIG: ''
      INCORRECT_CONFIG_IN_CAPTURING_DESIGN_CONFIG: ''
      INCORRECT_CONFIG_IN_CAPTURING_DESIGN_CONFIG_OUTPUT_INDEX: ''
      IS_ADD_OR_MOVE_FLOW: true
      IS_AUTO_GENERATED_IN_CVP: false
      IS_CONFIG_PUSH_NEEDED: 'yes'
      NETELEMENT_ID: 0c:0f:2e:85:a5:b9
      VIEW: CONFIG
      WORKFLOW_ACTION: Configlet Push
      ZERO_TOUCH_REPLACEMENT: ''
      ccExecutingNode: ''
      ccId: ''
      commandUsedInMgmtIpVal: ''
      config: []
      configExistInCVP: false
      configSnapshots: []
      configletList: []
      currentparentContainerId: container_22_1226280678034
      designedConfig: ''
      designedConfigOutputIndex: ''
      extensionsRequireReboot: []
      ignoreConfigletList: []
      image: ''
      imageBundleId: ''
      imageId: []
      imageIdList: []
      imageToBePushedToDevice: ''
      isDCAEnabled: false
      isRollbackFromSnapshotFlow: false
      isRollbackTask: false
      newparentContainerId: container_74_2849237290251
      noOfRe-Tries: 0
      preRollbackImage: ''
      presentImageInDevice: ''
      runningConfig: ''
      sessionUsedInMgmtIpVal: ''
      targetIpAddress: ''
      user: ''
    description: 'Configlet Assign from Container Move: veos-1'
    dualSupervisor: false
    executedBy: ''
    executedOnInLongFormat: 0
    name: ''
    netElementId: 0c:0f:2e:85:a5:b9
    newParentContainerId: container_74_2849237290251
    newParentContainerName: IPFabric
    note: ''
    taskStatus: ACTIVE
    taskStatusBeforeCancel: ''
    templateId: ztp
    workFlowDetailsId: ''
    workOrderDetails:
      ipAddress: 10.255.0.31
      netElementHostName: veos-1
      netElementId: 0c:0f:2e:85:a5:b9
      serialNumber: F1228A4F3E29A8F41D01143D3C2A7320
      workOrderDetailsId: ''
      workOrderId: ''
    workOrderId: '15'
    workOrderState: ACTIVE
    workOrderUserDefinedStatus: Pending
[...]
```
