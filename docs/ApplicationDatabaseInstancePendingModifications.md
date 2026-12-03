# ApplicationDatabaseInstancePendingModifications

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**InstanceClass** | Pointer to **string** |  | [optional] 
**StorageGb** | Pointer to **int32** |  | [optional] 
**MultiAz** | Pointer to **bool** |  | [optional] 

## Methods

### NewApplicationDatabaseInstancePendingModifications

`func NewApplicationDatabaseInstancePendingModifications() *ApplicationDatabaseInstancePendingModifications`

NewApplicationDatabaseInstancePendingModifications instantiates a new ApplicationDatabaseInstancePendingModifications object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewApplicationDatabaseInstancePendingModificationsWithDefaults

`func NewApplicationDatabaseInstancePendingModificationsWithDefaults() *ApplicationDatabaseInstancePendingModifications`

NewApplicationDatabaseInstancePendingModificationsWithDefaults instantiates a new ApplicationDatabaseInstancePendingModifications object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetInstanceClass

`func (o *ApplicationDatabaseInstancePendingModifications) GetInstanceClass() string`

GetInstanceClass returns the InstanceClass field if non-nil, zero value otherwise.

### GetInstanceClassOk

`func (o *ApplicationDatabaseInstancePendingModifications) GetInstanceClassOk() (*string, bool)`

GetInstanceClassOk returns a tuple with the InstanceClass field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInstanceClass

`func (o *ApplicationDatabaseInstancePendingModifications) SetInstanceClass(v string)`

SetInstanceClass sets InstanceClass field to given value.

### HasInstanceClass

`func (o *ApplicationDatabaseInstancePendingModifications) HasInstanceClass() bool`

HasInstanceClass returns a boolean if a field has been set.

### GetStorageGb

`func (o *ApplicationDatabaseInstancePendingModifications) GetStorageGb() int32`

GetStorageGb returns the StorageGb field if non-nil, zero value otherwise.

### GetStorageGbOk

`func (o *ApplicationDatabaseInstancePendingModifications) GetStorageGbOk() (*int32, bool)`

GetStorageGbOk returns a tuple with the StorageGb field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStorageGb

`func (o *ApplicationDatabaseInstancePendingModifications) SetStorageGb(v int32)`

SetStorageGb sets StorageGb field to given value.

### HasStorageGb

`func (o *ApplicationDatabaseInstancePendingModifications) HasStorageGb() bool`

HasStorageGb returns a boolean if a field has been set.

### GetMultiAz

`func (o *ApplicationDatabaseInstancePendingModifications) GetMultiAz() bool`

GetMultiAz returns the MultiAz field if non-nil, zero value otherwise.

### GetMultiAzOk

`func (o *ApplicationDatabaseInstancePendingModifications) GetMultiAzOk() (*bool, bool)`

GetMultiAzOk returns a tuple with the MultiAz field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMultiAz

`func (o *ApplicationDatabaseInstancePendingModifications) SetMultiAz(v bool)`

SetMultiAz sets MultiAz field to given value.

### HasMultiAz

`func (o *ApplicationDatabaseInstancePendingModifications) HasMultiAz() bool`

HasMultiAz returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


