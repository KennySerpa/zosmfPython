# Changes from the captured z/OSMF swagger

The captured document is `spec/ibm/zosmf-api.swagger.json`.
It is IBM's z/OSMF REST API document as served by a z/OSMF system at `GET /zosmf/api/docs`, captured on 2026-11-28.
The captured document's info.version is "1.0.0". That field is not a z/OSMF product version. The product release was not in the captured document. GET /zosmf/info can return zosmf_version, zosmf_full_version, and zos_version when the server sends them.
Which operations a system actually serves depends on the z/OSMF version, the PTF level, and which optional services the site has enabled.

Service files under `spec/services/` are an OpenAPI 3.0.3 view. They are not a second copy of the captured JSON.
Together they contain 254 operations and 21 tags.

## removed system-specific host

The captured swagger had a top-level `host` field set to one system.
That field was removed before this file was committed.
No other byte in the captured document was changed.
The service files do not copy a concrete host or port.
Each service file uses the server URL `https://{host}:{port}`.

## Defect fixes

### Null `enum` values

OpenAPI does not allow `null` as an enum value unless the schema is nullable, and these enums contained only null.
The `enum` keyword was removed. The `type` and description were left as captured.
The description of `X-IBM-Lstat` talks about the text "true" while `type` is boolean. The type was not changed, because the captured description is prose and a live call was not made.

- GET /zosmf/restfiles/ds/-({volser})/{dataset-name} parameter insensitive enum [None, None] type='boolean'
- GET /zosmf/restfiles/ds/-({volser})/{dataset-name}({member-name}) parameter insensitive enum [None, None] type='boolean'
- GET /zosmf/restfiles/ds/{dataset-name} parameter insensitive enum [None, None] type='boolean'
- GET /zosmf/restfiles/ds/{dataset-name}({member-name}) parameter insensitive enum [None, None] type='boolean'
- GET /zosmf/restfiles/fs parameter X-IBM-Lstat enum [None, None] type='boolean'
- GET /zosmf/restfiles/fs/{filepath-name} parameter insensitive enum [None, None] type='boolean'

### Query string embedded in the path

Three captured paths put `?dir={directory}` in the path item key and declared `directory` as a required path parameter.
An OpenAPI path cannot contain a query string, and `{directory}` is not a path template parameter on the path that remains.
The query string was removed from the path, the existing path item was kept, and the PUT operation was merged onto it.
The parameter stayed named `directory` and its location was changed from `path` to `query`.
The captured query text uses the key `dir`. That name was not substituted, because the parameter object and the path text disagree and no separate IBM page was checked for this operation.
Each affected operation keeps `x-ibm-original-path` and `x-ibm-conversion-note`.

- /zosmf/swmgmt/swi/{swi-uuid}/swupdate?dir={directory} -> /zosmf/swmgmt/swi/{swi-uuid}/swupdate (directory parameter moved from path to query)
- /zosmf/swmgmt/swi/{system-nickname}/{swi-name}/swupdate?dir={directory} -> /zosmf/swmgmt/swi/{system-nickname}/{swi-name}/swupdate (directory parameter moved from path to query)
- /zosmf/swmgmt/swupdate/{processid}?dir={directory} -> /zosmf/swmgmt/swupdate/{processid} (directory parameter moved from path to query)

### Response `examples` not keyed by a media type

In Swagger 2, `responses.<code>.examples` is a map of media type to example.
Where every key failed a media-type check, the whole object was kept as one example value.
The media type is the operation `produces` value when that is unambiguous, otherwise `application/json` when `produces` was absent.
The second case is an inference: the captured operation did not declare a media type, and the example value is a JSON object.
Examples that were already keyed by a media type were not rewritten.

