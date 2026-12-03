# ProvisionApplicationDatabaseAccepted

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Message** | Pointer to **string** |  | [optional] 
**OrgName** | Pointer to **string** |  | [optional] 
**AppName** | Pointer to **string** |  | [optional] 
**InstanceId** | Pointer to **string** |  | [optional] 
**Engine** | Pointer to **string** |  | [optional] 
**Status** | Pointer to **string** |  | [optional] 
**StatusUrl** | Pointer to **string** | The API path to poll. | [optional] 
**EnvironmentVariables** | Pointer to **[]string** |  | [optional] 
**EnvironmentSecretReferences** | Pointer to **[]string** | DB_NEXT_USERNAME and DB_NEXT_PASSWORD: secret references into the new database&#39;s own credentials. Never values. | [optional] 
**Note** | Pointer to **string** |  | [optional] 

## Methods

### NewProvisionApplicationDatabaseAccepted

`func NewProvisionApplicationDatabaseAccepted() *ProvisionApplicationDatabaseAccepted`

NewProvisionApplicationDatabaseAccepted instantiates a new ProvisionApplicationDatabaseAccepted object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewProvisionApplicationDatabaseAcceptedWithDefaults

`func NewProvisionApplicationDatabaseAcceptedWithDefaults() *ProvisionApplicationDatabaseAccepted`

NewProvisionApplicationDatabaseAcceptedWithDefaults instantiates a new ProvisionApplicationDatabaseAccepted object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMessage

`func (o *ProvisionApplicationDatabaseAccepted) GetMessage() string`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *ProvisionApplicationDatabaseAccepted) GetMessageOk() (*string, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *ProvisionApplicationDatabaseAccepted) SetMessage(v string)`

SetMessage sets Message field to given value.

### HasMessage

`func (o *ProvisionApplicationDatabaseAccepted) HasMessage() bool`

HasMessage returns a boolean if a field has been set.

### GetOrgName

`func (o *ProvisionApplicationDatabaseAccepted) GetOrgName() string`

GetOrgName returns the OrgName field if non-nil, zero value otherwise.

### GetOrgNameOk

`func (o *ProvisionApplicationDatabaseAccepted) GetOrgNameOk() (*string, bool)`

GetOrgNameOk returns a tuple with the OrgName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrgName

`func (o *ProvisionApplicationDatabaseAccepted) SetOrgName(v string)`

SetOrgName sets OrgName field to given value.

### HasOrgName

`func (o *ProvisionApplicationDatabaseAccepted) HasOrgName() bool`

HasOrgName returns a boolean if a field has been set.

### GetAppName

`func (o *ProvisionApplicationDatabaseAccepted) GetAppName() string`

GetAppName returns the AppName field if non-nil, zero value otherwise.

### GetAppNameOk

`func (o *ProvisionApplicationDatabaseAccepted) GetAppNameOk() (*string, bool)`

GetAppNameOk returns a tuple with the AppName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAppName

`func (o *ProvisionApplicationDatabaseAccepted) SetAppName(v string)`

SetAppName sets AppName field to given value.

### HasAppName

`func (o *ProvisionApplicationDatabaseAccepted) HasAppName() bool`

HasAppName returns a boolean if a field has been set.

### GetInstanceId

`func (o *ProvisionApplicationDatabaseAccepted) GetInstanceId() string`

GetInstanceId returns the InstanceId field if non-nil, zero value otherwise.

### GetInstanceIdOk

`func (o *ProvisionApplicationDatabaseAccepted) GetInstanceIdOk() (*string, bool)`

GetInstanceIdOk returns a tuple with the InstanceId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInstanceId

`func (o *ProvisionApplicationDatabaseAccepted) SetInstanceId(v string)`

SetInstanceId sets InstanceId field to given value.

### HasInstanceId

`func (o *ProvisionApplicationDatabaseAccepted) HasInstanceId() bool`

HasInstanceId returns a boolean if a field has been set.

### GetEngine

`func (o *ProvisionApplicationDatabaseAccepted) GetEngine() string`

GetEngine returns the Engine field if non-nil, zero value otherwise.

### GetEngineOk

`func (o *ProvisionApplicationDatabaseAccepted) GetEngineOk() (*string, bool)`

GetEngineOk returns a tuple with the Engine field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEngine

`func (o *ProvisionApplicationDatabaseAccepted) SetEngine(v string)`

SetEngine sets Engine field to given value.

### HasEngine

`func (o *ProvisionApplicationDatabaseAccepted) HasEngine() bool`

HasEngine returns a boolean if a field has been set.

### GetStatus

`func (o *ProvisionApplicationDatabaseAccepted) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *ProvisionApplicationDatabaseAccepted) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *ProvisionApplicationDatabaseAccepted) SetStatus(v string)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *ProvisionApplicationDatabaseAccepted) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### GetStatusUrl

