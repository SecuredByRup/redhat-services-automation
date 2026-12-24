# Lab 2: Creating and Managing Ansible Inventories

<p align="left">
  <img src="https://img.shields.io/badge/Ansible-EE0000?style=for-the-badge&logo=ansible&logoColor=white" alt="Ansible">
  <img src="https://img.shields.io/badge/CentOS_Stream-26252D?style=for-the-badge&logo=centos&logoColor=white" alt="CentOS Stream">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Amazon_AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white" alt="Amazon AWS">
  <img src="https://img.shields.io/badge/Amazon_EC2-FF9900?style=for-the-badge&logo=amazonec2&logoColor=white" alt="Amazon EC2">
  <img src="https://img.shields.io/badge/YAML-CB171E?style=for-the-badge&logo=yaml&logoColor=white" alt="YAML">
  <img src="https://img.shields.io/badge/GNU_Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white" alt="GNU Bash">
</p>

## Overview

This lab explores the design, configuration, and validation of static, dynamic, and hybrid inventory structures in Ansible. It covers advanced INI and YAML inventory formats, custom dynamic AWS EC2 Python scripting with mock fallback mechanisms, built-in cloud inventory plugins, automated validation playbooks, debugging scripts, and large-scale performance benchmarking.

## Environment Specifications

* **Operating System:** CentOS Stream 9

* **Automation Engine:** Ansible Core 2.14.18

* **Runtime Language:** Python 3.9 with `boto3` and `botocore` libraries

* **Cloud Integration:** `amazon.aws:12.1.0` collection

## Lab Architecture & Tasks

### Task 1: Static Inventories (INI & YAML)

* Created standard INI inventories (`basic_inventory.ini`) and production-grade hierarchical INI files (`production_inventory.ini`) featuring grouped infrastructure (webservers, databases, loadbalancers, monitoring).

* Configured equivalent multi-tier hierarchical structures in YAML format (`inventory.yml`).

### Task 2: Dynamic & Hybrid Inventories

* **Custom Python Script (`aws_ec2_inventory.py`):** Developed a dynamic inventory script adhering to Ansible's `--list` and `--host` protocol, enhanced with robust mock data fallback logic to ensure seamless offline training and testing.

* **Built-in Cloud Plugin (`aws_ec2.aws_ec2.yml`):** Configured the native `amazon.aws.aws_ec2` inventory plugin utilizing region filtering, keyed tag groups, and host variable composition.

* **Hybrid Layout (`inventories/production/static_hosts.ini`):** Structured directory-based hybrid sources merging local on-premises nodes with cloud metadata.

### Task 3: Testing, Validation & Performance

* Executed ad-hoc connectivity commands (`ansible all -m ping`) and system fact-gathering routines (`setup`).

* **Validation Playbook (`validate_inventory.yml`):** Programmed automated assertions verifying host variables, group memberships, and SSH/local transport reachability.

* **Debugging Automation (`debug_inventory.sh`):** Built a shell-based audit tool to inspect inventory graphs, host variables, and connectivity.

* **Performance Benchmarking (`generate_large_inventory.py`):** Generated large-scale inventories (500+ nodes) and benchmarked parsing efficiency across formats using the `time` utility.

## Visual Documentation & Execution Screenshots

### 1. Production Inventory YAML & Graph Structure

![Production Inventory YAML and Graph](images/01-production-inventory-yaml-and-graph.png)

*Execution of `ansible-inventory -i production_inventory.ini --list --yaml` and `--graph` displaying clean hierarchical parent-child group mappings.*

### 2. Custom Dynamic AWS EC2 Script Output

![AWS Dynamic Inventory Script Output Part 1](images/02-aws-dynamic-inventory-script-output-part1.png)
![AWS Dynamic Inventory Script Output Part 2](images/03-aws-dynamic-inventory-script-output-part2.png)

*Successful execution and JSON output generation of the custom dynamic AWS EC2 inventory script with mock fallback data.*

### 3. Hybrid Static Inventory Parsing

![Hybrid Inventory Static Hosts Parsing](images/04-hybrid-inventory-static-hosts-parsing.png)

*Verifying directory contents and parsing the hybrid static inventory source file `inventories/production/static_hosts.ini`.*

### 4. Validation Playbook Execution & Results

![Validation Playbook Execution Part 1](images/05-validation-playbook-execution-part1.png)
![Validation Playbook Recap and Debug Script](images/06-validation-playbook-recap-and-debug-script.png)

*Running `validate_inventory.yml` across local target nodes, displaying successful play recaps and initiating the custom `./debug_inventory.sh` auditing script.*

### 5. Debug Script & Large-Scale Benchmarking

![Debug Script Connectivity and Performance Benchmark](images/07-debug-script-connectivity-and-performance-benchmark.png)

*Completion of the inventory debug connectivity report followed by performance benchmarking (`time`) parsing a 500-node generated large inventory file (`large_inventory.ini`).*

## Conclusion

This lab successfully demonstrated how to architect scalable, flexible inventory systems in Ansible. By combining static INI/YAML configurations, custom and native dynamic cloud inventory sources, automated validation playbooks, and performance benchmarking tools, this project establishes a robust foundation for managing complex, multi-tier enterprise environments.
