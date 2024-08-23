### Automated Oracle RAC deployment toolkit with Ansible 

This repository contains Ansible roles and playbooks for building Oracle RAC cluster and create RAC database. The base version is built for Oracle 19c deployment but it can be easily extended for any other vision with small revision. The automated Oracle RAC deployment consists of folowing ansible roles:
	
        linux_config - kernal configuration, required packages, resources limit etc.
        oracle_config - with following functions:
        	storage_config - Setup Oracle binary lun, multipath config, udev rules etc.
        	grid_install - Install 19c grid infrastructure, patched to 19.8
        	db_install - Install 19c database EE software only, patched to 19.8
        	create_database - Create 19c CDB and create three PDBs in each container DB
        	postinst_config - Configure oracle user environment

Each role includes the required tasks that deliver the Oracle RAC installation and configuration tasks as indicated above. These roles are developed to meet the best practices as known for Oracle RAC deployment. It is built with available Ansible modules at time for implementing Oracle 19c RAC database on Linux platform.

### Limitation:

The automation toolkit is built with NetApp ONTAP platform as database storage for various use cases or Oracle database solutions as presented in https://docs.netapp.com/us-en/netapp-solutions/databases/index.html[NetApp Enterprise Database Solutions^], which may be expanded from time to time.

        Use cases: 
        	Oracle on VMware vVols
        Operating System: 
        	RHEL 7/8 
            OL 7/8 
        Storage System: 
        	ONTAP 9.X
        Storage Protocol: 
        	NFS
            iSCSI
            FC
        Oracle Version: 
        	19c grid, 19.18RU, 
            19c EE database 19.18RU
        Oracle Storage: 
        	Binary:	/u01, XFS file system 
            Data: ASM, +DATA 
            Redo: ASM, +RECO
            Crs/Vote: ASM, +CRS

It should be pointed out that although Ansible is idempotent, due to scarcity of available Oracle database deployment modules, few of Oracle installation and configuration functions are built on Ansible Command module, which are not idempotent.

### Prerequisites

Review the linked NetApp solutions documentation for the exact prerequisites for each specific solution. 

### Getting Started

To run the automation toolkit, you need to setup an Ansible controller with Git and Ansible installed. Review https://docs.netapp.com/us-en/netapp-solutions/automation/getting-started.html[Getting Started with NetApp solution automation^] for detail. Then, clone a copy of the toolkit. 


  ```
       git clone https://bitbucket.ngage.netapp.com/scm/ns-bb/na_oracle_deploy_rac.git

  ```
 
###  Download Oracle installation files 
The automation expect that following installation files are avaiable at /home/admin/Downloads directory. At the run time, these files will be copied to target RAC node for installation. These files are ready available from Oracle support site. 

 * LINUX.X64_193000_grid_home.zip
 * LINUX.X64_193000_db_home.zip
 * p34762026_190000_Linux-x86-64.zip
 * p34765931_190000_Linux-x86-64.zip
 * p6880880_190000_Linux-x86-64.zip
 
###  Setting up parameter files 

There are three user defined parameter files that needs user input before playbook execution as listed below:

 * hosts - define target Oracler server hosts 
 * host_vars/servername1.yml, servername2.yml ... - define parameters that apply to local Oracle DB server only
 * vars/vars.yml - define any global parameters that apply to all Oracle DB servers

An example configuration for hosts file:

  ```
   #Oracle hosts
   [oracle]
   ora01 ansible_host=10.61.180.21 ansible_ssh_private_key_file=ora01.pem
   ora02 ansible_host=10.61.180.22 ansible_ssh_private_key_file=ora02.pem

  ```    

An example configuration for servername.yml file such as ora01.yml:

  ```
   # Binary lun
   ora_bin: /dev/sdb

   # Host DB configuration
   ins_sid: "{{ oracle_sid }}1"
   asm_sid: +ASM1
   
  ```

