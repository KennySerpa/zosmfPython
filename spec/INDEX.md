# z/OSMF REST service index

Captured from `GET /zosmf/api/docs` on 2026-11-28.
The captured document's info.version is "1.0.0". That field is not a z/OSMF product version. The product release was not in the captured document. GET /zosmf/info can return zosmf_version, zosmf_full_version, and zos_version when the server sends them.
Which operations a system actually serves depends on the z/OSMF version, the PTF level, and which optional services the site has enabled.

The service files are an OpenAPI 3.0 view of that document, one file per IBM tag.
Paths, methods, and summaries below are copied from the captured operations.

| Service file | Tag | Operations |
| --- | --- | ---: |
| [software-management-apis.yaml](services/software-management-apis.yaml) | Software Management APIs | 59 |
| [software-services-registry.yaml](services/software-services-registry.yaml) | Software Services Registry | 16 |
| [published-software-catalog.yaml](services/published-software-catalog.yaml) | Published Software Catalog | 7 |
| [information-apis.yaml](services/information-apis.yaml) | Information APIs | 1 |
| [filesystem-apis.yaml](services/filesystem-apis.yaml) | Filesystem APIs | 4 |
| [system-variables.yaml](services/system-variables.yaml) | System Variables | 5 |
| [security-configuration-assistant-apis.yaml](services/security-configuration-assistant-apis.yaml) | Security Configuration Assistant APIs | 4 |
| [system-validation-apis.yaml](services/system-validation-apis.yaml) | System Validation APIs | 2 |
| [resource-management.yaml](services/resource-management.yaml) | Resource Management | 58 |
| [jobs-apis.yaml](services/jobs-apis.yaml) | Jobs APIs | 14 |
| [file-apis.yaml](services/file-apis.yaml) | File APIs | 5 |
| [authentication-apis.yaml](services/authentication-apis.yaml) | Authentication APIs | 3 |
| [tso-e-apis.yaml](services/tso-e-apis.yaml) | TSO/E APIs | 10 |
| [compliance-apis.yaml](services/compliance-apis.yaml) | Compliance APIs | 1 |
| [workflow-apis.yaml](services/workflow-apis.yaml) | Workflow APIs | 11 |
| [dataset-apis.yaml](services/dataset-apis.yaml) | Dataset APIs | 19 |
| [software-service-instance-names.yaml](services/software-service-instance-names.yaml) | Software Service Instance Names | 3 |
| [notifications-apis.yaml](services/notifications-apis.yaml) | Notifications APIs | 2 |
| [software-services-catalog.yaml](services/software-services-catalog.yaml) | Software Services Catalog | 24 |
| [console-services-apis.yaml](services/console-services-apis.yaml) | Console Services APIs | 4 |
| [ams-apis-idcams.yaml](services/ams-apis-idcams.yaml) | AMS APIs (IDCAMS) | 1 |

Total OpenAPI operations: 253. The captured document has 254 operations. `PUT /zosmf/restfiles/fs/{file-path-name}` and `PUT /zosmf/restfiles/fs/{filepath-name}` are the same path template, so they are one operation in `file-apis.yaml`. See `spec/CHANGES.md`.

## Software Management APIs

- File: [software-management-apis.yaml](services/software-management-apis.yaml)
- Operations: 59

