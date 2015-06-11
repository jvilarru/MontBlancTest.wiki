
Puppet is a configuration management solution that allows one to define the state of a IT infrastructure, and then automatically enforces this desired state.

In the Mont-Blanc project it is being used to deploy the project's software stack across all the different plattforms available to the project.

Puppet uses a set of configuration files called modules and manifests, in these files it is specified the desired state of the IT infrastructure one wants to manage, in this repository one can find the modules and manifests used in the Mont-Blanc project to manage all the different ARM mini-clusters and also the Mont-Blanc prototype, with this files puppet installs and manages all the required software so that each machine where it is used becomes a fully functional HPC node.

Manifests are standard text files that contain puppet code, the core of this language resides on declaring resources, a resource is a desired state of a part of your IT infrastructure, like for example, having the user john, the file /tmp/foo with specific permisions, a package installed, etc etc, anything that is not a resource declaration is just exists to add flexibility and convenience to the way resources are declared. Puppet has a lot of predefined resources but one can extend the ones available with modules.

Modules are self-contained bundles of puppet code and data, one can use pre-built ones from Puppet Forge or create their own ones, further in this document it is explained each of the modules within this repository and the use of it within the Mont-Blanc project.

It is very important to take into account that puppet is a declarative language, so we need to bare in mind that we are specifying a final state in the machine not the way to reach that final state, we just need to explain to puppet how we want the machine to be and it takes care to make it happen. It is nearly the opposite of a procedural language as it is bash script or C.
Modules
=======

* admin_tools
* applications
* apt
* atlas
* boost
* build_source
* environment_modules
* extrae
* fftw
* gnu_compiler
* hadoop
* hdf5
* lapack
* lustre
* mali
* mpich
* nfs
* ntp
* ompss
* opengl
* openmpi
* openstack
* papi
* puppet
* slurm_client
* stdlib
* sudo



