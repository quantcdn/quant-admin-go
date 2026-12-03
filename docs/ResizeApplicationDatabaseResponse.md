# ResizeApplicationDatabaseResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Message** | Pointer to **string** |  | [optional] 
**OrgName** | Pointer to **string** |  | [optional] 
**AppName** | Pointer to **string** |  | [optional] 
**InstanceId** | Pointer to **string** |  | [optional] 
**Role** | Pointer to **string** |  | [optional] 
**ApplyImmediately** | Pointer to **bool** |  | [optional] 
**Changes** | Pointer to [**ResizeApplicationDatabaseResponseChanges**](ResizeApplicationDatabaseResponseChanges.md) |  | [optional] 
**StatusUrl** | Pointer to **string** | The API path to poll. | [optional] 
**Note** | Pointer to **string** |  | [optional] 

## Methods

### NewResizeApplicationDatabaseResponse

`func NewResizeApplicationDatabaseResponse() *ResizeApplicationDatabaseResponse`

NewResizeApplicationDatabaseResponse instantiates a new ResizeApplicationDatabaseResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewResizeApplicationDatabaseResponseWithDefaults

`func NewResizeApplicationDatabaseResponseWithDefaults() *ResizeApplicationDatabaseResponse`

NewResizeApplicationDatabaseResponseWithDefaults instantiates a new ResizeApplicationDatabaseResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMessage

`func (o *ResizeApplicationDatabaseResponse) GetMessage() string`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *ResizeApplicationDatabaseResponse) GetMessageOk() (*string, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *ResizeApplicationDatabaseResponse) SetMessage(v string)`

SetMessage sets Message field to given value.

### HasMessage

`func (o *ResizeApplicationDatabaseResponse) HasMessage() bool`

HasMessage returns a boolean if a field has been set.

### GetOrgName

`func (o *ResizeApplicationDatabaseResponse) GetOrgName() string`

GetOrgName returns the OrgName field if non-nil, zero value otherwise.

### GetOrgNameOk

`func (o *ResizeApplicationDatabaseResponse) GetOrgNameOk() (*string, bool)`

GetOrgNameOk returns a tuple with the OrgName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrgName

`func (o *ResizeApplicationDatabaseResponse) SetOrgName(v string)`

SetOrgName sets OrgName field to given value.

### HasOrgName

`func (o *ResizeApplicationDatabaseResponse) HasOrgName() bool`

HasOrgName returns a boolean if a field has been set.

### GetAppName

`func (o *ResizeApplicationDatabaseResponse) GetAppName() string`

GetAppName returns the AppName field if non-nil, zero value otherwise.

### GetAppNameOk

`func (o *ResizeApplicationDatabaseResponse) GetAppNameOk() (*string, bool)`

GetAppNameOk returns a tuple with the AppName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAppName

`func (o *ResizeApplicationDatabaseResponse) SetAppName(v string)`

SetAppName sets AppName field to given value.

### HasAppName

`func (o *ResizeApplicationDatabaseResponse) HasAppName() bool`

HasAppName returns a boolean if a field has been set.

### GetInstanceId

`func (o *ResizeApplicationDatabaseResponse) GetInstanceId() string`

GetInstanceId returns the InstanceId field if non-nil, zero value otherwise.

### GetInstanceIdOk

`func (o *ResizeApplicationDatabaseResponse) GetInstanceIdOk() (*string, bool)`

GetInstanceIdOk returns a tuple with the InstanceId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInstanceId

`func (o *ResizeApplicationDatabaseResponse) SetInstanceId(v string)`

SetInstanceId sets InstanceId field to given value.

### HasInstanceId

`func (o *ResizeApplicationDatabaseResponse) HasInstanceId() bool`

HasInstanceId returns a boolean if a field has been set.

### GetRole

`func (o *ResizeApplicationDatabaseResponse) GetRole() string`

GetRole returns the Role field if non-nil, zero value otherwise.

### GetRoleOk

`func (o *ResizeApplicationDatabaseResponse) GetRoleOk() (*string, bool)`

GetRoleOk returns a tuple with the Role field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRole

`func (o *ResizeApplicationDatabaseResponse) SetRole(v string)`

SetRole sets Role field to given value.

### HasRole

`func (o *ResizeApplicationDatabaseResponse) HasRole() bool`

HasRole returns a boolean if a field has been set.

### GetApplyImmediately

`func (o *ResizeApplicationDatabaseResponse) GetApplyImmediately() bool`

GetApplyImmediately returns the ApplyImmediately field if non-nil, zero value otherwise.

### GetApplyImmediatelyOk

`func (o *ResizeApplicationDatabaseResponse) GetApplyImmediatelyOk() (*bool, bool)`

GetApplyImmediatelyOk returns a tuple with the ApplyImmediately field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApplyImmediately

`func (o *ResizeApplicationDatabaseResponse) SetApplyImmediately(v bool)`

SetApplyImmediately sets ApplyImmediately field to given value.

### HasApplyImmediately

`func (o *ResizeApplicationDatabaseResponse) HasApplyImmediately() bool`

HasApplyImmediately returns a boolean if a field has been set.

### GetChanges

`func (o *ResizeApplicationDatabaseResponse) GetChanges() ResizeApplicationDatabaseResponseChanges`

GetChanges returns the Changes field if non-nil, zero value otherwise.

### GetChangesOk

`func (o *ResizeApplicationDatabaseResponse) GetChangesOk() (*ResizeApplicationDatabaseResponseChanges, bool)`

GetChangesOk returns a tuple with the Changes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChanges

`func (o *ResizeApplicationDatabaseResponse) SetChanges(v ResizeApplicationDatabaseResponseChanges)`

SetChanges sets Changes field to given value.

### HasChanges

`func (o *ResizeApplicationDatabaseResponse) HasChanges() bool`

HasChanges returns a boolean if a field has been set.

### GetStatusUrl

`func (o *ResizeApplicationDatabaseResponse) GetStatusUrl() string`

GetStatusUrl returns the StatusUrl field if non-nil, zero value otherwise.

### GetStatusUrlOk

`func (o *ResizeApplicationDatabaseResponse) GetStatusUrlOk() (*string, bool)`

GetStatusUrlOk returns a tuple with the StatusUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatusUrl

`func (o *ResizeApplicationDatabaseResponse) SetStatusUrl(v string)`

SetStatusUrl sets StatusUrl field to given value.

### HasStatusUrl

`func (o *ResizeApplicationDatabaseResponse) HasStatusUrl() bool`

HasStatusUrl returns a boolean if a field has been set.

### GetNote

`func (o *ResizeApplicationDatabaseResponse) GetNote() string`

GetNote returns the Note field if non-nil, zero value otherwise.

### GetNoteOk

`func (o *ResizeApplicationDatabaseResponse) GetNoteOk() (*string, bool)`

GetNoteOk returns a tuple with the Note field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNote

`func (o *ResizeApplicationDatabaseResponse) SetNote(v string)`

SetNote sets Note field to given value.

### HasNote

`func (o *ResizeApplicationDatabaseResponse) HasNote() bool`

HasNote returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