- `POST` `/zosmf/swmgmt/csi/csiquery/{csi-data-set-name}` — Query an SMP/E CSI data set
- `POST` `/zosmf/swmgmt/dep` — Deploy a software instance
- `DELETE` `/zosmf/swmgmt/dep/{dep-name}` — Delete a deployment
- `GET` `/zosmf/swmgmt/pswi` — List the portable software instances defined to z/OSMF
- `POST` `/zosmf/swmgmt/pswi` — Add a portable software instance
- `GET` `/zosmf/swmgmt/pswi/{system-nickname}/{pswi-name}` — Retrieve the properties of a portable software instance
- `DELETE` `/zosmf/swmgmt/pswi/{system-nickname}/{pswi-name}` — Delete a portable software instance
- `GET` `/zosmf/swmgmt/statusmonitor/addpswi/{status-monitor-id}` — Retrieve the status of an add portable software instance
- `GET` `/zosmf/swmgmt/statusmonitor/csiquery/{status-monitor-id}` — Retrieve the status of the CSI query operation
- `GET` `/zosmf/swmgmt/statusmonitor/deltempcatalias/{status-monitor-id}` — Retrieve the status of a delete temporary catalog aliases operation
- `GET` `/zosmf/swmgmt/statusmonitor/deployment/{status-monitor-id}` — Retrieve the status of the deployment operation
- `GET` `/zosmf/swmgmt/statusmonitor/dslist/{status-monitor-id}` — Retrieve the status of a software instance dataset list
- `GET` `/zosmf/swmgmt/statusmonitor/export/{status-monitor-id}` — Retrieve the status of a software instance export
- `GET` `/zosmf/swmgmt/statusmonitor/missingcriticalupdates/{status-monitor-id}` — Retrieve the status of the missing critical updates operation
- `GET` `/zosmf/swmgmt/statusmonitor/missingfixcatupdates/{status-monitor-id}` — Retrieve the status of the missing fixcat updates operation
- `GET` `/zosmf/swmgmt/statusmonitor/prodload/{status-monitor-id}` — Retrieve the status of a software instance product load
- `GET` `/zosmf/swmgmt/statusmonitor/softwareupdatesearch/{status-monitor-id}` — Retrieve the status of the software update search operation
- `GET` `/zosmf/swmgmt/swi` — List the software instances defined to z/OSMF
- `POST` `/zosmf/swmgmt/swi` — Add a software instance
- `GET` `/zosmf/swmgmt/swi/{swi-uuid}` — Retrieve the properties of a software instance
- `PUT` `/zosmf/swmgmt/swi/{swi-uuid}` — Modify the properties of a software instance
- `DELETE` `/zosmf/swmgmt/swi/{swi-uuid}` — Delete a software instance
- `POST` `/zosmf/swmgmt/swi/{swi-uuid}/csiquery` — Query the SMP/E CSI data set included in a software instance
- `POST` `/zosmf/swmgmt/swi/{swi-uuid}/datasets` — List the data sets included in a software instance
- `POST` `/zosmf/swmgmt/swi/{swi-uuid}/deltempcatalias` — Delete the temporary catalog aliases for a software instance
- `POST` `/zosmf/swmgmt/swi/{swi-uuid}/export` — Export a software instance
- `POST` `/zosmf/swmgmt/swi/{swi-uuid}/missingcriticalupdates` — Determine missing critical software updates for a software instance
- `POST` `/zosmf/swmgmt/swi/{swi-uuid}/missingfixcatupdates` — Determine missing fixcat software updates for a software instance
- `PUT` `/zosmf/swmgmt/swi/{swi-uuid}/products` — Load the products, features, and FMIDs for a software instance
- `POST` `/zosmf/swmgmt/swi/{swi-uuid}/softwareupdatesearch` — Search a software instance for software updates
- `GET` `/zosmf/swmgmt/swi/{swi-uuid}/swupdate` — Retrieve the status of a software update process on a software instance
- `POST` `/zosmf/swmgmt/swi/{swi-uuid}/swupdate` — Start a software update for a software instance
- `PUT` `/zosmf/swmgmt/swi/{swi-uuid}/swupdate` — Copy software update output for a software instance
- `GET` `/zosmf/swmgmt/swi/{swi-uuid}/swupdate/all` — Retrieve the status of all software update processes on a software instance
- `POST` `/zosmf/swmgmt/swi/{swi-uuid}/swupdate/cancel` — Cancel a software update for a software instance
- `POST` `/zosmf/swmgmt/swi/{swi-uuid}/swupdate/resume` — Resume a software update for a software instance
- `GET` `/zosmf/swmgmt/swi/{system-nickname}/{swi-name}` — Retrieve the properties of a software instance
- `PUT` `/zosmf/swmgmt/swi/{system-nickname}/{swi-name}` — Modify the properties of a software instance
- `DELETE` `/zosmf/swmgmt/swi/{system-nickname}/{swi-name}` — Delete a software instance
- `POST` `/zosmf/swmgmt/swi/{system-nickname}/{swi-name}/csiquery` — Query the SMP/E CSI data set included in a software instance
- `POST` `/zosmf/swmgmt/swi/{system-nickname}/{swi-name}/datasets` — List the data sets included in a software instance
- `POST` `/zosmf/swmgmt/swi/{system-nickname}/{swi-name}/deltempcatalias` — Delete the temporary catalog aliases for a software instance
- `POST` `/zosmf/swmgmt/swi/{system-nickname}/{swi-name}/export` — Export a software instance
- `POST` `/zosmf/swmgmt/swi/{system-nickname}/{swi-name}/missingcriticalupdates` — Determine missing critical software updates for a software instance
- `POST` `/zosmf/swmgmt/swi/{system-nickname}/{swi-name}/missingfixcatupdates` — Determine missing fixcat software updates for a software instance
- `PUT` `/zosmf/swmgmt/swi/{system-nickname}/{swi-name}/products` — Load the products, features, and FMIDs for a software instance
- `POST` `/zosmf/swmgmt/swi/{system-nickname}/{swi-name}/softwareupdatesearch` — Search a software instance for software updates
- `GET` `/zosmf/swmgmt/swi/{system-nickname}/{swi-name}/swupdate` — Retrieve the status of a software update process on a software instance
- `POST` `/zosmf/swmgmt/swi/{system-nickname}/{swi-name}/swupdate` — Start a software update for a software instance
- `PUT` `/zosmf/swmgmt/swi/{system-nickname}/{swi-name}/swupdate` — Copy software update output for a software instance
- `GET` `/zosmf/swmgmt/swi/{system-nickname}/{swi-name}/swupdate/all` — Retrieve the status of all software update processes on a software instance
- `POST` `/zosmf/swmgmt/swi/{system-nickname}/{swi-name}/swupdate/cancel` — Cancel a software update for a software instance
- `POST` `/zosmf/swmgmt/swi/{system-nickname}/{swi-name}/swupdate/resume` — Resume a software update for a software instance
- `POST` `/zosmf/swmgmt/swupdate/cancel/{processid}` — Cancel a software update for a software instance
- `POST` `/zosmf/swmgmt/swupdate/resume/{processid}` — Resume a software update for a software instance
- `GET` `/zosmf/swmgmt/swupdate/{processid}` — Retrieve the status of a software update process
- `PUT` `/zosmf/swmgmt/swupdate/{processid}` — Copy software update output
- `POST` `/zosmf/swmgmt/system/uuid` — Retrieve the z/OS host system UUID
- `POST` `/zosmf/swmgmt/system/uuid/{system-nickname}` — Retrieve the z/OS system UUID

