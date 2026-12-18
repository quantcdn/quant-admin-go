# Application

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AppName** | **string** | Application name | 
**Organisation** | **string** | Organisation machine name | 
**Database** | Pointer to [**NullableApplicationDatabase**](ApplicationDatabase.md) |  | [optional] 
**DatabaseEndpoint** | Pointer to **NullableString** | Single read: the endpoint address of the active database instance. Absent when the application has no database. | [optional] [readonly] 
**Filesystem** | Pointer to [**NullableApplicationFilesystem**](ApplicationFilesystem.md) |  | [optional] 
**FilesystemId** | Pointer to **NullableString** | Single read: the shared filesystem ID. Absent or null when the application has no filesystem. | [optional] [readonly] 
**Cache** | Pointer to [**NullableApplicationCache**](ApplicationCache.md) |  | [optional] 
**ComposeDefinition** | Pointer to [**Compose**](Compose.md) |  | [optional] 
**Metadata** | Pointer to **map[string]string** | Free-form key/value metadata. Maximum 50 pairs. Keys are 1-128 characters, values 0-256 characters. Letters, digits, space and + - &#x3D; . _ : / @ only. Keys starting with &#39;quant:&#39; are reserved. | [optional] 
**MetadataAvailable** | Pointer to **bool** | Present on the detail response; false when metadata could not be read | [optional] [readonly] 
**Status** | Pointer to **NullableString** | Single read: the status of the production service (for example ACTIVE), or CREATING or FAILED while the application is created. | [optional] [readonly] 
**DeploymentStatus** | Pointer to **NullableString** | Single read: the state of the latest production deployment. | [optional] [readonly] 
**CreationStatus** | Pointer to **NullableString** | Single read: present while the application is created, and after a failed create. | [optional] [readonly] 
**CurrentStep** | Pointer to **NullableString** | Single read: the create step in progress, while creationStatus is creating. | [optional] [readonly] 
**CompletedSteps** | Pointer to **[]string** | Single read: the create steps that are complete. | [optional] [readonly] 
**ErrorMessage** | Pointer to **NullableString** | Single read: why the create failed, when creationStatus is failed. | [optional] [readonly] 
**DeploymentInformation** | Pointer to [**[]ApplicationDeploymentInformationInner**](ApplicationDeploymentInformationInner.md) | Single read: the deployments of the production service, newest first | [optional] [readonly] 
**ImageReference** | Pointer to [**NullableApplicationImageReference**](ApplicationImageReference.md) |  | [optional] 
**SpotConfiguration** | Pointer to [**NullableSpotConfiguration**](SpotConfiguration.md) |  | [optional] 
**ContainerNames** | Pointer to **[]string** | List of container names | [optional] [readonly] 
**MinCapacity** | Pointer to **NullableInt32** | Deprecated: the API does not return this value here. Read minCapacity on the environment. | [optional] 
**MaxCapacity** | Pointer to **NullableInt32** | Deprecated: the API does not return this value here. Read maxCapacity on the environment. | [optional] 
**DesiredCount** | Pointer to **NullableInt32** | Single read: desired task count of the production service | [optional] 
**RunningCount** | Pointer to **NullableInt32** | Single read: running task count of the production service | [optional] 
**EnvironmentNames** | Pointer to **[]string** | Deprecated: the API does not return this list. Read environments on the list response. | [optional] [readonly] 
**Environments** | Pointer to [**[]ApplicationEnvironmentsInner**](ApplicationEnvironmentsInner.md) | List response: a summary of each environment | [optional] [readonly] 

## Methods

### NewApplication

`func NewApplication(appName string, organisation string, ) *Application`

NewApplication instantiates a new Application object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewApplicationWithDefaults

`func NewApplicationWithDefaults() *Application`

NewApplicationWithDefaults instantiates a new Application object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAppName

`func (o *Application) GetAppName() string`

GetAppName returns the AppName field if non-nil, zero value otherwise.

### GetAppNameOk

`func (o *Application) GetAppNameOk() (*string, bool)`

GetAppNameOk returns a tuple with the AppName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAppName

`func (o *Application) SetAppName(v string)`

SetAppName sets AppName field to given value.


### GetOrganisation

`func (o *Application) GetOrganisation() string`

GetOrganisation returns the Organisation field if non-nil, zero value otherwise.

### GetOrganisationOk

