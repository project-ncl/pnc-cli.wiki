This page contains a description of all pnc-cli modules that can be imported and used in external scripts.

#Modules#
- [[buildconfigurations|buildconfigurations]]
- [[buildconfigurationsets|buildconfigurationsets]]
- [[buildrecords|buildrecords]]
- [[environments|environments]]
- [[licenses|licenses]]
- [[products|products]]
- [[productmilestones|productmilestones]]
- [[productreleases|productreleases]]
- [[productversions|productversions]]
- [[projects|projects]]
- [[runningbuilds|runningbuilds]]

###buildconfigurations###
Module containing all functionality that is detailed in the [[Build Configuration Commands]] page.

###Functions###
- [[add_product_version_to_build_configuration|add_product_version_to_build_configuration]]
- [[build|build]]
- [[create_build_configuration|create_build_configuration]]
- [[delete_build_configuration|delete_build_configuration]]
- [[get_build_configuration|get_build_configuration]]
- [[get_revision_of_build_configuration|get_revision_of_build_configuration]]
- [[list_build_configurations|list_build_configurations]]
- [[list_build_configurations_for_product|list_build_configurations_for_product]]
- [[list_build_configurations_for_product_version|list_build_configurations_for_product_version]]
- [[list_build_configurations_for_project|list_build_configurations_for_project]]
- [[list_dependencies|list_dependencies]]
- [[list_revisions_of_build_configuration|list_revisions_of_build_configuration]]
- [[list_product_versions_for_build_configuration|list_product_versions_for_build_configuration]]
- [[remove_product_version_from_build_configuration|remove_product_version_from_build_configuration]]
- [[update_build_configuration|Scripting Reference#update_build_configuration]]

#####add_product_version_to_build_configuration#####
Associate an existing Product Version with a Build Configuration specified by either ID or name. Will overwrite any currently associated Product Version
#####Example#####
```python
>>> from pnc_cli import buildconfigurations
>>> buildconfigurations.get_build_configuration(id=1)
{'archived': False,
 'build_script': 'mvn clean deploy -DskipTests=true',
 'build_status': 'NONE',
 'creation_time': '2016-05-11',
 'dependency_ids': [],
 'description': 'test description',
 'environment': {'attributes': {u'JDK': '1.7.0', u'OS': 'Linux'},
                 'build_type': 'JAVA',
                 'description': 'Basic Java and Maven Environment',
                 'id': 1,
                 'image_id': '12345678',
                 'image_repository_url': None,
                 'name': 'Demo Environment 1',
                 'system_image_repository_url': None},
 'id': 1,
 'internal_scm': None,
 'internal_scm_revison': None,
 'last_modification_time': '2016-05-11',
 'name': 'pnc-1.0.0.DR1',
 'product_version_id': 1,
 'project': {'configuration_ids': [1],
             'description': 'Example Project for Newcastle Demo',
             'id': 1,
             'issue_tracker_url': None,
             'license_id': None,
             'name': 'Project Newcastle Demo Project 1',
             'project_url': 'https://github.com/project-ncl/pnc'},
 'repositories': None,
 'scm_mirror_repo_url': None,
 'scm_mirror_revision': None,
 'scm_repo_url': 'https://github.com/project-ncl/pnc.git',
 'scm_revision': '*/v0.2'}
>>> buildconfigurations.add_product_version_to_build_configuration(id=1, product_version_id=2)
>>> buildconfigurations.get_build_configuration(id=1)
{'archived': False,
 'build_script': 'mvn clean deploy -DskipTests=true',
 'build_status': 'NONE',
 'creation_time': '2016-05-11',
 'dependency_ids': [],
 'description': 'test description',
 'environment': {'attributes': {u'JDK': '1.7.0', u'OS': 'Linux'},
                 'build_type': 'JAVA',
                 'description': 'Basic Java and Maven Environment',
                 'id': 1,
                 'image_id': '12345678',
                 'image_repository_url': None,
                 'name': 'Demo Environment 1',
                 'system_image_repository_url': None},
 'id': 1,
 'internal_scm': None,
 'internal_scm_revison': None,
 'last_modification_time': '2016-05-12',
 'name': 'pnc-1.0.0.DR1',
 'product_version_id': 2,
 'project': {'configuration_ids': [1],
             'description': 'Example Project for Newcastle Demo',
             'id': 1,
             'issue_tracker_url': None,
             'license_id': None,
             'name': 'Project Newcastle Demo Project 1',
             'project_url': 'https://github.com/project-ncl/pnc'},
 'repositories': None,
 'scm_mirror_repo_url': None,
 'scm_mirror_revision': None,
 'scm_repo_url': 'https://github.com/project-ncl/pnc.git',
 'scm_revision': '*/v0.2'}
```