
Puppet is a configuration management solution that allows one to define the state of any IT infrastructure, and then automatically enforces this desired state,it uses a set of configuration files called modules and manifests, in these files it is specified the desired state of the IT infrastructure one wants to manage, in this repository one can find the modules and manifests used in the Mont-Blanc project to manage all the different ARM mini-clusters and also the Mont-Blanc prototype, with this files puppet installs and manages the project's software stack so that each machine where it is used becomes a fully functional HPC node.

It is very important to take into account that puppet is a declarative language, so we need to bare in mind that we are specifying a final state in the machine not the way to reach that final state, we just need to explain to puppet how we want the machine to be and it takes care to make it happen. It is nearly the opposite of a procedural language as it is bash script or C.

Manifests are standard text files that contain puppet code, the core of this language resides on declaring resources, a resource is a desired state of a part of your IT infrastructure, like for example, having the user john, the file /tmp/foo with specific permisions, a package installed, etc etc, anything that is not a resource declaration is just exists to add flexibility and convenience to the way resources are declared. Puppet has a lot of predefined resources but one can extend the ones available with modules.

Modules are self-contained bundles of puppet code and data, one can use pre-built ones from Puppet Forge or create their own ones, further in this document it is explained each of the modules within this repository and the use of it within the Mont-Blanc project.

Modules
=======

* **admin_tools**: This module is used to have all the tools needed by the administrators of the machine, it has a defined sub-module that is used to grant administrative power to a user
* **applications**: This module adds all the applications at once with the default configuration
* **apt**: This modules ensures that apt-get update is executed when needed
* **atlas**: Used to install ATLAS library
* **boost**: Install boost library
* **build_source**: MMMmmmmmm very long, maybe later, or maybe it will have its own section
* **environment_modules**: MMMMM maybe its own setion too
* **extrae**: Used to install extrae tool
* **fftw**: It install fftw single and double precision libraries
* **gnu_compiler**: It compiles the compiler, isn't it awesome?
* **hdf5**: Used to install hdf5 library
* **lapack**: Used to install the lapack library
* **lustre**: used to define any lustre mount points needed
* **mali**: Used to get the mali to work
* **mpich**: Used to install the mpich library
* **nfs**: Used to define the nfs mount points as well as installing the needed packages to do so
* **ntp**: This module is used to have a ntp daemon in order to have the correct time in the nodes
* **ompss**: This module is used to install ompss 
* **opengl**: This module install opengl libraries and headers
* **openmpi**: This module install openmpi libraries and runtime
* **papi**: Installs papi software
* **puppet**: Ensures that puppet stays correctly install and upgraded as well as defining it to run regularly
* **slurm_client**: It installs the slurm client
* **stdlib**: standard library of puppet




