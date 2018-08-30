## Introduction
The high costs and inadequate utilization of the existing computer resources constitute the main motivation for the present solution. This problem is solved by application (scripts) for automated and improved Utilization of existing computer resources.

## Design
Next figure shows the functioning of the system at the system level. System generalization is needed to allow for a wide application of the model, independently of the virtualization platform and programming language.

![](https://i.imgur.com/NrAwgmo.png)

Previous figure shows a single physical server with a virtualization platform (the same principle applies to multiple servers) including an agent as an important component of the new model. The new model consists of two types of agents:
1. **HOST agents** (vmmanager.sh) – located on physical servers; their main task is to check and allocate computer resources across the entire physical server;
2. **VM agents** (vminfo.sh) – located on virtual servers; their main task is sending reports on the state of their own computer resources.

One of the motives for this research is the inefficient use of computing resources in Web servers. Consequently, they were selected as a concrete case for the application and validation of the new model. Next figure contains a graphical representation of the entire solution or model that should be applicable to n Web servers or n Web clusters. The model was designed in a way that supports the existing requirements and Web Farm architecture. In other words, it is possible to scale all system components if necessary.

![](https://image.ibb.co/hRf2md/primjer_na_N_farmi_ENG.png)

As can be seen from previous figure, each one of the physical servers has a new model component called the HOST agent, whose main task is to verify and allocate computer resources to the entire physical server. To do this, it continually checks the other component of the model called the VM agent. It is located on all virtual servers and its task is to send reports about the status of its own computer resources.

## Implementation
This solution has been tested and validated on this environment:
* Operating System CentOS 6.7 (Linux) and KVM virtualization platform (Foreman Version 1.9.1 with Libvirt (virsh) 0.10.2)
* Server Daemon: xinetd Version 2.3.14 (for fetching resource status from VM)

Note: Solution is tested on Linux operating system. In order to be able to reduce and add CPU and memory on Linux kernel needs to be above 2.6 version.

As already previously mentioned the process of validation is executed on the KVM virtualization platform and servers with Linux (CentOS) operating system. The application consists of two scripts (Host and VM). Host script is located on physical servers and VM script on virtual servers. Cron service is part of the CentOS operating system and it is used to scheduled tasks (in this case Host script). Main script contains two main steps and they are Initialization and Resources reallocation. In fist step script checks how much resource are assigned to virtual servers and how much resource is available on physical server itself. After this script is checking the main configuration (vm_config. csv) from which it reads a list of all the servers and their corresponding parameters (thresholds, limits, etc.). Second step is made of six sub-steps and they are:
1. checking resources on the virtual server,
1. calculating free resources on the virtual server
1. comparison of the obtained results with the initial configuration and deciding whether resources will be subtracted or added,
1. verification of physical server resources,
1. adding or subtracting of resources and
1. verifying whether the virtual server is working.

During this process the Host script collets information about state of the virtual server resource which are checked by VM scirpt on each virtual server. Communication between the Host and VM scripts is done using the Server Daemon (xinetd) which is providing information to the Host script over the HTTP port.

Source code and config are available on: https://github.com/dialagic/vmmanager