`func (o *Application) GetOrganisationOk() (*string, bool)`

GetOrganisationOk returns a tuple with the Organisation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrganisation

`func (o *Application) SetOrganisation(v string)`

SetOrganisation sets Organisation field to given value.


### GetDatabase

`func (o *Application) GetDatabase() ApplicationDatabase`

GetDatabase returns the Database field if non-nil, zero value otherwise.

### GetDatabaseOk

`func (o *Application) GetDatabaseOk() (*ApplicationDatabase, bool)`

GetDatabaseOk returns a tuple with the Database field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDatabase

`func (o *Application) SetDatabase(v ApplicationDatabase)`

SetDatabase sets Database field to given value.

### HasDatabase

`func (o *Application) HasDatabase() bool`

HasDatabase returns a boolean if a field has been set.

### SetDatabaseNil

`func (o *Application) SetDatabaseNil(b bool)`

 SetDatabaseNil sets the value for Database to be an explicit nil

### UnsetDatabase
`func (o *Application) UnsetDatabase()`

UnsetDatabase ensures that no value is present for Database, not even an explicit nil
### GetDatabaseEndpoint

`func (o *Application) GetDatabaseEndpoint() string`

GetDatabaseEndpoint returns the DatabaseEndpoint field if non-nil, zero value otherwise.

### GetDatabaseEndpointOk

`func (o *Application) GetDatabaseEndpointOk() (*string, bool)`

GetDatabaseEndpointOk returns a tuple with the DatabaseEndpoint field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDatabaseEndpoint

`func (o *Application) SetDatabaseEndpoint(v string)`

SetDatabaseEndpoint sets DatabaseEndpoint field to given value.

### HasDatabaseEndpoint

`func (o *Application) HasDatabaseEndpoint() bool`

HasDatabaseEndpoint returns a boolean if a field has been set.

### SetDatabaseEndpointNil

`func (o *Application) SetDatabaseEndpointNil(b bool)`

 SetDatabaseEndpointNil sets the value for DatabaseEndpoint to be an explicit nil

### UnsetDatabaseEndpoint
`func (o *Application) UnsetDatabaseEndpoint()`

UnsetDatabaseEndpoint ensures that no value is present for DatabaseEndpoint, not even an explicit nil
### GetFilesystem

`func (o *Application) GetFilesystem() ApplicationFilesystem`

GetFilesystem returns the Filesystem field if non-nil, zero value otherwise.

### GetFilesystemOk

`func (o *Application) GetFilesystemOk() (*ApplicationFilesystem, bool)`

GetFilesystemOk returns a tuple with the Filesystem field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFilesystem

`func (o *Application) SetFilesystem(v ApplicationFilesystem)`

SetFilesystem sets Filesystem field to given value.

### HasFilesystem

`func (o *Application) HasFilesystem() bool`

HasFilesystem returns a boolean if a field has been set.

### SetFilesystemNil

`func (o *Application) SetFilesystemNil(b bool)`

 SetFilesystemNil sets the value for Filesystem to be an explicit nil

### UnsetFilesystem
`func (o *Application) UnsetFilesystem()`

UnsetFilesystem ensures that no value is present for Filesystem, not even an explicit nil
### GetFilesystemId

`func (o *Application) GetFilesystemId() string`

GetFilesystemId returns the FilesystemId field if non-nil, zero value otherwise.

### GetFilesystemIdOk

`func (o *Application) GetFilesystemIdOk() (*string, bool)`

GetFilesystemIdOk returns a tuple with the FilesystemId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFilesystemId

`func (o *Application) SetFilesystemId(v string)`

SetFilesystemId sets FilesystemId field to given value.

### HasFilesystemId

`func (o *Application) HasFilesystemId() bool`

HasFilesystemId returns a boolean if a field has been set.

### SetFilesystemIdNil

`func (o *Application) SetFilesystemIdNil(b bool)`

 SetFilesystemIdNil sets the value for FilesystemId to be an explicit nil

### UnsetFilesystemId
`func (o *Application) UnsetFilesystemId()`

UnsetFilesystemId ensures that no value is present for FilesystemId, not even an explicit nil
### GetCache

`func (o *Application) GetCache() ApplicationCache`

GetCache returns the Cache field if non-nil, zero value otherwise.

### GetCacheOk

`func (o *Application) GetCacheOk() (*ApplicationCache, bool)`

