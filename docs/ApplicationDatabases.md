# ApplicationDatabases

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**OrgName** | Pointer to **string** |  | [optional] 
**AppName** | Pointer to **string** |  | [optional] 
**Active** | Pointer to [**NullableApplicationDatabaseInstance**](ApplicationDatabaseInstance.md) |  | [optional] 
**Next** | Pointer to [**NullableApplicationDatabaseInstance**](ApplicationDatabaseInstance.md) |  | [optional] 
**Previous** | Pointer to [**NullableApplicationDatabaseInstance**](ApplicationDatabaseInstance.md) |  | [optional] 

## Methods

### NewApplicationDatabases

`func NewApplicationDatabases() *ApplicationDatabases`

NewApplicationDatabases instantiates a new ApplicationDatabases object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewApplicationDatabasesWithDefaults

`func NewApplicationDatabasesWithDefaults() *ApplicationDatabases`

NewApplicationDatabasesWithDefaults instantiates a new ApplicationDatabases object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetOrgName

`func (o *ApplicationDatabases) GetOrgName() string`

GetOrgName returns the OrgName field if non-nil, zero value otherwise.

### GetOrgNameOk

`func (o *ApplicationDatabases) GetOrgNameOk() (*string, bool)`

GetOrgNameOk returns a tuple with the OrgName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrgName

`func (o *ApplicationDatabases) SetOrgName(v string)`

SetOrgName sets OrgName field to given value.

### HasOrgName

`func (o *ApplicationDatabases) HasOrgName() bool`

HasOrgName returns a boolean if a field has been set.

### GetAppName

`func (o *ApplicationDatabases) GetAppName() string`

GetAppName returns the AppName field if non-nil, zero value otherwise.

### GetAppNameOk

`func (o *ApplicationDatabases) GetAppNameOk() (*string, bool)`

GetAppNameOk returns a tuple with the AppName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAppName

`func (o *ApplicationDatabases) SetAppName(v string)`

SetAppName sets AppName field to given value.

### HasAppName

`func (o *ApplicationDatabases) HasAppName() bool`

HasAppName returns a boolean if a field has been set.

### GetActive

`func (o *ApplicationDatabases) GetActive() ApplicationDatabaseInstance`

GetActive returns the Active field if non-nil, zero value otherwise.

### GetActiveOk

`func (o *ApplicationDatabases) GetActiveOk() (*ApplicationDatabaseInstance, bool)`

GetActiveOk returns a tuple with the Active field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActive

`func (o *ApplicationDatabases) SetActive(v ApplicationDatabaseInstance)`

SetActive sets Active field to given value.

### HasActive

`func (o *ApplicationDatabases) HasActive() bool`

HasActive returns a boolean if a field has been set.

### SetActiveNil

`func (o *ApplicationDatabases) SetActiveNil(b bool)`

 SetActiveNil sets the value for Active to be an explicit nil

### UnsetActive
`func (o *ApplicationDatabases) UnsetActive()`

UnsetActive ensures that no value is present for Active, not even an explicit nil
### GetNext

`func (o *ApplicationDatabases) GetNext() ApplicationDatabaseInstance`

GetNext returns the Next field if non-nil, zero value otherwise.

### GetNextOk

`func (o *ApplicationDatabases) GetNextOk() (*ApplicationDatabaseInstance, bool)`

GetNextOk returns a tuple with the Next field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNext

`func (o *ApplicationDatabases) SetNext(v ApplicationDatabaseInstance)`

SetNext sets Next field to given value.

### HasNext

`func (o *ApplicationDatabases) HasNext() bool`

HasNext returns a boolean if a field has been set.

### SetNextNil

`func (o *ApplicationDatabases) SetNextNil(b bool)`

 SetNextNil sets the value for Next to be an explicit nil

### UnsetNext
`func (o *ApplicationDatabases) UnsetNext()`

UnsetNext ensures that no value is present for Next, not even an explicit nil
### GetPrevious

`func (o *ApplicationDatabases) GetPrevious() ApplicationDatabaseInstance`

GetPrevious returns the Previous field if non-nil, zero value otherwise.

### GetPreviousOk

`func (o *ApplicationDatabases) GetPreviousOk() (*ApplicationDatabaseInstance, bool)`

GetPreviousOk returns a tuple with the Previous field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrevious

`func (o *ApplicationDatabases) SetPrevious(v ApplicationDatabaseInstance)`

SetPrevious sets Previous field to given value.

### HasPrevious

`func (o *ApplicationDatabases) HasPrevious() bool`

HasPrevious returns a boolean if a field has been set.

### SetPreviousNil

`func (o *ApplicationDatabases) SetPreviousNil(b bool)`

 SetPreviousNil sets the value for Previous to be an explicit nil

### UnsetPrevious
`func (o *ApplicationDatabases) UnsetPrevious()`

UnsetPrevious ensures that no value is present for Previous, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


