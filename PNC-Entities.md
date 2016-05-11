This page will serve as a reference for the returns of PNC-CLI calls. This will allow users to utilize pnc-cli's functionality more easily in their own projects.

#List of Entities#
- BuildConfiguration
- BuildConfigurationSet
- BuildEnvironment
- BuildRecord
- License
- Product 
  - Product Version
    - Product Milestone
    - Product Release
- Project

###BuildConfiguration###
A BuildConfiguration contains all of the information required to build a specific version of a Project's source code. 
#####Fields#####
- id: Internal identifier. Unique.
- name: String name for the Configuration. Unique amongst Build Configurations.
- description: String description of the Build Configuration.
- build_script: String. Denotes the commands need to be executed for the build.
- scm_repo_url: String. Location of the source code.
- scm_revision: String. Tag / Branch / SHA of the code to build.
- scm_mirror_url:
- scm_mirror_revision:
- creation_time: Date. Time of Configuration creation.
- last_modification_time: Date. Time of last change to Configuration.
- repositories:
- project_id: Int. Internal identifier of Project that the Configuration is associated with.
- product_version_id: Int. Internal identifier of specific Product Version the Configuration is associated with
- environment_id: Int. Internal identifier of the BuildEnvironment the build should be performed on.
- build_status: Enum. Status of last build attempt.
- dependency_config_ids: List[Int]. List of other BuildConfigurations which are dependencies of this Configuration.

#####Usage example#####
Print all BuildConfigurations IDs:
```python
>>> from pnc_cli import buildconfigurations
>>> for x in buildconfigurations.list_build_configurations(): print x.id
... 
1
2
3
4
5
```

###BuildConfigurationSet###

###BuildEnvironment###

###BuildRecord###

###License###

###Product###

####Product Version####

#####Product Milestone#####

#####Product Release#####

###Project###