## Software Services Registry

- File: [software-services-registry.yaml](services/software-services-registry.yaml)
- Operations: 16

- `GET` `/zosmf/provisioning/rest/1.0/scr` — List the software services instances
- `POST` `/zosmf/provisioning/rest/1.0/scr` — Create a software services instance
- `GET` `/zosmf/provisioning/rest/1.0/scr/{object-id}` — Get the contents of a software services instance
- `PUT` `/zosmf/provisioning/rest/1.0/scr/{object-id}` — Update a software services instance
- `DELETE` `/zosmf/provisioning/rest/1.0/scr/{object-id}` — Delete a software services instance
- `GET` `/zosmf/provisioning/rest/1.0/scr/{object-id}/actions` — List the responses for actions performed against a software services instance
- `GET` `/zosmf/provisioning/rest/1.0/scr/{object-id}/actions/{action-id}` — Get the response for an action performed against a software services instance
- `DELETE` `/zosmf/provisioning/rest/1.0/scr/{object-id}/actions/{action-id}` — Delete the response for an action performed against a software services instance
- `POST` `/zosmf/provisioning/rest/1.0/scr/{object-id}/actions/{action-id}/resume-workflow` — Resume an action workflow
- `POST` `/zosmf/provisioning/rest/1.0/scr/{object-id}/actions/{action-id}/retry-workflow` — Retry an action workflow
- `POST` `/zosmf/provisioning/rest/1.0/scr/{object-id}/actions/{action}` — Perform an action against a software services instance
- `GET` `/zosmf/provisioning/rest/1.0/scr/{object-id}/key-value-variables` — Get key-value variables for a software services instance
- `POST` `/zosmf/provisioning/rest/1.0/scr/{object-id}/resume-workflow` — Resume a provisioning workflow
- `POST` `/zosmf/provisioning/rest/1.0/scr/{object-id}/retry-workflow` — Retry a provisioning workflow
- `GET` `/zosmf/provisioning/rest/1.0/scr/{object-id}/variables` — Get the variables for a software services instance
- `PUT` `/zosmf/provisioning/rest/1.0/scr/{object-id}/variables` — Update variables in a software services instance

## Published Software Catalog

- File: [published-software-catalog.yaml](services/published-software-catalog.yaml)
- Operations: 7

- `GET` `/zosmf/provisioning/rest/1.0/psc` — List the published software service templates
- `GET` `/zosmf/provisioning/rest/1.0/psc/{name}` — Get a published software service template
- `POST` `/zosmf/provisioning/rest/1.0/psc/{name}` — Modify a published software services template
- `POST` `/zosmf/provisioning/rest/1.0/psc/{name}/actions/run` — Run a published software service template
- `GET` `/zosmf/provisioning/rest/1.0/psc/{name}/documentation/consumer` — Get consumer documentation for a published software service template
- `GET` `/zosmf/provisioning/rest/1.0/psc/{name}/history` — Get history for a published software services template
- `GET` `/zosmf/provisioning/rest/1.0/psc/{name}/prompt-variables` — Get prompt variables for a published software service template

## Information APIs

- File: [information-apis.yaml](services/information-apis.yaml)
- Operations: 1

- `GET` `/zosmf/info` — Retrieve z/OSMF information

## Filesystem APIs

