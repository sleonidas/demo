# Ansible Playbook for vSphere VM Deployment

This repository contains an Ansible playbook to deploy a virtual machine in a vSphere environment.

## Prerequisites

Before running this playbook, you need to have Ansible installed on your system. You also need to install the `community.vmware` collection, which provides the necessary modules to interact with vSphere.

You can install the collection using the following command:
```bash
ansible-galaxy collection install community.vmware
```

## Usage

1.  **Configure the playbook variables:**

    Open the `deploy_vm.yml` file and replace the placeholder values with your vSphere environment details:

    ```yaml
    vars:
      vcenter_hostname: "your_vcenter_hostname"
      vcenter_username: "your_vcenter_username"
      vcenter_password: "your_vcenter_password"
      datacenter_name: "your_datacenter"
      cluster_name: "your_cluster"
      vm_name: "test-vm"
      vm_template: "your_vm_template"
      vm_memory_mb: 2048
      vm_num_cpus: 2
      vm_disk_size_gb: 50
    ```

2.  **Run the playbook:**

    Execute the following command in your terminal:

    ```bash
    ansible-playbook -i hosts deploy_vm.yml
    ```

    The playbook will connect to your vCenter server and deploy a new virtual machine based on the specified template and hardware configuration.

## Files

*   `deploy_vm.yml`: The main Ansible playbook for deploying the VM.
*   `hosts`: The Ansible inventory file, configured to run the playbook on `localhost`.
*   `README.md`: This file.