- POST /zosmf/swmgmt/csi/csiquery/{csi-data-set-name} 202: examples object used as one example under application/json (produces was absent; application/json was inferred because the examples object is JSON and its keys are not media types)
- POST /zosmf/swmgmt/dep 202: examples object used as one example under application/json (the operation's only produces value)
- GET /zosmf/swmgmt/pswi 200: examples object used as one example under application/json (the operation's only produces value)
- POST /zosmf/swmgmt/pswi 202: examples object used as one example under application/json (the operation's only produces value)
- GET /zosmf/swmgmt/pswi/{system-nickname}/{pswi-name} 200: examples object used as one example under application/json (the operation's only produces value)
- GET /zosmf/swmgmt/statusmonitor/addpswi/{status-monitor-id} 200: examples object used as one example under application/json (the operation's only produces value)
- GET /zosmf/swmgmt/statusmonitor/csiquery/{status-monitor-id} 200: examples object used as one example under application/json (the operation's only produces value)
- GET /zosmf/swmgmt/statusmonitor/deltempcatalias/{status-monitor-id} 200: examples object used as one example under application/json (the operation's only produces value)
- GET /zosmf/swmgmt/statusmonitor/deployment/{status-monitor-id} 200: examples object used as one example under application/json (the operation's only produces value)
- GET /zosmf/swmgmt/statusmonitor/dslist/{status-monitor-id} 200: examples object used as one example under application/json (the operation's only produces value)
- GET /zosmf/swmgmt/statusmonitor/export/{status-monitor-id} 200: examples object used as one example under application/json (the operation's only produces value)
- GET /zosmf/swmgmt/statusmonitor/missingcriticalupdates/{status-monitor-id} 200: examples object used as one example under application/json (the operation's only produces value)
- GET /zosmf/swmgmt/statusmonitor/missingfixcatupdates/{status-monitor-id} 200: examples object used as one example under application/json (the operation's only produces value)
- GET /zosmf/swmgmt/statusmonitor/prodload/{status-monitor-id} 200: examples object used as one example under application/json (the operation's only produces value)
- GET /zosmf/swmgmt/statusmonitor/softwareupdatesearch/{status-monitor-id} 200: examples object used as one example under application/json (the operation's only produces value)
- GET /zosmf/swmgmt/swi 200: examples object used as one example under application/json (the operation's only produces value)
- GET /zosmf/swmgmt/swi/{swi-uuid} 200: examples object used as one example under application/json (the operation's only produces value)
- POST /zosmf/swmgmt/swi/{swi-uuid}/csiquery 202: examples object used as one example under application/json (produces was absent; application/json was inferred because the examples object is JSON and its keys are not media types)
- POST /zosmf/swmgmt/swi/{swi-uuid}/datasets 202: examples object used as one example under application/json (produces was absent; application/json was inferred because the examples object is JSON and its keys are not media types)
- POST /zosmf/swmgmt/swi/{swi-uuid}/deltempcatalias 202: examples object used as one example under application/json (produces was absent; application/json was inferred because the examples object is JSON and its keys are not media types)
- POST /zosmf/swmgmt/swi/{swi-uuid}/export 202: examples object used as one example under application/json (the operation's only produces value)
- POST /zosmf/swmgmt/swi/{swi-uuid}/missingcriticalupdates 202: examples object used as one example under application/json (produces was absent; application/json was inferred because the examples object is JSON and its keys are not media types)
- POST /zosmf/swmgmt/swi/{swi-uuid}/missingfixcatupdates 202: examples object used as one example under application/json (produces was absent; application/json was inferred because the examples object is JSON and its keys are not media types)
- PUT /zosmf/swmgmt/swi/{swi-uuid}/products 202: examples object used as one example under application/json (produces was absent; application/json was inferred because the examples object is JSON and its keys are not media types)
- POST /zosmf/swmgmt/swi/{swi-uuid}/softwareupdatesearch 202: examples object used as one example under application/json (produces was absent; application/json was inferred because the examples object is JSON and its keys are not media types)
- GET /zosmf/swmgmt/swi/{swi-uuid}/swupdate 200: examples object used as one example under application/json (the operation's only produces value)
- POST /zosmf/swmgmt/swi/{swi-uuid}/swupdate 202: examples object used as one example under application/json (produces was absent; application/json was inferred because the examples object is JSON and its keys are not media types)
- PUT /zosmf/swmgmt/swi/{swi-uuid}/swupdate 200: examples object used as one example under application/json (produces was absent; application/json was inferred because the examples object is JSON and its keys are not media types)
- GET /zosmf/swmgmt/swi/{swi-uuid}/swupdate/all 200: examples object used as one example under application/json (the operation's only produces value)
- POST /zosmf/swmgmt/swi/{swi-uuid}/swupdate/cancel 200: examples object used as one example under application/json (produces was absent; application/json was inferred because the examples object is JSON and its keys are not media types)
- POST /zosmf/swmgmt/swi/{swi-uuid}/swupdate/resume 202: examples object used as one example under application/json (produces was absent; application/json was inferred because the examples object is JSON and its keys are not media types)
- GET /zosmf/swmgmt/swi/{system-nickname}/{swi-name} 200: examples object used as one example under application/json (the operation's only produces value)
- POST /zosmf/swmgmt/swi/{system-nickname}/{swi-name}/csiquery 202: examples object used as one example under application/json (produces was absent; application/json was inferred because the examples object is JSON and its keys are not media types)
- POST /zosmf/swmgmt/swi/{system-nickname}/{swi-name}/datasets 202: examples object used as one example under application/json (produces was absent; application/json was inferred because the examples object is JSON and its keys are not media types)
- POST /zosmf/swmgmt/swi/{system-nickname}/{swi-name}/deltempcatalias 202: examples object used as one example under application/json (produces was absent; application/json was inferred because the examples object is JSON and its keys are not media types)
- POST /zosmf/swmgmt/swi/{system-nickname}/{swi-name}/export 202: examples object used as one example under application/json (the operation's only produces value)
- POST /zosmf/swmgmt/swi/{system-nickname}/{swi-name}/missingcriticalupdates 202: examples object used as one example under application/json (produces was absent; application/json was inferred because the examples object is JSON and its keys are not media types)
- POST /zosmf/swmgmt/swi/{system-nickname}/{swi-name}/missingfixcatupdates 202: examples object used as one example under application/json (produces was absent; application/json was inferred because the examples object is JSON and its keys are not media types)
- PUT /zosmf/swmgmt/swi/{system-nickname}/{swi-name}/products 202: examples object used as one example under application/json (produces was absent; application/json was inferred because the examples object is JSON and its keys are not media types)
- POST /zosmf/swmgmt/swi/{system-nickname}/{swi-name}/softwareupdatesearch 202: examples object used as one example under application/json (produces was absent; application/json was inferred because the examples object is JSON and its keys are not media types)
- GET /zosmf/swmgmt/swi/{system-nickname}/{swi-name}/swupdate 200: examples object used as one example under application/json (the operation's only produces value)
- POST /zosmf/swmgmt/swi/{system-nickname}/{swi-name}/swupdate 202: examples object used as one example under application/json (produces was absent; application/json was inferred because the examples object is JSON and its keys are not media types)
- PUT /zosmf/swmgmt/swi/{system-nickname}/{swi-name}/swupdate 200: examples object used as one example under application/json (produces was absent; application/json was inferred because the examples object is JSON and its keys are not media types)
- GET /zosmf/swmgmt/swi/{system-nickname}/{swi-name}/swupdate/all 200: examples object used as one example under application/json (the operation's only produces value)
- POST /zosmf/swmgmt/swi/{system-nickname}/{swi-name}/swupdate/cancel 200: examples object used as one example under application/json (produces was absent; application/json was inferred because the examples object is JSON and its keys are not media types)
- POST /zosmf/swmgmt/swi/{system-nickname}/{swi-name}/swupdate/resume 202: examples object used as one example under application/json (produces was absent; application/json was inferred because the examples object is JSON and its keys are not media types)
- POST /zosmf/swmgmt/swupdate/cancel/{processid} 200: examples object used as one example under application/json (produces was absent; application/json was inferred because the examples object is JSON and its keys are not media types)
- POST /zosmf/swmgmt/swupdate/resume/{processid} 202: examples object used as one example under application/json (produces was absent; application/json was inferred because the examples object is JSON and its keys are not media types)
- GET /zosmf/swmgmt/swupdate/{processid} 200: examples object used as one example under application/json (the operation's only produces value)
- PUT /zosmf/swmgmt/swupdate/{processid} 200: examples object used as one example under application/json (produces was absent; application/json was inferred because the examples object is JSON and its keys are not media types)
- POST /zosmf/swmgmt/system/uuid 200: examples object used as one example under application/json (produces was absent; application/json was inferred because the examples object is JSON and its keys are not media types)
- POST /zosmf/swmgmt/system/uuid/{system-nickname} 200: examples object used as one example under application/json (produces was absent; application/json was inferred because the examples object is JSON and its keys are not media types)

### `$ref` with a sibling `description`

OpenAPI 3.0 does not allow keywords beside `$ref`.
Each of these objects became `allOf` with one `$ref`, and the description stayed on the containing schema.

- definitions.Obtain LPAR pool entry request object.properties.lpar-parms -> #/definitions/Obtain LPAR pool entry LPAR parms object
- definitions.Registry instance managed by request object.properties.system -> #/definitions/System request object
- definitions.Create resource pool request object.properties.rdp-storage-pool -> #/definitions/RmStoragePoolRequestDTO
- definitions.Request content for the obtain an ip address request.properties.network-parms -> #/definitions/Network parameters for the obtain an ip address request
- definitions.Response from a test software services template request.properties.registry-info -> #/definitions/Registry information object
- definitions.Response from a test software services template request.properties.workflow-info -> #/definitions/Workflow information object
- definitions.Request content for the create software services template request.properties.template-managed-by -> #/definitions/Template managed by request object
- definitions.Template managed by request object.properties.system -> #/definitions/System request object
- definitions.Request content for the remove a classification rule request.properties.wlm-parms -> #/definitions/WLM parameters for the remove a classification rule request
- definitions.Request content for the run published software services template request.properties.instance-managed-by -> #/definitions/Registry instance managed by request object
- definitions.JSON object that is returned for a list software services instances request.properties.instance-managed-by -> #/definitions/Registry instance managed by request object
- definitions.Response from a get domain request.properties.local-system -> #/definitions/Systems response object
- definitions.Response from a get domain request.properties.domain-managed-by -> #/definitions/Domain managed by response object
- definitions.Published template object.properties.template-managed-by -> #/definitions/Template managed by response object
- definitions.Response from a run published software service template request.properties.registry-info -> #/definitions/Published create instance object
- definitions.Response from a run published software service template request.properties.workflow-info -> #/definitions/Published workflow object
- definitions.Response from a get tenant request.properties.tenant-metering-capping-properties -> #/definitions/Metering and capping response object
- definitions.Response from a get tenant request.properties.tenant-managed-by -> #/definitions/Tenant managed by response object
- definitions.Request content for the add a classification rule request.properties.wlm-parms -> #/definitions/WLM parameters for the add a classification rule request
- definitions.Resource pool managed by response object.properties.system -> #/definitions/Systems response object
- definitions.Request body for the create tenant request.properties.tenant-metering-capping-properties -> #/definitions/Tenant metering and capping properties object
- definitions.Request body for the create tenant request.properties.tenant-managed-by -> #/definitions/Tenant managed by request object
- definitions.Template response object.properties.template-managed-by -> #/definitions/Template managed by response object
- definitions.Request content for the release a port address.properties.network-parms -> #/definitions/Network parameters for the release a port request
- definitions.Request content for the release an ip address.properties.network-parms -> #/definitions/Network parameters for the release an ip address request
- definitions.List tenant response object.properties.tenant-metering-capping-properties -> #/definitions/Tenant metering and capping response object
- definitions.List tenant response object.properties.tenant-managed-by -> #/definitions/Tenant managed by response object
- definitions.Response from a get published prompt-variables request.properties.prompt-variables -> #/definitions/Published standard-prompt-variable object
- definitions.Response from a get published prompt-variables request.properties.composite-prompt-variables -> #/definitions/Published composite-prompt-variable object
- definitions.Response from a get source request.properties.action-definition-file -> #/definitions/Source-info response object
- definitions.Response from a get source request.properties.workflow-definition-file -> #/definitions/Source-info response object
- definitions.Response from a get source request.properties.workflow-variable-input-file -> #/definitions/Source-info response object
- definitions.Response from a get source request.properties.composite-variable-input-file -> #/definitions/Source-info response object
- definitions.Template managed by response object.properties.system -> #/definitions/System response object
- definitions.Response from a get published software services template request.properties.template-managed-by -> #/definitions/Template managed by response object
- definitions.Create domain resource pool request object.properties.rdp-storage-pool -> #/definitions/Create domain resource pool storage pool object
- definitions.Create-instance action request object.properties.instance-managed-by -> #/definitions/Registry instance managed by request object
- definitions.Domain response object.properties.domain-managed-by -> #/definitions/Domain managed by response object
- definitions.Request content for the release a SNA application name.properties.network-parms -> #/definitions/Network parameters for the release a SNA application name request
- definitions.Response from a get prompt variables request.properties.prompt-variables -> #/definitions/Standard-prompt-variable response object
- definitions.Response from a get prompt variables request.properties.composite-prompt-variables -> #/definitions/Composite-prompt-variable response object
- definitions.Request content for the test software services template request.properties.instance-managed-by -> #/definitions/Registry instance managed by request object
- definitions.Request content for the obtain a port request.properties.network-parms -> #/definitions/Network parameters for the obtain a port request
- definitions.Request content for the obtain a SNA application name request.properties.network-parms -> #/definitions/Network parameters for the obtain a SNA application name request
- definitions.Resource pool response object.properties.rdp-managed-by -> #/definitions/Resource pool managed by response object
- definitions.Request content for the update approval request.properties.approve -> #/definitions/List of ObjectIds to Approve or Reject
- definitions.Request content for the update approval request.properties.reject -> #/definitions/List of ObjectIds to Approve or Reject
- definitions.Tenant managed by request object.properties.system -> #/definitions/Systems request object
- definitions.Domain managed by response object.properties.system -> #/definitions/Systems response object
- definitions.Release LPAR pool entry request object.properties.lpar-parms -> #/definitions/Release LPAR pool entry LPAR parms object
- definitions.Response from a get software services template request.properties.security-wf-info -> #/definitions/Security workflow info object
- definitions.Response from a get software services template request.properties.template-managed-by -> #/definitions/Template managed by response object
- definitions.Tenant managed by response object.properties.system -> #/definitions/Systems response object
- definitions.Response from a list domains request.properties.local-system -> #/definitions/Systems response object
- definitions.Update-instance action request object.properties.instance-managed-by -> #/definitions/Registry instance managed by request object

### Component names

OpenAPI 3.0 component names must match `^[A-Za-z0-9._-]+$`.
Definition names that do not match were rewritten. `$ref` values point at the new names.
The captured name is kept on `x-ibm-original-name`.
Names that already matched were not changed. No two captured names sanitized to the same name.

- `Action response object` -> `Action_response_object`
- `Approval response object` -> `Approval_response_object`
- `Composite child registry information object` -> `Composite_child_registry_information_object`
- `Composite child response object` -> `Composite_child_response_object`
- `Composite template response object` -> `Composite_template_response_object`
- `Composite-affected response object` -> `Composite-affected_response_object`
- `Composite-definition request object` -> `Composite-definition_request_object`
- `Composite-definition response object` -> `Composite-definition_response_object`
- `Composite-instance data response object` -> `Composite-instance_data_response_object`
- `Composite-prompt-variable response object` -> `Composite-prompt-variable_response_object`
- `Connector request object` -> `Connector_request_object`
- `Connector response object` -> `Connector_response_object`
- `Content for the create or update system variables request` -> `Content_for_the_create_or_update_system_variables_request`
- `Create LPAR pool entry request object` -> `Create_LPAR_pool_entry_request_object`
- `Create LPAR pool entry response object` -> `Create_LPAR_pool_entry_response_object`
- `Create domain resource pool data set attributes` -> `Create_domain_resource_pool_data_set_attributes`
- `Create domain resource pool request object` -> `Create_domain_resource_pool_request_object`
- `Create domain resource pool response object` -> `Create_domain_resource_pool_response_object`
- `Create domain resource pool storage pool object` -> `Create_domain_resource_pool_storage_pool_object`
- `Create domain resource pool systems object` -> `Create_domain_resource_pool_systems_object`
- `Create rdp systems response object` -> `Create_rdp_systems_response_object`
- `Create resource pool request object` -> `Create_resource_pool_request_object`
- `Create resource pool response object` -> `Create_resource_pool_response_object`
- `Create-instance action request object` -> `Create-instance_action_request_object`
- `Create-instance prompt-variables request object` -> `Create-instance_prompt-variables_request_object`
- `Create-instance variable request object` -> `Create-instance_variable_request_object`
- `Data set attributes` -> `Data_set_attributes`
- `Data set attributes response` -> `Data_set_attributes_response`
- `Domain history entry response object` -> `Domain_history_entry_response_object`
- `Domain history response object` -> `Domain_history_response_object`
- `Domain managed by response object` -> `Domain_managed_by_response_object`
- `Domain response object` -> `Domain_response_object`
- `Get LPAR pool entry response object` -> `Get_LPAR_pool_entry_response_object`
- `Get key-value variables request` -> `Get_key-value_variables_request`
- `Get variables request: Format of the variables object` -> `Get_variables_request_Format_of_the_variables_object`
- `Input object of a security action for an array of security resources` -> `Input_object_of_a_security_action_for_an_array_of_security_resources`
- `Input object of a security resource` -> `Input_object_of_a_security_resource`
- `Input-variable request object` -> `Input-variable_request_object`
- `JSON object that is returned for a get actions request` -> `JSON_object_that_is_returned_for_a_get_actions_request`
- `JSON object that is returned for a get software services instance property request` -> `JSON_object_that_is_returned_for_a_get_software_services_instance_property_request`
- `JSON object that is returned for a list actions request` -> `JSON_object_that_is_returned_for_a_list_actions_request`
- `JSON object that is returned for a list software services instances request` -> `JSON_object_that_is_returned_for_a_list_software_services_instances_request`
- `Json object of a notification received by the current user` -> `Json_object_of_a_notification_received_by_the_current_user`
- `List LPAR pool entries entry object` -> `List_LPAR_pool_entries_entry_object`
- `List LPAR pool entries response object` -> `List_LPAR_pool_entries_response_object`
- `List approvals response object` -> `List_approvals_response_object`
- `List of ObjectIds to Approve or Reject` -> `List_of_ObjectIds_to_Approve_or_Reject`
- `List of create resource pool request object` -> `List_of_create_resource_pool_request_object`
- `List tenant response object` -> `List_tenant_response_object`
- `List-instance-actions action response object` -> `List-instance-actions_action_response_object`
- `Metering and capping response object` -> `Metering_and_capping_response_object`
- `Modify LPAR pool entry request object` -> `Modify_LPAR_pool_entry_request_object`
- `Network parameters for the obtain a SNA application name request` -> `Network_parameters_for_the_obtain_a_SNA_application_name_request`
- `Network parameters for the obtain a port request` -> `Network_parameters_for_the_obtain_a_port_request`
- `Network parameters for the obtain an ip address request` -> `Network_parameters_for_the_obtain_an_ip_address_request`
- `Network parameters for the release a SNA application name request` -> `Network_parameters_for_the_release_a_SNA_application_name_request`
- `Network parameters for the release a port request` -> `Network_parameters_for_the_release_a_port_request`
- `Network parameters for the release an ip address request` -> `Network_parameters_for_the_release_an_ip_address_request`
- `Obtain LPAR pool entry LPAR parms object` -> `Obtain_LPAR_pool_entry_LPAR_parms_object`
- `Obtain LPAR pool entry request object` -> `Obtain_LPAR_pool_entry_request_object`
- `Obtain LPAR pool entry response object` -> `Obtain_LPAR_pool_entry_response_object`
- `Output object of a security action for an array of security resources` -> `Output_object_of_a_security_action_for_an_array_of_security_resources`
- `Output object of a security resource` -> `Output_object_of_a_security_resource`
- `Output object of an error response` -> `Output_object_of_an_error_response`
- `Prompt-variable response object` -> `Prompt-variable_response_object`
- `Prompt-variables response object` -> `Prompt-variables_response_object`
- `Published RunAsUser object` -> `Published_RunAsUser_object`
- `Published SAF-resource object` -> `Published_SAF-resource_object`
- `Published action object` -> `Published_action_object`
- `Published approval object` -> `Published_approval_object`
- `Published composite child object` -> `Published_composite_child_object`
- `Published composite data object` -> `Published_composite_data_object`
- `Published composite template object` -> `Published_composite_template_object`
- `Published composite-prompt-variable object` -> `Published_composite-prompt-variable_object`
- `Published connector object` -> `Published_connector_object`
- `Published create instance object` -> `Published_create_instance_object`
- `Published input variable object` -> `Published_input_variable_object`
- `Published prompt-variable object` -> `Published_prompt-variable_object`
- `Published standard-prompt-variable object` -> `Published_standard-prompt-variable_object`
- `Published template object` -> `Published_template_object`
- `Published variable object` -> `Published_variable_object`
- `Published workflow object` -> `Published_workflow_object`
- `Registry information object` -> `Registry_information_object`
- `Registry instance managed by request object` -> `Registry_instance_managed_by_request_object`
- `Release LPAR pool entry LPAR parms object` -> `Release_LPAR_pool_entry_LPAR_parms_object`
- `Release LPAR pool entry request object` -> `Release_LPAR_pool_entry_request_object`
- `Request body for the add tenant consumer request` -> `Request_body_for_the_add_tenant_consumer_request`
- `Request body for the add tenant description request` -> `Request_body_for_the_add_tenant_description_request`
- `Request body for the add tenant group request body` -> `Request_body_for_the_add_tenant_group_request_body`
- `Request body for the create tenant request` -> `Request_body_for_the_create_tenant_request`
- `Request body for the remove tenant consumer request` -> `Request_body_for_the_remove_tenant_consumer_request`
- `Request body for the remove tenant group request body` -> `Request_body_for_the_remove_tenant_group_request_body`
- `Request body for the update tenant state request` -> `Request_body_for_the_update_tenant_state_request`
- `Request body to associate template to domain shared rdp` -> `Request_body_to_associate_template_to_domain_shared_rdp`
- `Request body to associate template to tenant shared rdp` -> `Request_body_to_associate_template_to_tenant_shared_rdp`
- `Request body to remove template from domain shared rdp` -> `Request_body_to_remove_template_from_domain_shared_rdp`
- `Request body to remove template from tenant shared rdp` -> `Request_body_to_remove_template_from_tenant_shared_rdp`
- `Request content for security resource file validation request` -> `Request_content_for_security_resource_file_validation_request`
- `Request content for the add a classification rule request` -> `Request_content_for_the_add_a_classification_rule_request`
- `Request content for the add approval request` -> `Request_content_for_the_add_approval_request`
- `Request content for the approve template request` -> `Request_content_for_the_approve_template_request`
- `Request content for the assign tenant CPU capping request` -> `Request_content_for_the_assign_tenant_CPU_capping_request`
- `Request content for the assign tenant memory capping request` -> `Request_content_for_the_assign_tenant_memory_capping_request`
- `Request content for the assign tenant solution id request` -> `Request_content_for_the_assign_tenant_solution_id_request`
- `Request content for the create software services instance request` -> `Request_content_for_the_create_software_services_instance_request`
- `Request content for the create software services template request` -> `Request_content_for_the_create_software_services_template_request`
- `Request content for the create unique variable names request` -> `Request_content_for_the_create_unique_variable_names_request`
- `Request content for the create variable name request` -> `Request_content_for_the_create_variable_name_request`
- `Request content for the create-based-on request` -> `Request_content_for_the_create-based-on_request`
- `Request content for the create-new-version request` -> `Request_content_for_the_create-new-version_request`
- `Request content for the export system variables request` -> `Request_content_for_the_export_system_variables_request`
- `Request content for the import system variables request` -> `Request_content_for_the_import_system_variables_request`
- `Request content for the obtain a SNA application name request` -> `Request_content_for_the_obtain_a_SNA_application_name_request`
- `Request content for the obtain a port request` -> `Request_content_for_the_obtain_a_port_request`
- `Request content for the obtain an ip address request` -> `Request_content_for_the_obtain_an_ip_address_request`
- `Request content for the perform action software services instance request` -> `Request_content_for_the_perform_action_software_services_instance_request`
- `Request content for the publish software services template request` -> `Request_content_for_the_publish_software_services_template_request`
- `Request content for the reject software services template request` -> `Request_content_for_the_reject_software_services_template_request`
- `Request content for the release a SNA application name` -> `Request_content_for_the_release_a_SNA_application_name`
- `Request content for the release a port address` -> `Request_content_for_the_release_a_port_address`
- `Request content for the release an ip address` -> `Request_content_for_the_release_an_ip_address`
- `Request content for the remove a classification rule request` -> `Request_content_for_the_remove_a_classification_rule_request`
- `Request content for the run published software services template request` -> `Request_content_for_the_run_published_software_services_template_request`
- `Request content for the test software services template request` -> `Request_content_for_the_test_software_services_template_request`
- `Request content for the update approval request` -> `Request_content_for_the_update_approval_request`
- `Request content for the update published software services template request` -> `Request_content_for_the_update_published_software_services_template_request`
- `Request content for the update software services instance request` -> `Request_content_for_the_update_software_services_instance_request`
- `Request content for the update software services instance variables request` -> `Request_content_for_the_update_software_services_instance_variables_request`
- `Request content for the update software services template request` -> `Request_content_for_the_update_software_services_template_request`
- `Resource pool history entry response object` -> `Resource_pool_history_entry_response_object`
- `Resource pool history response object` -> `Resource_pool_history_response_object`
- `Resource pool managed by response object` -> `Resource_pool_managed_by_response_object`
- `Resource pool response object` -> `Resource_pool_response_object`
- `Response body for the create tenant request` -> `Response_body_for_the_create_tenant_request`
- `Response body for the do action request` -> `Response_body_for_the_do_action_request`
- `Response content for add portable software instance` -> `Response_content_for_add_portable_software_instance`
- `Response content for cancel software update for a software instance` -> `Response_content_for_cancel_software_update_for_a_software_instance`
- `Response content for copy software update` -> `Response_content_for_copy_software_update`
- `Response content for csi query` -> `Response_content_for_csi_query`
- `Response content for deploy software instance` -> `Response_content_for_deploy_software_instance`
- `Response content for export software instance` -> `Response_content_for_export_software_instance`
- `Response content for export status` -> `Response_content_for_export_status`
- `Response content for get add status` -> `Response_content_for_get_add_status`
- `Response content for get all of the notifications received by the current user` -> `Response_content_for_get_all_of_the_notifications_received_by_the_current_user`
- `Response content for get csi query status` -> `Response_content_for_get_csi_query_status`
- `Response content for get delete temporary catalog alias status` -> `Response_content_for_get_delete_temporary_catalog_alias_status`
- `Response content for get deploy software instance status` -> `Response_content_for_get_deploy_software_instance_status`
- `Response content for get list data sets status` -> `Response_content_for_get_list_data_sets_status`
- `Response content for get missing critical updates status` -> `Response_content_for_get_missing_critical_updates_status`
- `Response content for get missing fixcat updates status` -> `Response_content_for_get_missing_fixcat_updates_status`
- `Response content for get portable software instance` -> `Response_content_for_get_portable_software_instance`
- `Response content for get portable software instances` -> `Response_content_for_get_portable_software_instances`
- `Response content for get software instance` -> `Response_content_for_get_software_instance`
- `Response content for get software instance load products status` -> `Response_content_for_get_software_instance_load_products_status`
- `Response content for get software instances` -> `Response_content_for_get_software_instances`
- `Response content for get software update search status` -> `Response_content_for_get_software_update_search_status`
- `Response content for get software update status` -> `Response_content_for_get_software_update_status`
- `Response content for load software instance products` -> `Response_content_for_load_software_instance_products`
- `Response content for resume software update for a software instance` -> `Response_content_for_resume_software_update_for_a_software_instance`
- `Response content for retrieve the host z/OS system UUID` -> `Response_content_for_retrieve_the_host_z_OS_system_UUID`
- `Response content for retrieve the z/OS system UUID` -> `Response_content_for_retrieve_the_z_OS_system_UUID`
- `Response content for software instance csi query` -> `Response_content_for_software_instance_csi_query`
- `Response content for software instance delete temp cat alias` -> `Response_content_for_software_instance_delete_temp_cat_alias`
- `Response content for software instance list data sets` -> `Response_content_for_software_instance_list_data_sets`
- `Response content for software instance missing critical updates` -> `Response_content_for_software_instance_missing_critical_updates`
- `Response content for software instance missing fixcat updates` -> `Response_content_for_software_instance_missing_fixcat_updates`
- `Response content for software instance software update search` -> `Response_content_for_software_instance_software_update_search`
- `Response content for start software update for a software instance` -> `Response_content_for_start_software_update_for_a_software_instance`
- `Response content for system validation` -> `Response_content_for_system_validation`
- `Response content for the retrieve zOSMF information` -> `Response_content_for_the_retrieve_zOSMF_information`
- `Response content for the send notification` -> `Response_content_for_the_send_notification`
- `Response from a create software services instance request` -> `Response_from_a_create_software_services_instance_request`
- `Response from a create software services template request` -> `Response_from_a_create_software_services_template_request`
- `Response from a create unique variable names request` -> `Response_from_a_create_unique_variable_names_request`
- `Response from a create variable name request` -> `Response_from_a_create_variable_name_request`
- `Response from a create-new-version request` -> `Response_from_a_create-new-version_request`
- `Response from a get approval request` -> `Response_from_a_get_approval_request`
- `Response from a get domain request` -> `Response_from_a_get_domain_request`
- `Response from a get prompt variables request` -> `Response_from_a_get_prompt_variables_request`
- `Response from a get published prompt-variables request` -> `Response_from_a_get_published_prompt-variables_request`
- `Response from a get published software services template request` -> `Response_from_a_get_published_software_services_template_request`
- `Response from a get security configuration request` -> `Response_from_a_get_security_configuration_request`
- `Response from a get security processing technique request` -> `Response_from_a_get_security_processing_technique_request`
- `Response from a get software services template request` -> `Response_from_a_get_software_services_template_request`
- `Response from a get source request` -> `Response_from_a_get_source_request`
- `Response from a get tenant request` -> `Response_from_a_get_tenant_request`
- `Response from a list SSINs request` -> `Response_from_a_list_SSINs_request`
- `Response from a list approvals request` -> `Response_from_a_list_approvals_request`
- `Response from a list domains request` -> `Response_from_a_list_domains_request`
- `Response from a list published software services templates request` -> `Response_from_a_list_published_software_services_templates_request`
- `Response from a list resource pools request` -> `Response_from_a_list_resource_pools_request`
- `Response from a list software services templates request` -> `Response_from_a_list_software_services_templates_request`
- `Response from a list template resource pools request` -> `Response_from_a_list_template_resource_pools_request`
- `Response from a list tenants request` -> `Response_from_a_list_tenants_request`
- `Response from a run published software service template request` -> `Response_from_a_run_published_software_service_template_request`
- `Response from a successful create-based-on request` -> `Response_from_a_successful_create-based-on_request`
- `Response from a test software services template request` -> `Response_from_a_test_software_services_template_request`
- `Response from add a classification rule request` -> `Response_from_add_a_classification_rule_request`
- `Response from an add approval request` -> `Response_from_an_add_approval_request`
- `Response from obtain an ip address request` -> `Response_from_obtain_an_ip_address_request`
- `Response from release a port address request` -> `Response_from_release_a_port_address_request`
- `Response from the archive template request` -> `Response_from_the_archive_template_request`
- `Response from the delete software services template request` -> `Response_from_the_delete_software_services_template_request`
- `Response from the publish software services template request` -> `Response_from_the_publish_software_services_template_request`
- `RunAsUser response object` -> `RunAsUser_response_object`
- `Runtime properties request object` -> `Runtime_properties_request_object`
- `SAF-resource object` -> `SAF-resource_object`
- `SAF-resource object1` -> `SAF-resource_object1`
- `Security Resources response object` -> `Security_Resources_response_object`
- `Security Validation Item response object` -> `Security_Validation_Item_response_object`
- `Security workflow info object` -> `Security_workflow_info_object`
- `Source-info response object` -> `Source-info_response_object`
- `Standard-prompt-variable response object` -> `Standard-prompt-variable_response_object`
- `Storage pool response` -> `Storage_pool_response`
- `System for the obtain an ip address request` -> `System_for_the_obtain_an_ip_address_request`
- `System for the obtain port request` -> `System_for_the_obtain_port_request`
- `System for the release an ip address request` -> `System_for_the_release_an_ip_address_request`
- `System for the release port request` -> `System_for_the_release_port_request`
- `System request object` -> `System_request_object`
- `System response object` -> `System_response_object`
- `System variables object` -> `System_variables_object`
- `Systems request object` -> `Systems_request_object`
- `Systems response object` -> `Systems_response_object`
- `Template managed by request object` -> `Template_managed_by_request_object`
- `Template managed by response object` -> `Template_managed_by_response_object`
- `Template plugin object` -> `Template_plugin_object`
- `Template response object` -> `Template_response_object`
- `Template single validation result object` -> `Template_single_validation_result_object`
- `Template system validation results object` -> `Template_system_validation_results_object`
- `Tenant history entry response object` -> `Tenant_history_entry_response_object`
- `Tenant history response object` -> `Tenant_history_response_object`
- `Tenant managed by request object` -> `Tenant_managed_by_request_object`
- `Tenant managed by response object` -> `Tenant_managed_by_response_object`
- `Tenant metering and capping properties object` -> `Tenant_metering_and_capping_properties_object`
- `Tenant metering and capping response object` -> `Tenant_metering_and_capping_response_object`
- `Tenant template object` -> `Tenant_template_object`
- `Update-instance action request object` -> `Update-instance_action_request_object`
- `Update-instance prompt-variable request object` -> `Update-instance_prompt-variable_request_object`
- `Update-instance variable request object` -> `Update-instance_variable_request_object`
- `Variable request object` -> `Variable_request_object`
- `Variable response object` -> `Variable_response_object`
- `WLM parameters for the add a classification rule request` -> `WLM_parameters_for_the_add_a_classification_rule_request`
- `WLM parameters for the remove a classification rule request` -> `WLM_parameters_for_the_remove_a_classification_rule_request`
- `Workflow information object` -> `Workflow_information_object`
- `z/OS NJE node object` -> `z_OS_NJE_node_object`
- `z/OS volume object` -> `z_OS_volume_object`

### `Authorization` header parameter

OpenAPI 3.0 says a header parameter named `Authorization`, `Accept`, or `Content-Type` is ignored.
`POST /zosmf/services/authenticate` declared a required header parameter named `Authorization` for Basic authentication.
That parameter was not copied. The basic auth security scheme represents it.

- POST /zosmf/services/authenticate

### `collectionFormat: multi`

Swagger 2 `collectionFormat: multi` is not an OpenAPI 3.0 keyword.
It was replaced with `style: form` and `explode: true`, which is the OpenAPI 3.0 form for repeating a query parameter.

- GET /zosmf/services/systems/v1/validation/plex parameter validationType
- GET /zosmf/services/systems/v1/validation/system parameter system
- GET /zosmf/services/systems/v1/validation/system parameter validationType
- GET /zosmf/variables/rest/1.0/systems/{system-id} parameter var-name

### Request body with no `consumes`

OpenAPI 3.0 needs a media type to carry a request body schema.
These operations have a JSON schema body and no `consumes` array in the captured document.
`application/json` was used. That media type was not declared on the operation. It is an inference from the JSON schema and, where present, the JSON example.
Operations that declared `consumes` keep those media types, including `PUT /zosmf/restjobs/jobs` (`text/plain`, `application/json`, `application/octet-stream`).

- POST /zosmf/compliance/rest/v1/facts
- POST /zosmf/notifications/new
- POST /zosmf/provisioning/rest/1.0/scc/{object_id}/actions/create_new_version
- POST /zosmf/provisioning/rest/1.0/scc/{object_id}/actions/publish
- POST /zosmf/resource-mgmt/rest/1.0/rdp/lpar/actions/release
- POST /zosmf/resource-mgmt/rest/1.0/rdp/network/ip/actions/release
- POST /zosmf/resource-mgmt/rest/1.0/rdp/network/port/actions/release
- POST /zosmf/resource-mgmt/rest/1.0/rdp/network/snaapplname/actions/release
- POST /zosmf/resource-mgmt/rest/1.0/rdp/wlm/clrule/actions/remove
- DELETE /zosmf/resource-mgmt/rest/1.0/rdp/{rdp-id}/lpar/{lpar-pool-id}
- POST /zosmf/resource-mgmt/rest/1.0/tenants/{tenant-id}/state/actions/update
- PUT /zosmf/restjobs/jobs/{correlator}
- PUT /zosmf/services/authenticate
- POST /zosmf/swmgmt/csi/csiquery/{csi-data-set-name}
- POST /zosmf/swmgmt/dep
- POST /zosmf/swmgmt/pswi
- POST /zosmf/swmgmt/swi
- PUT /zosmf/swmgmt/swi/{swi-uuid}
- POST /zosmf/swmgmt/swi/{swi-uuid}/csiquery
- POST /zosmf/swmgmt/swi/{swi-uuid}/datasets
- POST /zosmf/swmgmt/swi/{swi-uuid}/deltempcatalias
- POST /zosmf/swmgmt/swi/{swi-uuid}/missingcriticalupdates
- POST /zosmf/swmgmt/swi/{swi-uuid}/missingfixcatupdates
- PUT /zosmf/swmgmt/swi/{swi-uuid}/products
- POST /zosmf/swmgmt/swi/{swi-uuid}/softwareupdatesearch
- POST /zosmf/swmgmt/swi/{swi-uuid}/swupdate
- POST /zosmf/swmgmt/swi/{swi-uuid}/swupdate/resume
- PUT /zosmf/swmgmt/swi/{system-nickname}/{swi-name}
- POST /zosmf/swmgmt/swi/{system-nickname}/{swi-name}/csiquery
- POST /zosmf/swmgmt/swi/{system-nickname}/{swi-name}/datasets
- POST /zosmf/swmgmt/swi/{system-nickname}/{swi-name}/deltempcatalias
- POST /zosmf/swmgmt/swi/{system-nickname}/{swi-name}/missingcriticalupdates
- POST /zosmf/swmgmt/swi/{system-nickname}/{swi-name}/missingfixcatupdates
- PUT /zosmf/swmgmt/swi/{system-nickname}/{swi-name}/products
- POST /zosmf/swmgmt/swi/{system-nickname}/{swi-name}/softwareupdatesearch
- POST /zosmf/swmgmt/swi/{system-nickname}/{swi-name}/swupdate
- POST /zosmf/swmgmt/swi/{system-nickname}/{swi-name}/swupdate/resume
- POST /zosmf/swmgmt/swupdate/resume/{processid}
- POST /zosmf/swmgmt/system/uuid/{system-nickname}
- POST /zosmf/workflow/rest/{version}/workflows
- PUT /zosmf/workflow/rest/{version}/workflows/{workflowKey}/operations/start

### Response schema with no `produces` and no media type on the example

- POST /zosmf/swmgmt/csi/csiquery/{csi-data-set-name} 202 (produces was absent; application/json was inferred because the examples object is JSON and its keys are not media types)
- POST /zosmf/swmgmt/swi/{swi-uuid}/csiquery 202 (produces was absent; application/json was inferred because the examples object is JSON and its keys are not media types)
- POST /zosmf/swmgmt/swi/{swi-uuid}/datasets 202 (produces was absent; application/json was inferred because the examples object is JSON and its keys are not media types)
- POST /zosmf/swmgmt/swi/{swi-uuid}/deltempcatalias 202 (produces was absent; application/json was inferred because the examples object is JSON and its keys are not media types)
- POST /zosmf/swmgmt/swi/{swi-uuid}/missingcriticalupdates 202 (produces was absent; application/json was inferred because the examples object is JSON and its keys are not media types)
- POST /zosmf/swmgmt/swi/{swi-uuid}/missingfixcatupdates 202 (produces was absent; application/json was inferred because the examples object is JSON and its keys are not media types)
- PUT /zosmf/swmgmt/swi/{swi-uuid}/products 202 (produces was absent; application/json was inferred because the examples object is JSON and its keys are not media types)
- POST /zosmf/swmgmt/swi/{swi-uuid}/softwareupdatesearch 202 (produces was absent; application/json was inferred because the examples object is JSON and its keys are not media types)
- POST /zosmf/swmgmt/swi/{swi-uuid}/swupdate 202 (produces was absent; application/json was inferred because the examples object is JSON and its keys are not media types)
- PUT /zosmf/swmgmt/swi/{swi-uuid}/swupdate 200 (produces was absent; application/json was inferred because the examples object is JSON and its keys are not media types)
- POST /zosmf/swmgmt/swi/{swi-uuid}/swupdate/cancel 200 (produces was absent; application/json was inferred because the examples object is JSON and its keys are not media types)
- POST /zosmf/swmgmt/swi/{swi-uuid}/swupdate/resume 202 (produces was absent; application/json was inferred because the examples object is JSON and its keys are not media types)
- POST /zosmf/swmgmt/swi/{system-nickname}/{swi-name}/csiquery 202 (produces was absent; application/json was inferred because the examples object is JSON and its keys are not media types)
- POST /zosmf/swmgmt/swi/{system-nickname}/{swi-name}/datasets 202 (produces was absent; application/json was inferred because the examples object is JSON and its keys are not media types)
- POST /zosmf/swmgmt/swi/{system-nickname}/{swi-name}/deltempcatalias 202 (produces was absent; application/json was inferred because the examples object is JSON and its keys are not media types)
- POST /zosmf/swmgmt/swi/{system-nickname}/{swi-name}/missingcriticalupdates 202 (produces was absent; application/json was inferred because the examples object is JSON and its keys are not media types)
- POST /zosmf/swmgmt/swi/{system-nickname}/{swi-name}/missingfixcatupdates 202 (produces was absent; application/json was inferred because the examples object is JSON and its keys are not media types)
- PUT /zosmf/swmgmt/swi/{system-nickname}/{swi-name}/products 202 (produces was absent; application/json was inferred because the examples object is JSON and its keys are not media types)
- POST /zosmf/swmgmt/swi/{system-nickname}/{swi-name}/softwareupdatesearch 202 (produces was absent; application/json was inferred because the examples object is JSON and its keys are not media types)
- POST /zosmf/swmgmt/swi/{system-nickname}/{swi-name}/swupdate 202 (produces was absent; application/json was inferred because the examples object is JSON and its keys are not media types)
- PUT /zosmf/swmgmt/swi/{system-nickname}/{swi-name}/swupdate 200 (produces was absent; application/json was inferred because the examples object is JSON and its keys are not media types)
- POST /zosmf/swmgmt/swi/{system-nickname}/{swi-name}/swupdate/cancel 200 (produces was absent; application/json was inferred because the examples object is JSON and its keys are not media types)
- POST /zosmf/swmgmt/swi/{system-nickname}/{swi-name}/swupdate/resume 202 (produces was absent; application/json was inferred because the examples object is JSON and its keys are not media types)
- POST /zosmf/swmgmt/swupdate/cancel/{processid} 200 (produces was absent; application/json was inferred because the examples object is JSON and its keys are not media types)
- POST /zosmf/swmgmt/swupdate/resume/{processid} 202 (produces was absent; application/json was inferred because the examples object is JSON and its keys are not media types)
- PUT /zosmf/swmgmt/swupdate/{processid} 200 (produces was absent; application/json was inferred because the examples object is JSON and its keys are not media types)
- POST /zosmf/swmgmt/system/uuid 200 (produces was absent; application/json was inferred because the examples object is JSON and its keys are not media types)
- POST /zosmf/swmgmt/system/uuid/{system-nickname} 200 (produces was absent; application/json was inferred because the examples object is JSON and its keys are not media types)

## Additions

### `X-CSRF-ZOSMF-HEADER` required on every path

The captured parameter `XCSRFZOSMFHEADER` is `required: false`. Its description says the header is required for browser and non-browser applications.
IBM's z/OS 3.1.0 page "Using the z/OSMF REST services" says to send `X-CSRF-ZOSMF-HEADER` on cross-site requests, set to any value or an empty string.
The same release's IZUPRMxx page says `CSRF_SWITCH` defaults to `ON`.
The component in every service file is `required: true`.
It is a path-item parameter, so it applies to every method.
Operation-level `$ref`s to the captured parameter were removed where they already existed, so the header is not declared twice: 3 removal(s).
The captured parameter was present only on the three `/zosmf/services/authenticate` methods. The other operations did not list it.
https://www.ibm.com/docs/en/zos/3.1.0?topic=guide-using-zosmf-rest-services
https://www.ibm.com/docs/en/zos/3.1.0?topic=system-izuprmxx-reference-information

### HTTP Basic security scheme

The captured document has no `securityDefinitions` and no root `security`.
Each service file defines `basicAuth` (`type: http`, `scheme: basic`) and sets it as the root security requirement.
IBM documents Basic authentication, client certificates, and token cookies. Only Basic authentication is a security scheme in these files. See the scheme description.
https://www.ibm.com/docs/en/zos/3.1.0?topic=guide-using-zosmf-rest-services

### Server URL template

Each service file uses `https://{host}:{port}`.
`host` defaults to `zosmf.example.com`, a placeholder.
`port` defaults to `443` because the z/OS 3.1.0 IZUPRMxx documentation says that is the `HTTP_SSL_PORT` default. A site can override it. The default is not a claim about the system that served the captured document.
No `basePath` variable was added. The captured swagger has no `basePath`, and the paths already start with `/zosmf`.
Zowe API Mediation Layer documentation shows a gateway prefix that depends on the site, and the documented examples are not one string. That prefix is not encoded in the server URL. See AGENTS.md.
https://www.ibm.com/docs/en/zos/3.1.0?topic=system-izuprmxx-reference-information
https://docs.zowe.org/v3.5.x/whats-new/breaking-changes-v3/
https://docs.zowe.org/v2.15.x/user-guide/cli-using-integrating-apiml/
https://docs.zowe.org/v3.4.x/extend/extend-apiml/implementing-routing-to-the-api-gateway/

### Tag descriptions and missing tag declarations

The captured `tags` array has 19 entries, and every description is empty.
Two tags are used on operations and are not in that array: `Console Services APIs` and `AMS APIs (IDCAMS)`.
Each service file declares its tag and says that the captured array did not describe it.
The description does not invent an IBM summary. Operation summaries stay on the operations.
Where the captured tag has `externalDocs.url`, that object is copied onto the service-file tag.
Those URLs name a documentation edition in the path. That is the captured link, not a product version for the system that served the document.

### Tag `externalDocs` without a URL

OpenAPI requires `externalDocs.url`. A captured tag object that has `externalDocs` and no `url` cannot be copied as-is.

- System Validation APIs: captured externalDocs has no url (description 'System table status validation'). It was not copied.

## Structural conversions

These are Swagger 2 to OpenAPI 3.0 moves, not captured-document defects.

- Per-operation `schemes: [https]` was dropped on 39 operations. The captured root `schemes` value is `https`, and OpenAPI 3.0 uses `servers`. No operation declared a different scheme.
- Root `x-ibm-services` and root `schemes` stay on the captured JSON. They are not repeated in the service files.
- Body parameters became `requestBody`. Query, path, and header parameters moved `type` and related keywords under `schema`.
- Response `schema`, `produces`, and `examples` became `content`.
- Response headers moved `type` under `schema`. The captured headers only had `description` and `type`.
- `#/definitions/...` and `#/parameters/...` became `#/components/schemas/...` and `#/components/parameters/...`.
- A schema used by more than one tag is copied into each of those service files so each file is self-contained.
- Definitions that no operation reaches are not copied into a service file. They remain in the captured JSON. They are listed under unexpected findings if any were detected.

## Observed and not changed

- `PUT /zosmf/restfiles/ams` has no `operationId`. OpenAPI does not require one, so none was invented.
- `GET /zosmf/restfiles/ds` marks query parameter `dslevel` required. Its description says either `dslevel` or `volser` must be specified. Both texts were left as captured.
- `info.version` remains `1.0.0` on the captured document and on the service files. It is not used as a z/OSMF product version.
- The captured `DELETE /zosmf/services/authenticate` description says the request cookie must include `LtpaToken2` and/or `jwtToken`. Cookie schemes were not added.
- Some operations declare `consumes: [application/json]` and have no body parameter. No request body was added.

- POST /zosmf/provisioning/rest/1.0/scr/{object-id}/actions/{action-id}/resume-workflow: consumes ['application/json'] and no body parameter. No request body was added.
- POST /zosmf/provisioning/rest/1.0/scr/{object-id}/actions/{action-id}/retry-workflow: consumes ['application/json'] and no body parameter. No request body was added.
- POST /zosmf/provisioning/rest/1.0/scr/{object-id}/resume-workflow: consumes ['application/json'] and no body parameter. No request body was added.
- POST /zosmf/provisioning/rest/1.0/scr/{object-id}/retry-workflow: consumes ['application/json'] and no body parameter. No request body was added.
- DELETE /zosmf/resource-mgmt/rest/1.0/domains/{domain-id}/rdp/{rdp-id}: consumes ['application/json'] and no body parameter. No request body was added.
- POST /zosmf/resource-mgmt/rest/1.0/tenants/{tenant-id}/actions/disable-cpu-capping: consumes ['application/json'] and no body parameter. No request body was added.
- POST /zosmf/resource-mgmt/rest/1.0/tenants/{tenant-id}/actions/disable-memory-capping: consumes ['application/json'] and no body parameter. No request body was added.
- POST /zosmf/resource-mgmt/rest/1.0/tenants/{tenant-id}/actions/disable-metering: consumes ['application/json'] and no body parameter. No request body was added.
- POST /zosmf/resource-mgmt/rest/1.0/tenants/{tenant-id}/actions/enable-cpu-capping: consumes ['application/json'] and no body parameter. No request body was added.
- POST /zosmf/resource-mgmt/rest/1.0/tenants/{tenant-id}/actions/enable-memory-capping: consumes ['application/json'] and no body parameter. No request body was added.
- POST /zosmf/resource-mgmt/rest/1.0/tenants/{tenant-id}/actions/enable-metering: consumes ['application/json'] and no body parameter. No request body was added.
- DELETE /zosmf/resource-mgmt/rest/1.0/tenants/{tenant-id}/rdp/{rdp-id}: consumes ['application/json'] and no body parameter. No request body was added.

## Unexpected findings

None.

## Corrections after review

These change the OpenAPI view where the captured schema disagrees with the captured example or description, or where two captured paths are the same OpenAPI template. The captured JSON file was not edited.

- `GET /zosmf/restconsoles/consoles/{consolename}/detections/{detection-key}`: the enum `waiting`, `expired`, `detected` was on `msg`. The `status` description defines those three values, and the captured example puts `detected` in `status` and message text in `msg`. The enum is now on `status`. `msg` is no longer required, because its description says it is returned when status is `detected`.
- `GET /zosmf/restfiles/fs` 200: the captured schema was an array of `FileList`. The captured example is one object with `items`, `returnedRows`, and `totalRows`, which is what `FileList` already describes. The response schema is now `FileList`.
- `PUT /zosmf/restfiles/fs/{file-path-name}` (`PutUnixFileUtilities`) and `PUT /zosmf/restfiles/fs/{filepath-name}` (`PutWriteUnixFile`) are the same path template with different placeholder names. OpenAPI does not allow that. One PUT remains, at `{filepath-name}`. `text/plain` is the write body. `application/json` is the utilities body. The utilities header `X-IBM-BPXK-AUTOCVT` is on that PUT. The utilities success status 200 is on that PUT. The captured JSON properties `request` and `from` were missing from the schema and are present in the captured example, so they were added. The summary says the utility names include chmod, chown, chtag, copy, extattr, getfacl, move, setfacl, link, and unlink. That wording is not a closed list, so `request` has no enum. File APIs now has 5 OpenAPI operations. The captured document still has 6 file operations.
- `GET /zosmf/info` property `pluginStatus`: the captured enum was `04.24.00`, `04.25.00`, and `04.26.00`. The description of the same property lists `ACTIVE`, `INSTALLED`, `UNINSTALLED`, and a blank status for an external application. The enum is now those three words and an empty string. The release-number values were not copied onto `pluginVersion`, because that property's description does not list them.
- `GET /zosmf/services/systems/v1/validation/system` 200: the captured schema said `systems` was an array of nickname objects. The captured example is a map of nickname to an array of results, plus a `LocalSystemDefinition` object. The schema now follows that example. `Template_system_validation_results_object` remains in the file and is no longer referenced.
- `GET /zosmf/restfiles/fs` query `size`: the captured type was integer. The same parameter's description allows a sign and a `K`, `M`, or `G` suffix. The type is now string.
- `GET /zosmf/restfiles/fs/{filepath-name}`: responses 200 and 206 had no content entry. The operation's captured `produces` value is `text/plain`, and the 200 description says the body is plain text. Both responses now have `text/plain` with schema type string. A binary media type was not added. The header description says binary data is not converted, and the captured `produces` array does not name a second media type. Response 404 was labeled `text/plain` because that was the operation `produces` value. Its description says the body is a JSON error report, and the schema is `FileErrorReport`. It is now `application/json`.
- `PUT` write `X-IBM-Data-Type`: the captured enum was `text` and `binary`. The same description also allows `text;fileEncoding=[codepage]` and `text;crlf=true`. The enum was removed so those values are not rejected. The description is unchanged.
- `POST /zosmf/notifications/new` property `assignees`: the captured schema was an array of strings. The captured example is a string. IBM's z/OS 3.1.0 page for this operation types it as String and shows a comma-separated value. https://www.ibm.com/docs/en/zos/3.1.0?topic=ns-send-notification-mail-from-zosmf-task-zosmf-user The property is now a string.
- `tsoData`: the captured schema required `TSO MESSAGE`. Captured start and send examples include an entry whose only property is `TSO PROMPT`. The required list was removed. An entry may contain a message, a prompt, or both.
- `AGENTS.md`: `TLS_OPT=` is a shell scalar. `"${TLS_OPT[@]}"` then passes one empty argument, and curl reports a malformed URL. The trusted-certificate case is now `TLS_OPT=()`. The password-change body is built with `python3 -c` and `json.dump` from environment variables so a quote or backslash in a password is encoded. That command is documentation. It is not a committed program.
