There are four Openshift projects currently. The backup and restore become important. Backup the projects periodically will help the team to restore the projects in case of the platform lose the projects under critical situation.

# TFRS OpenShift projects backup
## Backup
The backup scripts and projects configuration are stored in tfrs GirHub repo under tfrs/openshift/template folder.
### Backup Scripts
For each project, the backup includes build config, deployment config, services, routes, pipelines, image streams, rolebindings, service accounts, pvcs and configmaps.
* tools/export-mem-tfrs-tools.cmd exports tools project to yaml files
* tools/export-mem-tfrs-dev.cmd exports dev project to yaml files
* tools/export-mem-tfrs-test.cmd exports test project to yaml files
* tools/export-mem-tfrs-prod.cmd exports prod project to yaml files
The scripts should run periodically and the output yaml files need to be pushed to GitHub.
### Backup Content
Example of backup files under dev folder:
* mem-tfrs-dev-project.yaml includes project configuration
* mem-tfrs-dev-rolebindings.yaml includes role bindings
* mem-tfrs-dev-serviceaccount.yaml includes service accounts
* mem-tfrs-dev-pvc.yaml include pvcs
* mem-tfrs-dev-configmap.yaml include configmaps
* mem-tfrs-dev-template.yaml includes configmap,rolebinding,pvc,bc,dc,service and route in template.
## Restore

## Referenced Material
https://docs.openshift.com/container-platform/3.6/admin_guide/backup_restore.html#project-backup
## Future enhancement 