An example configuration for vars/vars.yml file:

  ```
   ###########################################
   ### ONTAP env specific config variables ###
   ###########################################

   # ONTAP storage platform: on-prem, vmware-vvols
   ontap_platform: vmware-vvols

   # Prerequisite to create five vVolss in VMware vCenter
   # VCF_ORA_BINS - Oracle binary
   # VCF_ORA_CRS  - Oracle cluster registry and vote
   # VCF_ORA_DAT1 - Oracle data on node1
   # VCF_ORA_DAT2 - Oracle data on node2
   # VCF_ORA_LOGS - Oracle logs on node1 or node2

   # Oracle disks are added to VM from vVols: 1 binary disk, 3 CRS disks, 4 data disks, and 2 log disks.


   ######################################################################
   ### Linux env specific config variables                            ###
   ######################################################################

   redhat_sub_username: acao@netapp.com
   redhat_sub_password: "NetApp!234"

   # Networking configuration
   cluster_pub_ip:
     - {ip: 10.61.180.21, hostname: ora01}
     - {ip: 10.61.180.22, hostname: ora02}

   cluster_pri_ip:
     - {ip: 172.21.166.22, hostname: ora01-pri}
     - {ip: 172.21.166.24, hostname: ora02-pri}

   cluster_vip_ip:
     - {ip: 10.61.180.93, hostname: ora01-vip}
     - {ip: 10.61.180.94, hostname: ora02-vip}

   cluster_scan_name: ntap-scan
   cluster_scan_ip:
     - {ip: 10.61.180.90, hostname: ntap-scan}
     - {ip: 10.61.180.91, hostname: ntap-scan}
     - {ip: 10.61.180.92, hostname: ntap-scan}


   #####################################################################
   ### DB env specific install and config variables                  ###
   #####################################################################

   # Shared Oracle RAC storage
   ora_crs:
     - { device: /dev/sdc, name: ora_crs_01 }
     - { device: /dev/sdd, name: ora_crs_02 }
     - { device: /dev/sde, name: ora_crs_03 }

   ora_data:
     - { device: /dev/sdf, name: ora_data_01 }
     - { device: /dev/sdg, name: ora_data_02 }
     - { device: /dev/sdh, name: ora_data_03 }
     - { device: /dev/sdi, name: ora_data_04 }

   ora_logs:
     - { device: /dev/sdj, name: ora_logs_01 }
     - { device: /dev/sdk, name: ora_logs_02 }

   # Oracle RAC configuration
   oracle_sid: NTAP
   cluster_name: ntap-rac
   cluster_nodes: ora01,ora02
   cluster_domain: solutions.netapp.com
   grid_cluster_nodes: ora01:ora01-vip:HUB,ora02:ora02-vip:HUB
   network_interface_list: ens33:10.61.180.0:1,ens34:172.21.166.0:5
   memory_limit: 10240

   # Set initial password for all required Oracle passwords. Change them after installation.
   initial_pwd_all: "NetApp!23"

    
  ```


### Executing the playbooks

Once you are done with filling in all user defined parameters , use following command to kick off the playbooks. Playbook is executed under a user id admin at Ansible control VM and passwordless authentication to RAC nodes should have been configured during controller VM setup.

  ```
   ansible-playbook -i hosts 1-ansible_requirements.yml // Ansible controller setup // 

  ```
and 

  ```
   ansible-playbook -i hosts 2-linux_config.yml -u admin -e @vars/vars.yml // Linux kernal configuration //

  ```
and
 
  ```
   ansible-playbook -i hosts 4-oracle_config.yml -u admin -e @vars/vars.yml  // Oracle RAC installation and configuration //

  ``` 
or

  ```
   ansible-playbook -i hosts 0-all_playbook.yml -u admin -e @vars/vars.yml // Execute all playbooks above in a single execution //

  ```

Execution with -t xxx option following the main yml file above only execute a particular role or tasks as identified by the tag id in the playbook. 

Note: A full installation run will build Oracle 19c grid infrastructure and install a CDB instance that hosts three pluggable databases (PDBs). 

### Authors

 * Allen Cao (allen.cao@netapp.com)
 
### License

Read LICENSE.TXT

### Additional information