GetCacheOk returns a tuple with the Cache field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCache

`func (o *Application) SetCache(v ApplicationCache)`

SetCache sets Cache field to given value.

### HasCache

`func (o *Application) HasCache() bool`

HasCache returns a boolean if a field has been set.

### SetCacheNil

`func (o *Application) SetCacheNil(b bool)`

 SetCacheNil sets the value for Cache to be an explicit nil

### UnsetCache
`func (o *Application) UnsetCache()`

UnsetCache ensures that no value is present for Cache, not even an explicit nil
### GetComposeDefinition

`func (o *Application) GetComposeDefinition() Compose`

GetComposeDefinition returns the ComposeDefinition field if non-nil, zero value otherwise.

### GetComposeDefinitionOk

`func (o *Application) GetComposeDefinitionOk() (*Compose, bool)`

GetComposeDefinitionOk returns a tuple with the ComposeDefinition field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComposeDefinition

`func (o *Application) SetComposeDefinition(v Compose)`

SetComposeDefinition sets ComposeDefinition field to given value.

### HasComposeDefinition

`func (o *Application) HasComposeDefinition() bool`

HasComposeDefinition returns a boolean if a field has been set.

### GetMetadata

`func (o *Application) GetMetadata() map[string]string`

GetMetadata returns the Metadata field if non-nil, zero value otherwise.

### GetMetadataOk

`func (o *Application) GetMetadataOk() (*map[string]string, bool)`

GetMetadataOk returns a tuple with the Metadata field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMetadata

`func (o *Application) SetMetadata(v map[string]string)`

SetMetadata sets Metadata field to given value.

### HasMetadata

`func (o *Application) HasMetadata() bool`

HasMetadata returns a boolean if a field has been set.

### GetMetadataAvailable

`func (o *Application) GetMetadataAvailable() bool`

GetMetadataAvailable returns the MetadataAvailable field if non-nil, zero value otherwise.

### GetMetadataAvailableOk

`func (o *Application) GetMetadataAvailableOk() (*bool, bool)`

GetMetadataAvailableOk returns a tuple with the MetadataAvailable field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMetadataAvailable

`func (o *Application) SetMetadataAvailable(v bool)`

SetMetadataAvailable sets MetadataAvailable field to given value.

### HasMetadataAvailable

`func (o *Application) HasMetadataAvailable() bool`

HasMetadataAvailable returns a boolean if a field has been set.

### GetStatus

