> page owner: [[TFRS DevOps Specialist]]  
  
There are four Openshift projects currently. The backup and restore become important. Backup the projects periodically will help the team to restore the projects in case of the platform lose the projects under critical situation.

# TFRS OpenShift projects backup and restore
## Backup
The backup scripts and projects configuration are stored in TFRS GitHub repo under tfrs/openshift/template folder.
### Backup Scripts
For each project, the backup includes build config, deployment config, services, routes, pipelines, image streams, rolebindings, service accounts, pvcs and configmaps. The backup scripts are listed as below:
* tools/export-mem-tfrs-tools.cmd exports tools project to yaml files
* tools/export-mem-tfrs-dev.cmd exports dev project to yaml files
* tools/export-mem-tfrs-test.cmd exports test project to yaml files
* tools/export-mem-tfrs-prod.cmd exports prod project to yaml files

### Backup Content
Example of backup files for dev project:
* mem-tfrs-dev-project.yaml includes project configuration
* mem-tfrs-dev-rolebindings.yaml includes role bindings
* mem-tfrs-dev-serviceaccount.yaml includes service accounts
* mem-tfrs-dev-pvc.yaml include persistent volume claims
* mem-tfrs-dev-configmap.yaml include configmaps
* mem-tfrs-dev-template.yaml includes configmap,rolebinding,pvc,bc,dc,service and route in template. 
## Restore
Commands of restore dev project from backup yaml files
* oc new-project mem-tfrs-dev
* oc create -f mem-tfrs-dev-project.yaml
* oc create -f mem-tfrs-dev-rolebindings.yaml
* oc create -f mem-tfrs-dev-serviceaccount.yaml
* oc create -f mem-tfrs-dev-pvc.yaml
* oc create -f mem-tfrs-dev-configmap.yaml  

Note: The secrets are not backed up as they are not supposed to be GitHub.
# Future enhancement 
* Create Jenkins job to backup the projects and push into GitHub Repo periodically and automatically.
* Create application data backup and restore process and exercise in a Sandbox project.
* Create restore process for restoring the projects from template backups.
* Exported Secrets into password safe file. They need to be stored at a shared/secure location.
# Referenced Material
https://docs.openshift.com/container-platform/3.6/admin_guide/backup_restore.html#project-backup




