# Technical Documentation: ansible_manager.py

---

## Overview

This module `ansible_manager.py` is a central component of the ANT (Automated NFT Testing) project.  
It defines a management interface for Ansible and facilitates interaction with the Ansible automation tool for executing playbooks.

The module provides functionality to:
- Generate dynamic Ansible inventories from a given network and test configuration.
- Parse and resolve destination targets.
- Execute specified playbooks using Ansible Runner.
- Collect and return structured output from Ansible executions.

This allows a reproducible and automated test setup for network/firewall configurations across multiple virtual machines.

---

## Modulstructure

### class `AnsibleManager`

**Purpose**:  
Provides an interface for generating inventories and executing Ansible playbooks based on the ANT test configurations.

---

#### `__init__(self, conf_path: str)`

Initializes the `AnsibleManager` with protocol configurations loaded from a YAML file.

- **Parameters:**
  - `conf_path` (str): Path to the YAML file containing protocol-specific configurations.

---

#### `create_inventory(self, path: str, netconfig: NetworkConfiguration, testconfig: TestcaseConfiguration)`

Creates a standard Ansible inventory file for running protocol-based test cases.

- **Parameters:**
  - `path` (str): File path to save the generated inventory.
  - `netconfig` (NetworkConfiguration): Network layout and machine definitions.
  - `testconfig` (TestcaseConfiguration): Definitions of test cases (source, destination, protocol).

---

#### `parse_dest(self, destination, netconfig: NetworkConfiguration) -> list`

Parses a destination value to resolve it to one or more IP addresses.

- **Parameters:**
  - `destination` (str): Can be a hostname, network name, IP address, or subnet.
  - `netconfig` (NetworkConfiguration): Used to look up valid machines and networks.

- **Returns:**
  - `list[str]`: A list of resolved IP addresses (as strings).

- **Raises:**
  - `ValueError`: If the destination cannot be resolved.

---

#### `create_nft_inventory(self, path: str, netconfig: NetworkConfiguration)`

Generates an Ansible inventory used for setting up nftables configurations on machines.

- **Parameters:**
  - `path` (str): File path to save the nft inventory.
  - `netconfig` (NetworkConfiguration): Definitions of the machines and their firewall rule files.

---

#### `execute_playbook(self, playbook)`

Runs an Ansible playbook using Ansible Runner and captures the result output.

- **Parameters:**
  - `playbook` (str): Name of the playbook file to be executed.

- **Returns:**
  - `dict`: A dictionary containing structured results for each executed host and task. Includes:
    - `stdout_lines`, `stderr_lines`, `rc`, `msg`, `cmd`, `start`, `end`, `delta`, `unreachable`.

---

#### `run(self, verb=1) -> dict`

Executes all playbooks defined in the protocol configuration.

- **Parameters:**
  - `verb` (int): Verbosity level (default: 1). If ≥1, prints status info.

- **Returns:**
  - `dict`: Aggregated result dictionary from all playbook runs.

---

## Validation and Error-Handling

- **IP Address Validation**: All destination values are validated using Python's `ipaddress` module. This ensures correct formatting of IP addresses and subnets.
- **Destination Resolution**: Fails explicitly with `ValueError` if the target cannot be matched to a machine or network.
- **Execution Feedback**: Ansible output is parsed event-by-event to provide comprehensive feedback including command results and file transfer summaries.
- **Cleanup**: After execution, temporary artifacts from Ansible Runner are deleted to maintain cleanliness.

---

## Dependencies

- **PyYAML**: Used to load YAML configuration files for test and protocol definitions.
- **ipaddress**: Used for IP and subnet validation and resolution.
- **ansible_runner**: Runs Ansible playbooks in a controlled Python context.
- **shutil**: Used for file system cleanup (temporary directories).
- **os**: File path resolution for nftable rule file locations.