`func (o *Application) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *Application) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *Application) SetStatus(v string)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *Application) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### SetStatusNil

`func (o *Application) SetStatusNil(b bool)`

 SetStatusNil sets the value for Status to be an explicit nil

### UnsetStatus
`func (o *Application) UnsetStatus()`

UnsetStatus ensures that no value is present for Status, not even an explicit nil
### GetDeploymentStatus

`func (o *Application) GetDeploymentStatus() string`

GetDeploymentStatus returns the DeploymentStatus field if non-nil, zero value otherwise.

### GetDeploymentStatusOk

`func (o *Application) GetDeploymentStatusOk() (*string, bool)`

GetDeploymentStatusOk returns a tuple with the DeploymentStatus field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeploymentStatus

`func (o *Application) SetDeploymentStatus(v string)`

SetDeploymentStatus sets DeploymentStatus field to given value.

### HasDeploymentStatus

`func (o *Application) HasDeploymentStatus() bool`

HasDeploymentStatus returns a boolean if a field has been set.

### SetDeploymentStatusNil

`func (o *Application) SetDeploymentStatusNil(b bool)`

 SetDeploymentStatusNil sets the value for DeploymentStatus to be an explicit nil

### UnsetDeploymentStatus
`func (o *Application) UnsetDeploymentStatus()`

UnsetDeploymentStatus ensures that no value is present for DeploymentStatus, not even an explicit nil
### GetCreationStatus

`func (o *Application) GetCreationStatus() string`

GetCreationStatus returns the CreationStatus field if non-nil, zero value otherwise.

### GetCreationStatusOk

`func (o *Application) GetCreationStatusOk() (*string, bool)`

GetCreationStatusOk returns a tuple with the CreationStatus field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreationStatus

`func (o *Application) SetCreationStatus(v string)`

SetCreationStatus sets CreationStatus field to given value.

### HasCreationStatus

`func (o *Application) HasCreationStatus() bool`

HasCreationStatus returns a boolean if a field has been set.

### SetCreationStatusNil

`func (o *Application) SetCreationStatusNil(b bool)`

 SetCreationStatusNil sets the value for CreationStatus to be an explicit nil

### UnsetCreationStatus
`func (o *Application) UnsetCreationStatus()`

UnsetCreationStatus ensures that no value is present for CreationStatus, not even an explicit nil
### GetCurrentStep

`func (o *Application) GetCurrentStep() string`

GetCurrentStep returns the CurrentStep field if non-nil, zero value otherwise.

### GetCurrentStepOk

`func (o *Application) GetCurrentStepOk() (*string, bool)`

GetCurrentStepOk returns a tuple with the CurrentStep field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCurrentStep

`func (o *Application) SetCurrentStep(v string)`

SetCurrentStep sets CurrentStep field to given value.

### HasCurrentStep

`func (o *Application) HasCurrentStep() bool`

HasCurrentStep returns a boolean if a field has been set.

### SetCurrentStepNil

`func (o *Application) SetCurrentStepNil(b bool)`

 SetCurrentStepNil sets the value for CurrentStep to be an explicit nil

### UnsetCurrentStep
`func (o *Application) UnsetCurrentStep()`

UnsetCurrentStep ensures that no value is present for CurrentStep, not even an explicit nil
### GetCompletedSteps

`func (o *Application) GetCompletedSteps() []string`

GetCompletedSteps returns the CompletedSteps field if non-nil, zero value otherwise.

### GetCompletedStepsOk

`func (o *Application) GetCompletedStepsOk() (*[]string, bool)`

GetCompletedStepsOk returns a tuple with the CompletedSteps field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCompletedSteps

`func (o *Application) SetCompletedSteps(v []string)`

SetCompletedSteps sets CompletedSteps field to given value.

### HasCompletedSteps

`func (o *Application) HasCompletedSteps() bool`

HasCompletedSteps returns a boolean if a field has been set.

### SetCompletedStepsNil

`func (o *Application) SetCompletedStepsNil(b bool)`

 SetCompletedStepsNil sets the value for CompletedSteps to be an explicit nil

### UnsetCompletedSteps
`func (o *Application) UnsetCompletedSteps()`

UnsetCompletedSteps ensures that no value is present for CompletedSteps, not even an explicit nil
### GetErrorMessage

`func (o *Application) GetErrorMessage() string`

GetErrorMessage returns the ErrorMessage field if non-nil, zero value otherwise.

### GetErrorMessageOk

`func (o *Application) GetErrorMessageOk() (*string, bool)`

GetErrorMessageOk returns a tuple with the ErrorMessage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetErrorMessage

`func (o *Application) SetErrorMessage(v string)`

SetErrorMessage sets ErrorMessage field to given value.

### HasErrorMessage

`func (o *Application) HasErrorMessage() bool`

HasErrorMessage returns a boolean if a field has been set.

### SetErrorMessageNil

`func (o *Application) SetErrorMessageNil(b bool)`

 SetErrorMessageNil sets the value for ErrorMessage to be an explicit nil

### UnsetErrorMessage
`func (o *Application) UnsetErrorMessage()`

UnsetErrorMessage ensures that no value is present for ErrorMessage, not even an explicit nil
### GetDeploymentInformation

`func (o *Application) GetDeploymentInformation() []ApplicationDeploymentInformationInner`

GetDeploymentInformation returns the DeploymentInformation field if non-nil, zero value otherwise.

### GetDeploymentInformationOk

`func (o *Application) GetDeploymentInformationOk() (*[]ApplicationDeploymentInformationInner, bool)`

GetDeploymentInformationOk returns a tuple with the DeploymentInformation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeploymentInformation

`func (o *Application) SetDeploymentInformation(v []ApplicationDeploymentInformationInner)`

SetDeploymentInformation sets DeploymentInformation field to given value.

### HasDeploymentInformation

`func (o *Application) HasDeploymentInformation() bool`

HasDeploymentInformation returns a boolean if a field has been set.

### SetDeploymentInformationNil

`func (o *Application) SetDeploymentInformationNil(b bool)`

 SetDeploymentInformationNil sets the value for DeploymentInformation to be an explicit nil

### UnsetDeploymentInformation
`func (o *Application) UnsetDeploymentInformation()`

UnsetDeploymentInformation ensures that no value is present for DeploymentInformation, not even an explicit nil
### GetImageReference

`func (o *Application) GetImageReference() ApplicationImageReference`

GetImageReference returns the ImageReference field if non-nil, zero value otherwise.

### GetImageReferenceOk

`func (o *Application) GetImageReferenceOk() (*ApplicationImageReference, bool)`

GetImageReferenceOk returns a tuple with the ImageReference field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetImageReference

`func (o *Application) SetImageReference(v ApplicationImageReference)`

SetImageReference sets ImageReference field to given value.

### HasImageReference

`func (o *Application) HasImageReference() bool`

HasImageReference returns a boolean if a field has been set.

### SetImageReferenceNil

`func (o *Application) SetImageReferenceNil(b bool)`

 SetImageReferenceNil sets the value for ImageReference to be an explicit nil

### UnsetImageReference
`func (o *Application) UnsetImageReference()`

UnsetImageReference ensures that no value is present for ImageReference, not even an explicit nil
### GetSpotConfiguration

`func (o *Application) GetSpotConfiguration() SpotConfiguration`

GetSpotConfiguration returns the SpotConfiguration field if non-nil, zero value otherwise.

### GetSpotConfigurationOk

`func (o *Application) GetSpotConfigurationOk() (*SpotConfiguration, bool)`

GetSpotConfigurationOk returns a tuple with the SpotConfiguration field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSpotConfiguration

`func (o *Application) SetSpotConfiguration(v SpotConfiguration)`

SetSpotConfiguration sets SpotConfiguration field to given value.

### HasSpotConfiguration

`func (o *Application) HasSpotConfiguration() bool`

HasSpotConfiguration returns a boolean if a field has been set.

### SetSpotConfigurationNil

`func (o *Application) SetSpotConfigurationNil(b bool)`

 SetSpotConfigurationNil sets the value for SpotConfiguration to be an explicit nil

### UnsetSpotConfiguration
`func (o *Application) UnsetSpotConfiguration()`

UnsetSpotConfiguration ensures that no value is present for SpotConfiguration, not even an explicit nil
### GetContainerNames

`func (o *Application) GetContainerNames() []string`

GetContainerNames returns the ContainerNames field if non-nil, zero value otherwise.

### GetContainerNamesOk

`func (o *Application) GetContainerNamesOk() (*[]string, bool)`

GetContainerNamesOk returns a tuple with the ContainerNames field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContainerNames

`func (o *Application) SetContainerNames(v []string)`

SetContainerNames sets ContainerNames field to given value.

### HasContainerNames

`func (o *Application) HasContainerNames() bool`

HasContainerNames returns a boolean if a field has been set.

### SetContainerNamesNil

`func (o *Application) SetContainerNamesNil(b bool)`

 SetContainerNamesNil sets the value for ContainerNames to be an explicit nil

### UnsetContainerNames
`func (o *Application) UnsetContainerNames()`

UnsetContainerNames ensures that no value is present for ContainerNames, not even an explicit nil
### GetMinCapacity

`func (o *Application) GetMinCapacity() int32`

GetMinCapacity returns the MinCapacity field if non-nil, zero value otherwise.

### GetMinCapacityOk

`func (o *Application) GetMinCapacityOk() (*int32, bool)`

GetMinCapacityOk returns a tuple with the MinCapacity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMinCapacity

`func (o *Application) SetMinCapacity(v int32)`

SetMinCapacity sets MinCapacity field to given value.

### HasMinCapacity

`func (o *Application) HasMinCapacity() bool`

HasMinCapacity returns a boolean if a field has been set.

### SetMinCapacityNil

`func (o *Application) SetMinCapacityNil(b bool)`

 SetMinCapacityNil sets the value for MinCapacity to be an explicit nil

### UnsetMinCapacity
`func (o *Application) UnsetMinCapacity()`

UnsetMinCapacity ensures that no value is present for MinCapacity, not even an explicit nil
### GetMaxCapacity

`func (o *Application) GetMaxCapacity() int32`

GetMaxCapacity returns the MaxCapacity field if non-nil, zero value otherwise.

### GetMaxCapacityOk

`func (o *Application) GetMaxCapacityOk() (*int32, bool)`

GetMaxCapacityOk returns a tuple with the MaxCapacity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaxCapacity

`func (o *Application) SetMaxCapacity(v int32)`

SetMaxCapacity sets MaxCapacity field to given value.

### HasMaxCapacity

`func (o *Application) HasMaxCapacity() bool`

HasMaxCapacity returns a boolean if a field has been set.

### SetMaxCapacityNil

`func (o *Application) SetMaxCapacityNil(b bool)`

 SetMaxCapacityNil sets the value for MaxCapacity to be an explicit nil

### UnsetMaxCapacity
`func (o *Application) UnsetMaxCapacity()`

UnsetMaxCapacity ensures that no value is present for MaxCapacity, not even an explicit nil
### GetDesiredCount

`func (o *Application) GetDesiredCount() int32`

GetDesiredCount returns the DesiredCount field if non-nil, zero value otherwise.

### GetDesiredCountOk

`func (o *Application) GetDesiredCountOk() (*int32, bool)`

GetDesiredCountOk returns a tuple with the DesiredCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDesiredCount

`func (o *Application) SetDesiredCount(v int32)`

SetDesiredCount sets DesiredCount field to given value.

### HasDesiredCount

`func (o *Application) HasDesiredCount() bool`

HasDesiredCount returns a boolean if a field has been set.

### SetDesiredCountNil

`func (o *Application) SetDesiredCountNil(b bool)`

 SetDesiredCountNil sets the value for DesiredCount to be an explicit nil

### UnsetDesiredCount
`func (o *Application) UnsetDesiredCount()`

UnsetDesiredCount ensures that no value is present for DesiredCount, not even an explicit nil
### GetRunningCount

`func (o *Application) GetRunningCount() int32`

GetRunningCount returns the RunningCount field if non-nil, zero value otherwise.

### GetRunningCountOk

`func (o *Application) GetRunningCountOk() (*int32, bool)`

GetRunningCountOk returns a tuple with the RunningCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRunningCount

`func (o *Application) SetRunningCount(v int32)`

SetRunningCount sets RunningCount field to given value.

### HasRunningCount

`func (o *Application) HasRunningCount() bool`

HasRunningCount returns a boolean if a field has been set.

### SetRunningCountNil

`func (o *Application) SetRunningCountNil(b bool)`

 SetRunningCountNil sets the value for RunningCount to be an explicit nil

### UnsetRunningCount
`func (o *Application) UnsetRunningCount()`

UnsetRunningCount ensures that no value is present for RunningCount, not even an explicit nil
### GetEnvironmentNames

`func (o *Application) GetEnvironmentNames() []string`

GetEnvironmentNames returns the EnvironmentNames field if non-nil, zero value otherwise.

### GetEnvironmentNamesOk

`func (o *Application) GetEnvironmentNamesOk() (*[]string, bool)`

GetEnvironmentNamesOk returns a tuple with the EnvironmentNames field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnvironmentNames

`func (o *Application) SetEnvironmentNames(v []string)`

SetEnvironmentNames sets EnvironmentNames field to given value.

### HasEnvironmentNames

`func (o *Application) HasEnvironmentNames() bool`

HasEnvironmentNames returns a boolean if a field has been set.

### SetEnvironmentNamesNil

`func (o *Application) SetEnvironmentNamesNil(b bool)`

 SetEnvironmentNamesNil sets the value for EnvironmentNames to be an explicit nil

### UnsetEnvironmentNames
`func (o *Application) UnsetEnvironmentNames()`

UnsetEnvironmentNames ensures that no value is present for EnvironmentNames, not even an explicit nil
### GetEnvironments

`func (o *Application) GetEnvironments() []ApplicationEnvironmentsInner`

GetEnvironments returns the Environments field if non-nil, zero value otherwise.

### GetEnvironmentsOk

`func (o *Application) GetEnvironmentsOk() (*[]ApplicationEnvironmentsInner, bool)`

GetEnvironmentsOk returns a tuple with the Environments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnvironments

`func (o *Application) SetEnvironments(v []ApplicationEnvironmentsInner)`

SetEnvironments sets Environments field to given value.

### HasEnvironments

`func (o *Application) HasEnvironments() bool`

HasEnvironments returns a boolean if a field has been set.

### SetEnvironmentsNil

`func (o *Application) SetEnvironmentsNil(b bool)`

 SetEnvironmentsNil sets the value for Environments to be an explicit nil

### UnsetEnvironments
`func (o *Application) UnsetEnvironments()`

UnsetEnvironments ensures that no value is present for Environments, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