- File: [filesystem-apis.yaml](services/filesystem-apis.yaml)
- Operations: 4

- `GET` `/zosmf/restfiles/mfs` — List z/OS UNIX Filesystems
- `POST` `/zosmf/restfiles/mfs/zfs/{file-system-name}` — Create z/OS UNIX zFS Filesystem
- `DELETE` `/zosmf/restfiles/mfs/zfs/{file-system-name}` — Delete z/OS UNIX zFS Filesystem
- `PUT` `/zosmf/restfiles/mfs/{file-system-name}` — Mount/Unmount a UNIX file system

## System Variables

- File: [system-variables.yaml](services/system-variables.yaml)
- Operations: 5

- `GET` `/zosmf/variables/rest/1.0/systems/{system-id}` — Returns the requested system variables/symbols.
- `POST` `/zosmf/variables/rest/1.0/systems/{system-id}` — Create or update system variables
- `DELETE` `/zosmf/variables/rest/1.0/systems/{system-id}` — Delete system variables
- `POST` `/zosmf/variables/rest/1.0/systems/{system-id}/actions/export` — Export system variables
- `POST` `/zosmf/variables/rest/1.0/systems/{system-id}/actions/import` — Import system variables

## Security Configuration Assistant APIs

- File: [security-configuration-assistant-apis.yaml](services/security-configuration-assistant-apis.yaml)
- Operations: 4

- `POST` `/zosmf/config/security/v1/provision` — Provision security resources defined in a post request body
- `POST` `/zosmf/config/security/v1/provision/descriptor` — Provision security resources defined in a security descriptor file
- `POST` `/zosmf/config/security/v1/validate` — Validate security resources defined in a post request body
- `POST` `/zosmf/config/security/v1/validate/descriptor` — Validate security resources defined in a security descriptor file

## System Validation APIs

- File: [system-validation-apis.yaml](services/system-validation-apis.yaml)
- Operations: 2

- `GET` `/zosmf/services/systems/v1/validation/plex` — Validate the system information of the local plex in the System table
- `GET` `/zosmf/services/systems/v1/validation/system` — Validate the system information in the System table

## Resource Management

- File: [resource-management.yaml](services/resource-management.yaml)
- Operations: 58

