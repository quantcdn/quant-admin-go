# ProvisionApplicationDatabaseRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Engine** | **string** |  | 
**InstanceClass** | Pointer to **string** |  | [optional] [default to "db.t4g.micro"]
**StorageGb** | Pointer to **int32** | Allocated storage in GiB. Storage autoscaling is on, up to 1000. | [optional] [default to 20]
**MultiAz** | Pointer to **bool** |  | [optional] [default to false]

## Methods

### NewProvisionApplicationDatabaseRequest

`func NewProvisionApplicationDatabaseRequest(engine string, ) *ProvisionApplicationDatabaseRequest`

NewProvisionApplicationDatabaseRequest instantiates a new ProvisionApplicationDatabaseRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewProvisionApplicationDatabaseRequestWithDefaults

`func NewProvisionApplicationDatabaseRequestWithDefaults() *ProvisionApplicationDatabaseRequest`

NewProvisionApplicationDatabaseRequestWithDefaults instantiates a new ProvisionApplicationDatabaseRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetEngine

`func (o *ProvisionApplicationDatabaseRequest) GetEngine() string`

GetEngine returns the Engine field if non-nil, zero value otherwise.

### GetEngineOk

`func (o *ProvisionApplicationDatabaseRequest) GetEngineOk() (*string, bool)`

GetEngineOk returns a tuple with the Engine field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEngine

`func (o *ProvisionApplicationDatabaseRequest) SetEngine(v string)`

SetEngine sets Engine field to given value.


### GetInstanceClass

`func (o *ProvisionApplicationDatabaseRequest) GetInstanceClass() string`

GetInstanceClass returns the InstanceClass field if non-nil, zero value otherwise.

### GetInstanceClassOk

`func (o *ProvisionApplicationDatabaseRequest) GetInstanceClassOk() (*string, bool)`

GetInstanceClassOk returns a tuple with the InstanceClass field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInstanceClass

`func (o *ProvisionApplicationDatabaseRequest) SetInstanceClass(v string)`

SetInstanceClass sets InstanceClass field to given value.

### HasInstanceClass

`func (o *ProvisionApplicationDatabaseRequest) HasInstanceClass() bool`

HasInstanceClass returns a boolean if a field has been set.

### GetStorageGb

`func (o *ProvisionApplicationDatabaseRequest) GetStorageGb() int32`

GetStorageGb returns the StorageGb field if non-nil, zero value otherwise.

### GetStorageGbOk

`func (o *ProvisionApplicationDatabaseRequest) GetStorageGbOk() (*int32, bool)`

GetStorageGbOk returns a tuple with the StorageGb field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStorageGb

`func (o *ProvisionApplicationDatabaseRequest) SetStorageGb(v int32)`

SetStorageGb sets StorageGb field to given value.

### HasStorageGb

`func (o *ProvisionApplicationDatabaseRequest) HasStorageGb() bool`

HasStorageGb returns a boolean if a field has been set.

### GetMultiAz

`func (o *ProvisionApplicationDatabaseRequest) GetMultiAz() bool`

GetMultiAz returns the MultiAz field if non-nil, zero value otherwise.

### GetMultiAzOk

`func (o *ProvisionApplicationDatabaseRequest) GetMultiAzOk() (*bool, bool)`

GetMultiAzOk returns a tuple with the MultiAz field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMultiAz

`func (o *ProvisionApplicationDatabaseRequest) SetMultiAz(v bool)`

SetMultiAz sets MultiAz field to given value.

### HasMultiAz

`func (o *ProvisionApplicationDatabaseRequest) HasMultiAz() bool`

HasMultiAz returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