`func (o *ProvisionApplicationDatabaseAccepted) GetStatusUrl() string`

GetStatusUrl returns the StatusUrl field if non-nil, zero value otherwise.

### GetStatusUrlOk

`func (o *ProvisionApplicationDatabaseAccepted) GetStatusUrlOk() (*string, bool)`

GetStatusUrlOk returns a tuple with the StatusUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatusUrl

`func (o *ProvisionApplicationDatabaseAccepted) SetStatusUrl(v string)`

SetStatusUrl sets StatusUrl field to given value.

### HasStatusUrl

`func (o *ProvisionApplicationDatabaseAccepted) HasStatusUrl() bool`

HasStatusUrl returns a boolean if a field has been set.

### GetEnvironmentVariables

`func (o *ProvisionApplicationDatabaseAccepted) GetEnvironmentVariables() []string`

GetEnvironmentVariables returns the EnvironmentVariables field if non-nil, zero value otherwise.

### GetEnvironmentVariablesOk

`func (o *ProvisionApplicationDatabaseAccepted) GetEnvironmentVariablesOk() (*[]string, bool)`

GetEnvironmentVariablesOk returns a tuple with the EnvironmentVariables field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnvironmentVariables

`func (o *ProvisionApplicationDatabaseAccepted) SetEnvironmentVariables(v []string)`

SetEnvironmentVariables sets EnvironmentVariables field to given value.

### HasEnvironmentVariables

`func (o *ProvisionApplicationDatabaseAccepted) HasEnvironmentVariables() bool`

HasEnvironmentVariables returns a boolean if a field has been set.

### GetEnvironmentSecretReferences

`func (o *ProvisionApplicationDatabaseAccepted) GetEnvironmentSecretReferences() []string`

GetEnvironmentSecretReferences returns the EnvironmentSecretReferences field if non-nil, zero value otherwise.

### GetEnvironmentSecretReferencesOk

`func (o *ProvisionApplicationDatabaseAccepted) GetEnvironmentSecretReferencesOk() (*[]string, bool)`

GetEnvironmentSecretReferencesOk returns a tuple with the EnvironmentSecretReferences field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnvironmentSecretReferences

`func (o *ProvisionApplicationDatabaseAccepted) SetEnvironmentSecretReferences(v []string)`

SetEnvironmentSecretReferences sets EnvironmentSecretReferences field to given value.

### HasEnvironmentSecretReferences

`func (o *ProvisionApplicationDatabaseAccepted) HasEnvironmentSecretReferences() bool`

HasEnvironmentSecretReferences returns a boolean if a field has been set.

### GetNote

`func (o *ProvisionApplicationDatabaseAccepted) GetNote() string`

GetNote returns the Note field if non-nil, zero value otherwise.

### GetNoteOk

`func (o *ProvisionApplicationDatabaseAccepted) GetNoteOk() (*string, bool)`

GetNoteOk returns a tuple with the Note field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNote

`func (o *ProvisionApplicationDatabaseAccepted) SetNote(v string)`

SetNote sets Note field to given value.

### HasNote

`func (o *ProvisionApplicationDatabaseAccepted) HasNote() bool`

HasNote returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