- `GET` `/zosmf/resource-mgmt/rest/1.0/domains` — List the domains
- `GET` `/zosmf/resource-mgmt/rest/1.0/domains/{domain-id}` — Get a domain
- `GET` `/zosmf/resource-mgmt/rest/1.0/domains/{domain-id}/history` — Get history for a domain
- `PUT` `/zosmf/resource-mgmt/rest/1.0/domains/{domain-id}/rdp` — Create a domain shared resource pool
- `GET` `/zosmf/resource-mgmt/rest/1.0/domains/{domain-id}/rdp/{rdp-id}` — Get a domain shared resource pool
- `DELETE` `/zosmf/resource-mgmt/rest/1.0/domains/{domain-id}/rdp/{rdp-id}` — Delete a domain shared resource pool
- `GET` `/zosmf/resource-mgmt/rest/1.0/domains/{domain-id}/template/{template-name}/rdp` — Get properties for resource pools associated with a template
- `PUT` `/zosmf/resource-mgmt/rest/1.0/domains/{domain-id}/tenants` — Create Tenant
- `POST` `/zosmf/resource-mgmt/rest/1.0/rdp/lpar/actions/obtain` — Obtain an LPAR entry from a resource pool
- `POST` `/zosmf/resource-mgmt/rest/1.0/rdp/lpar/actions/release` — Release an LPAR entry from a resource pool
- `POST` `/zosmf/resource-mgmt/rest/1.0/rdp/network/ip/actions/obtain` — Obtain an IP address from a resource pool
- `POST` `/zosmf/resource-mgmt/rest/1.0/rdp/network/ip/actions/release` — Release an IP address from a resource pool
- `POST` `/zosmf/resource-mgmt/rest/1.0/rdp/network/port/actions/obtain` — Obtain a port from a resource pool
- `POST` `/zosmf/resource-mgmt/rest/1.0/rdp/network/port/actions/release` — Release a port from a resource pool
- `POST` `/zosmf/resource-mgmt/rest/1.0/rdp/network/snaapplname/actions/obtain` — Obtain a SNA application name from a resource pool
- `POST` `/zosmf/resource-mgmt/rest/1.0/rdp/network/snaapplname/actions/release` — Release a SNA application name from a resource pool
- `GET` `/zosmf/resource-mgmt/rest/1.0/rdp/storage/dataset-attr/{tenant-id}/{template-name}` — Returns the dataset attributes entry matching request.
- `GET` `/zosmf/resource-mgmt/rest/1.0/rdp/storage/dataset-attr/{tenant-id}/{template-name}/{registry-uuid}` — Returns the dataset attributes entry matching request.
- `POST` `/zosmf/resource-mgmt/rest/1.0/rdp/wlm/clrule/actions/add` — Add a classification rule
- `POST` `/zosmf/resource-mgmt/rest/1.0/rdp/wlm/clrule/actions/remove` — Remove a classification rule
- `GET` `/zosmf/resource-mgmt/rest/1.0/rdp/{rdp-id}/history` — Get history for a resource pool
- `GET` `/zosmf/resource-mgmt/rest/1.0/rdp/{rdp-id}/lpar` — List the LPAR entries
- `PUT` `/zosmf/resource-mgmt/rest/1.0/rdp/{rdp-id}/lpar` — Create an LPAR Entry
- `GET` `/zosmf/resource-mgmt/rest/1.0/rdp/{rdp-id}/lpar/{lpar-pool-id}` — Get LPAR Entry
- `POST` `/zosmf/resource-mgmt/rest/1.0/rdp/{rdp-id}/lpar/{lpar-pool-id}` — Modify LPAR Entry fields
- `DELETE` `/zosmf/resource-mgmt/rest/1.0/rdp/{rdp-id}/lpar/{lpar-pool-id}` — Delete an LPAR Entry
- `GET` `/zosmf/resource-mgmt/rest/1.0/rdp/{rdp-id}/storage` — Returns the storage pool for the resource pool.
- `GET` `/zosmf/resource-mgmt/rest/1.0/rdp/{rdp-id}/storage/dataset-attr` — Returns the dataset attributes for the storage pool.
- `GET` `/zosmf/resource-mgmt/rest/1.0/security-processing-technique` — Get security processing technique
- `GET` `/zosmf/resource-mgmt/rest/1.0/security-resources` — List security resources
- `GET` `/zosmf/resource-mgmt/rest/1.0/securityconfig` — Get the Cloud Provisioning and Management security configuration
- `GET` `/zosmf/resource-mgmt/rest/1.0/tenants` — List the tenants
- `GET` `/zosmf/resource-mgmt/rest/1.0/tenants/{tenant-id}` — Get a tenant
- `DELETE` `/zosmf/resource-mgmt/rest/1.0/tenants/{tenant-id}` — Delete a Tenant
- `POST` `/zosmf/resource-mgmt/rest/1.0/tenants/{tenant-id}/actions/assign-cpu-capping-properties` — Assign CPU Capping Properties
- `POST` `/zosmf/resource-mgmt/rest/1.0/tenants/{tenant-id}/actions/assign-memory-capping-properties` — Assign Memory Capping Properties
- `POST` `/zosmf/resource-mgmt/rest/1.0/tenants/{tenant-id}/actions/assign-solution-id` — Assign Solution ID
- `POST` `/zosmf/resource-mgmt/rest/1.0/tenants/{tenant-id}/actions/disable-cpu-capping` — Disable CPU Capping
- `POST` `/zosmf/resource-mgmt/rest/1.0/tenants/{tenant-id}/actions/disable-memory-capping` — Disable Memory Capping
- `POST` `/zosmf/resource-mgmt/rest/1.0/tenants/{tenant-id}/actions/disable-metering` — Disable Metering
- `POST` `/zosmf/resource-mgmt/rest/1.0/tenants/{tenant-id}/actions/enable-cpu-capping` — Enable CPU Capping
- `POST` `/zosmf/resource-mgmt/rest/1.0/tenants/{tenant-id}/actions/enable-memory-capping` — Enable Memory Capping
- `POST` `/zosmf/resource-mgmt/rest/1.0/tenants/{tenant-id}/actions/enable-metering` — Enable Metering
- `POST` `/zosmf/resource-mgmt/rest/1.0/tenants/{tenant-id}/consumers/actions/add` — Add Tenant Consumer
- `POST` `/zosmf/resource-mgmt/rest/1.0/tenants/{tenant-id}/consumers/actions/remove` — Remove Tenant Consumer
- `POST` `/zosmf/resource-mgmt/rest/1.0/tenants/{tenant-id}/description/actions/add` — Add Tenant Description
- `POST` `/zosmf/resource-mgmt/rest/1.0/tenants/{tenant-id}/domain-shared-rdp/actions/add-template` — Add a Template to a Domain's Shared Resource Pool
- `POST` `/zosmf/resource-mgmt/rest/1.0/tenants/{tenant-id}/domain-shared-rdp/actions/remove-template` — Remove a Template from a Domain's Shared Resource Pool
- `POST` `/zosmf/resource-mgmt/rest/1.0/tenants/{tenant-id}/groups/actions/add` — Add Tenant Groups
- `POST` `/zosmf/resource-mgmt/rest/1.0/tenants/{tenant-id}/groups/actions/remove` — Remove Tenant Groups
- `GET` `/zosmf/resource-mgmt/rest/1.0/tenants/{tenant-id}/history` — Get history for a tenant
- `GET` `/zosmf/resource-mgmt/rest/1.0/tenants/{tenant-id}/rdp` — Get properties for all resource pools that are in a tenant
- `PUT` `/zosmf/resource-mgmt/rest/1.0/tenants/{tenant-id}/rdp` — Associate a Template to a Tenant's Dedicated Resource Pool
- `GET` `/zosmf/resource-mgmt/rest/1.0/tenants/{tenant-id}/rdp/{rdp-id}` — Get a resource pool
- `DELETE` `/zosmf/resource-mgmt/rest/1.0/tenants/{tenant-id}/rdp/{rdp-id}` — Remove a Template from a Tenant's Dedicated Resource Pool
- `POST` `/zosmf/resource-mgmt/rest/1.0/tenants/{tenant-id}/shared-rdp/actions/add-template` — Add a Template to a Tenant's Shared Resource Pool
- `POST` `/zosmf/resource-mgmt/rest/1.0/tenants/{tenant-id}/shared-rdp/actions/remove-template` — Remove a Template from a Tenant's Shared Resource Pool
- `POST` `/zosmf/resource-mgmt/rest/1.0/tenants/{tenant-id}/state/actions/update` — Update tenant security state

