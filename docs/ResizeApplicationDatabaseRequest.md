# ResizeApplicationDatabaseRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**InstanceClass** | Pointer to **string** |  | [optional] 
**StorageGb** | Pointer to **int32** | Grows only, by at least 10 %. | [optional] 
**MultiAz** | Pointer to **bool** |  | [optional] 
**ApplyImmediately** | Pointer to **bool** | false: in the next maintenance window. Ignored for aurora-serverless (always now). | [optional] [default to true]
**MinAcu** | Pointer to **float32** | aurora-serverless only. Steps of 0.5; 0 lets the cluster pause. | [optional] 
**MaxAcu** | Pointer to **float32** | aurora-serverless only. Steps of 0.5. | [optional] 
**SecondsUntilAutoPause** | Pointer to **int32** | aurora-serverless only: idle time before a 0-ACU cluster pauses. | [optional] 

## Methods

### NewResizeApplicationDatabaseRequest

`func NewResizeApplicationDatabaseRequest() *ResizeApplicationDatabaseRequest`

NewResizeApplicationDatabaseRequest instantiates a new ResizeApplicationDatabaseRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewResizeApplicationDatabaseRequestWithDefaults

`func NewResizeApplicationDatabaseRequestWithDefaults() *ResizeApplicationDatabaseRequest`

NewResizeApplicationDatabaseRequestWithDefaults instantiates a new ResizeApplicationDatabaseRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetInstanceClass

`func (o *ResizeApplicationDatabaseRequest) GetInstanceClass() string`

GetInstanceClass returns the InstanceClass field if non-nil, zero value otherwise.

### GetInstanceClassOk

`func (o *ResizeApplicationDatabaseRequest) GetInstanceClassOk() (*string, bool)`

GetInstanceClassOk returns a tuple with the InstanceClass field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInstanceClass

`func (o *ResizeApplicationDatabaseRequest) SetInstanceClass(v string)`

SetInstanceClass sets InstanceClass field to given value.

### HasInstanceClass

`func (o *ResizeApplicationDatabaseRequest) HasInstanceClass() bool`

HasInstanceClass returns a boolean if a field has been set.

### GetStorageGb

`func (o *ResizeApplicationDatabaseRequest) GetStorageGb() int32`

GetStorageGb returns the StorageGb field if non-nil, zero value otherwise.

### GetStorageGbOk

`func (o *ResizeApplicationDatabaseRequest) GetStorageGbOk() (*int32, bool)`

GetStorageGbOk returns a tuple with the StorageGb field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStorageGb

`func (o *ResizeApplicationDatabaseRequest) SetStorageGb(v int32)`

SetStorageGb sets StorageGb field to given value.

### HasStorageGb

`func (o *ResizeApplicationDatabaseRequest) HasStorageGb() bool`

HasStorageGb returns a boolean if a field has been set.

### GetMultiAz

`func (o *ResizeApplicationDatabaseRequest) GetMultiAz() bool`

GetMultiAz returns the MultiAz field if non-nil, zero value otherwise.

### GetMultiAzOk

`func (o *ResizeApplicationDatabaseRequest) GetMultiAzOk() (*bool, bool)`

GetMultiAzOk returns a tuple with the MultiAz field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMultiAz

`func (o *ResizeApplicationDatabaseRequest) SetMultiAz(v bool)`

SetMultiAz sets MultiAz field to given value.

### HasMultiAz

`func (o *ResizeApplicationDatabaseRequest) HasMultiAz() bool`

HasMultiAz returns a boolean if a field has been set.

### GetApplyImmediately

`func (o *ResizeApplicationDatabaseRequest) GetApplyImmediately() bool`

GetApplyImmediately returns the ApplyImmediately field if non-nil, zero value otherwise.

### GetApplyImmediatelyOk

`func (o *ResizeApplicationDatabaseRequest) GetApplyImmediatelyOk() (*bool, bool)`

GetApplyImmediatelyOk returns a tuple with the ApplyImmediately field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApplyImmediately

`func (o *ResizeApplicationDatabaseRequest) SetApplyImmediately(v bool)`

SetApplyImmediately sets ApplyImmediately field to given value.

### HasApplyImmediately

`func (o *ResizeApplicationDatabaseRequest) HasApplyImmediately() bool`

HasApplyImmediately returns a boolean if a field has been set.

### GetMinAcu

`func (o *ResizeApplicationDatabaseRequest) GetMinAcu() float32`

GetMinAcu returns the MinAcu field if non-nil, zero value otherwise.

### GetMinAcuOk

`func (o *ResizeApplicationDatabaseRequest) GetMinAcuOk() (*float32, bool)`

GetMinAcuOk returns a tuple with the MinAcu field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMinAcu

`func (o *ResizeApplicationDatabaseRequest) SetMinAcu(v float32)`

SetMinAcu sets MinAcu field to given value.

### HasMinAcu

`func (o *ResizeApplicationDatabaseRequest) HasMinAcu() bool`

HasMinAcu returns a boolean if a field has been set.

### GetMaxAcu

`func (o *ResizeApplicationDatabaseRequest) GetMaxAcu() float32`

GetMaxAcu returns the MaxAcu field if non-nil, zero value otherwise.

### GetMaxAcuOk

`func (o *ResizeApplicationDatabaseRequest) GetMaxAcuOk() (*float32, bool)`

GetMaxAcuOk returns a tuple with the MaxAcu field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaxAcu

`func (o *ResizeApplicationDatabaseRequest) SetMaxAcu(v float32)`

SetMaxAcu sets MaxAcu field to given value.

### HasMaxAcu

`func (o *ResizeApplicationDatabaseRequest) HasMaxAcu() bool`

HasMaxAcu returns a boolean if a field has been set.

### GetSecondsUntilAutoPause

`func (o *ResizeApplicationDatabaseRequest) GetSecondsUntilAutoPause() int32`

GetSecondsUntilAutoPause returns the SecondsUntilAutoPause field if non-nil, zero value otherwise.

### GetSecondsUntilAutoPauseOk

`func (o *ResizeApplicationDatabaseRequest) GetSecondsUntilAutoPauseOk() (*int32, bool)`

GetSecondsUntilAutoPauseOk returns a tuple with the SecondsUntilAutoPause field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSecondsUntilAutoPause

`func (o *ResizeApplicationDatabaseRequest) SetSecondsUntilAutoPause(v int32)`

SetSecondsUntilAutoPause sets SecondsUntilAutoPause field to given value.

### HasSecondsUntilAutoPause

`func (o *ResizeApplicationDatabaseRequest) HasSecondsUntilAutoPause() bool`

HasSecondsUntilAutoPause returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


