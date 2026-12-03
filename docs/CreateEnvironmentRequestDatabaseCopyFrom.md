# CreateEnvironmentRequestDatabaseCopyFrom

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**SourceEnvironment** | **string** | The environment to copy the database from. Must exist and must not be the new environment. | 
**MtkConfig** | Pointer to **string** | Optional. Base64 MTK YAML, as the database sync endpoint takes. | [optional] 

## Methods

### NewCreateEnvironmentRequestDatabaseCopyFrom

`func NewCreateEnvironmentRequestDatabaseCopyFrom(sourceEnvironment string, ) *CreateEnvironmentRequestDatabaseCopyFrom`

NewCreateEnvironmentRequestDatabaseCopyFrom instantiates a new CreateEnvironmentRequestDatabaseCopyFrom object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreateEnvironmentRequestDatabaseCopyFromWithDefaults

`func NewCreateEnvironmentRequestDatabaseCopyFromWithDefaults() *CreateEnvironmentRequestDatabaseCopyFrom`

NewCreateEnvironmentRequestDatabaseCopyFromWithDefaults instantiates a new CreateEnvironmentRequestDatabaseCopyFrom object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSourceEnvironment

`func (o *CreateEnvironmentRequestDatabaseCopyFrom) GetSourceEnvironment() string`

GetSourceEnvironment returns the SourceEnvironment field if non-nil, zero value otherwise.

### GetSourceEnvironmentOk

`func (o *CreateEnvironmentRequestDatabaseCopyFrom) GetSourceEnvironmentOk() (*string, bool)`

GetSourceEnvironmentOk returns a tuple with the SourceEnvironment field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceEnvironment

`func (o *CreateEnvironmentRequestDatabaseCopyFrom) SetSourceEnvironment(v string)`

SetSourceEnvironment sets SourceEnvironment field to given value.


### GetMtkConfig

`func (o *CreateEnvironmentRequestDatabaseCopyFrom) GetMtkConfig() string`

GetMtkConfig returns the MtkConfig field if non-nil, zero value otherwise.

### GetMtkConfigOk

`func (o *CreateEnvironmentRequestDatabaseCopyFrom) GetMtkConfigOk() (*string, bool)`

GetMtkConfigOk returns a tuple with the MtkConfig field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMtkConfig

`func (o *CreateEnvironmentRequestDatabaseCopyFrom) SetMtkConfig(v string)`

SetMtkConfig sets MtkConfig field to given value.

### HasMtkConfig

`func (o *CreateEnvironmentRequestDatabaseCopyFrom) HasMtkConfig() bool`

HasMtkConfig returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