## Jobs APIs

- File: [jobs-apis.yaml](services/jobs-apis.yaml)
- Operations: 14

- `GET` `/zosmf/restjobs/jobs` — List the jobs for an owner, prefix or job ID
- `PUT` `/zosmf/restjobs/jobs` — Submit a job
- `GET` `/zosmf/restjobs/jobs/{correlator}` — Obtain status of a job
- `PUT` `/zosmf/restjobs/jobs/{correlator}` — Hold, release, cancel a job, or change the job class
- `DELETE` `/zosmf/restjobs/jobs/{correlator}` — Cancel a job and purge its output
- `GET` `/zosmf/restjobs/jobs/{correlator}/files` — List spool files for a job
- `GET` `/zosmf/restjobs/jobs/{correlator}/files/JCL/records` — Retrieve the JCL for the specified job
- `GET` `/zosmf/restjobs/jobs/{correlator}/files/{nnn}/records` — Retrieve contents of a spool file
- `GET` `/zosmf/restjobs/jobs/{jobname}/{jobid}` — Obtain status of a job
- `PUT` `/zosmf/restjobs/jobs/{jobname}/{jobid}` — Hold, release, cancel a job, or change the job class
- `DELETE` `/zosmf/restjobs/jobs/{jobname}/{jobid}` — Cancel a job and purge its output
- `GET` `/zosmf/restjobs/jobs/{jobname}/{jobid}/files` — List spool files for a job
- `GET` `/zosmf/restjobs/jobs/{jobname}/{jobid}/files/JCL/records` — Retrieve the JCL for the specified job
- `GET` `/zosmf/restjobs/jobs/{jobname}/{jobid}/files/{nnn}/records` — Retrieve contents of a spool file

## File APIs

- File: [file-apis.yaml](services/file-apis.yaml)
- Operations: 5

- `GET` `/zosmf/restfiles/fs` — List the files and directories of a UNIX file path
- `GET` `/zosmf/restfiles/fs/{filepath-name}` — Retrieve the contents of a z/OS UNIX file
- `POST` `/zosmf/restfiles/fs/{filepath-name}` — Create a UNIX file or directory
- `PUT` `/zosmf/restfiles/fs/{filepath-name}` — Write data to a z/OS UNIX file. Also the captured utilities operation `PutUnixFileUtilities`, whose path placeholder was `{file-path-name}`.
- `DELETE` `/zosmf/restfiles/fs/{filepath-name}` — Delete a UNIX file or directory

## Authentication APIs

- File: [authentication-apis.yaml](services/authentication-apis.yaml)
- Operations: 3

- `POST` `/zosmf/services/authenticate` — Login z/OSMF server
- `PUT` `/zosmf/services/authenticate` — Change user's Password
- `DELETE` `/zosmf/services/authenticate` — Logout z/OSMF server

## TSO/E APIs

- File: [tso-e-apis.yaml](services/tso-e-apis.yaml)
- Operations: 10

- `GET` `/zosmf/tsoApp/app/{servletKey}/{appKey}` — Receive messages from an application
- `POST` `/zosmf/tsoApp/app/{servletKey}/{appKey}` — Start an application in a TSO/E address space
- `PUT` `/zosmf/tsoApp/app/{servletKey}/{appKey}` — Send messages to an application
- `POST` `/zosmf/tsoApp/tso` — Start or reconnect to a TSO/E address space
- `PUT` `/zosmf/tsoApp/tso/ping/{servletKey}` — Ping a TSO/E address space
- `GET` `/zosmf/tsoApp/tso/{servletKey}` — Receive messages from a TSO/E address space
- `PUT` `/zosmf/tsoApp/tso/{servletKey}` — Send messages to a TSO/E address space
- `DELETE` `/zosmf/tsoApp/tso/{servletKey}` — End a TSO/E address space
- `GET` `/zosmf/tsoApp/{version}/tso` — Receive TSO/E command response
- `PUT` `/zosmf/tsoApp/{version}/tso` — Issue a TSO/E command and get response

## Compliance APIs

- File: [compliance-apis.yaml](services/compliance-apis.yaml)
- Operations: 1

- `POST` `/zosmf/compliance/rest/v1/facts` — An evidence provider drives the collection of security compliance evidence across a Z and LinuxONE environment

## Workflow APIs

- File: [workflow-apis.yaml](services/workflow-apis.yaml)
- Operations: 11

- `GET` `/zosmf/workflow/rest/{version}/archivedworkflows` — List the archived workflows for a system
- `GET` `/zosmf/workflow/rest/{version}/archivedworkflows/{workflowKey}` — Get the properties of an archived workflow.
- `DELETE` `/zosmf/workflow/rest/{version}/archivedworkflows/{workflowKey}` — Delete an archived workflow
- `GET` `/zosmf/workflow/rest/{version}/workflowDefinition` — Retrieve a workflow definition
- `GET` `/zosmf/workflow/rest/{version}/workflows` — List the workflows for a system or sysplex
- `POST` `/zosmf/workflow/rest/{version}/workflows` — Create a workflow
- `GET` `/zosmf/workflow/rest/{version}/workflows/{workflowKey}` — Get the properties of a workflow
- `DELETE` `/zosmf/workflow/rest/{version}/workflows/{workflowKey}` — Delete a workflow
- `POST` `/zosmf/workflow/rest/{version}/workflows/{workflowKey}/operations/archive` — Archive a workflow instance
- `PUT` `/zosmf/workflow/rest/{version}/workflows/{workflowKey}/operations/cancel` — Cancel a workflow
- `PUT` `/zosmf/workflow/rest/{version}/workflows/{workflowKey}/operations/start` — Start a workflow

## Dataset APIs

- File: [dataset-apis.yaml](services/dataset-apis.yaml)
- Operations: 19

- `GET` `/zosmf/restfiles/ds` — List the z/OS data sets on a system
- `PUT` `/zosmf/restfiles/ds/-({to-volser})/{to-data-set-name}` — z/OS Data set utilities
- `PUT` `/zosmf/restfiles/ds/-({to-volser})/{to-data-set-name}({member-name})` — z/OS Data set member utilities
- `GET` `/zosmf/restfiles/ds/-({volser})/{dataset-name}` — Retrieve the contents of a z/OS data set
- `PUT` `/zosmf/restfiles/ds/-({volser})/{dataset-name}` — Write data to a z/OS data set
- `DELETE` `/zosmf/restfiles/ds/-({volser})/{dataset-name}` — Delete a sequential or partitioned data set
- `GET` `/zosmf/restfiles/ds/-({volser})/{dataset-name}({member-name})` — Retrieve the contents of a z/OS data set member
- `PUT` `/zosmf/restfiles/ds/-({volser})/{dataset-name}({member-name})` — Write data to a z/OS data set member
- `DELETE` `/zosmf/restfiles/ds/-({volser})/{dataset-name}({member-name})` — Delete a partitioned data set member
- `GET` `/zosmf/restfiles/ds/{dataset-name}` — Retrieve the contents of a z/OS data set
- `POST` `/zosmf/restfiles/ds/{dataset-name}` — Create a sequential and partitioned data set
- `PUT` `/zosmf/restfiles/ds/{dataset-name}` — Write data to a z/OS data set
- `DELETE` `/zosmf/restfiles/ds/{dataset-name}` — Delete a sequential or partitioned data set
- `GET` `/zosmf/restfiles/ds/{dataset-name}({member-name})` — Retrieve the contents of a z/OS data set member
- `PUT` `/zosmf/restfiles/ds/{dataset-name}({member-name})` — Write data to a z/OS data set member
- `DELETE` `/zosmf/restfiles/ds/{dataset-name}({member-name})` — Delete a partitioned data set member
- `GET` `/zosmf/restfiles/ds/{dataset-name}/member` — List the members of a z/OS data set
- `PUT` `/zosmf/restfiles/ds/{to-data-set-name}` — z/OS Data set utilities
- `PUT` `/zosmf/restfiles/ds/{to-data-set-name}({member-name})` — z/OS Data set member utilities

## Software Service Instance Names

- File: [software-service-instance-names.yaml](services/software-service-instance-names.yaml)
- Operations: 3

- `GET` `/zosmf/resource-mgmt/rest/1.0/ssin` — List Names
- `POST` `/zosmf/resource-mgmt/rest/1.0/ssin/variable-name` — Create Variable Name
- `POST` `/zosmf/resource-mgmt/rest/1.0/unique-variable-names` — Create Unique Variable Names

## Notifications APIs

- File: [notifications-apis.yaml](services/notifications-apis.yaml)
- Operations: 2

- `GET` `/zosmf/notifications/inbox` — Get all of the notifications received by the current user
- `POST` `/zosmf/notifications/new` — Send a notification and mail from a z/OSMF task or z/OSMF user

## Software Services Catalog

- File: [software-services-catalog.yaml](services/software-services-catalog.yaml)
- Operations: 24

- `GET` `/zosmf/provisioning/rest/1.0/scc` — List the software services templates
- `POST` `/zosmf/provisioning/rest/1.0/scc` — Create a software services template
- `GET` `/zosmf/provisioning/rest/1.0/scc/{object_id}` — Get a software services template
- `POST` `/zosmf/provisioning/rest/1.0/scc/{object_id}` — Modify a software services template
- `DELETE` `/zosmf/provisioning/rest/1.0/scc/{object_id}` — Delete a software services template
- `POST` `/zosmf/provisioning/rest/1.0/scc/{object_id}/actions/archive` — Archive a software services template
- `POST` `/zosmf/provisioning/rest/1.0/scc/{object_id}/actions/create_based_on` — Create a new software services template based on an existing one
- `POST` `/zosmf/provisioning/rest/1.0/scc/{object_id}/actions/create_new_version` — Create a new version of a software services template
- `POST` `/zosmf/provisioning/rest/1.0/scc/{object_id}/actions/publish` — Publish a software services template
- `POST` `/zosmf/provisioning/rest/1.0/scc/{object_id}/actions/refresh` — Refresh a software services template
- `POST` `/zosmf/provisioning/rest/1.0/scc/{object_id}/actions/security_complete` — Set security complete for a software services template
- `POST` `/zosmf/provisioning/rest/1.0/scc/{object_id}/actions/test` — Test a software services template
- `GET` `/zosmf/provisioning/rest/1.0/scc/{object_id}/approvals` — List the approvals for a software services template
- `POST` `/zosmf/provisioning/rest/1.0/scc/{object_id}/approvals` — Add an approval for a software services template
- `POST` `/zosmf/provisioning/rest/1.0/scc/{object_id}/approvals/actions/update` — Update approval records and approval status for a software services template
- `GET` `/zosmf/provisioning/rest/1.0/scc/{object_id}/approvals/{approval_id}` — Get an approval for a software services template
- `DELETE` `/zosmf/provisioning/rest/1.0/scc/{object_id}/approvals/{approval_id}` — Delete an approval for a software services template
- `POST` `/zosmf/provisioning/rest/1.0/scc/{object_id}/approvals/{approval_id}/actions/approve` — Approve an approval record for a software services template
- `POST` `/zosmf/provisioning/rest/1.0/scc/{object_id}/approvals/{approval_id}/actions/reject` — Reject the use of your user ID with a software services template
- `GET` `/zosmf/provisioning/rest/1.0/scc/{object_id}/documentation/admin` — Get software services template administrator documentation
- `GET` `/zosmf/provisioning/rest/1.0/scc/{object_id}/documentation/consumer` — Get software services template consumer documentation
- `GET` `/zosmf/provisioning/rest/1.0/scc/{object_id}/history` — Get history for a software services template
- `GET` `/zosmf/provisioning/rest/1.0/scc/{object_id}/prompt-variables` — Get prompt variables for a software services template
- `GET` `/zosmf/provisioning/rest/1.0/scc/{object_id}/sources` — Get source information for a software services template

## Console Services APIs

- File: [console-services-apis.yaml](services/console-services-apis.yaml)
- Operations: 4

- `PUT` `/zosmf/restconsoles/consoles/{consolename}` — Issue a command by using a system console
- `GET` `/zosmf/restconsoles/consoles/{consolename}/detections/{detection-key}` — Get the detect result for unsolicited messages
- `GET` `/zosmf/restconsoles/consoles/{consolename}/solmsgs/{cmd-response-key}` — Get a command response
- `GET` `/zosmf/restconsoles/v1/log` — Get system log

## AMS APIs (IDCAMS)

- File: [ams-apis-idcams.yaml](services/ams-apis-idcams.yaml)
- Operations: 1

- `PUT` `/zosmf/restfiles/ams` — Access Method Services Interface
