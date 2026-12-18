# CreateApplicationRequestDatabase

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Class** | Pointer to **string** | The database class. | [optional] [default to "rds-instance"]
**MaxAcu** | Pointer to **float32** | aurora-serverless only: the capacity ceiling in ACUs, in steps of 0.5. | [optional] [default to 4]
**Engine** | Pointer to **string** | Database engine type (MySQL 8.4, Postgres) | [optional] [default to "mysql"]
**InstanceClass** | Pointer to **string** | Database instance class. Burstable db.t4g.micro to db.t4g.2xlarge, or dedicated-CPU db.m7g.large, db.m7g.xlarge, db.m7g.2xlarge. | [optional] [default to "db.t4g.micro"]
**StorageGb** | Pointer to **int32** | Allocated storage in GiB. Storage autoscaling is on, up to 1000. | [optional] [default to 20]
**MultiAz** | Pointer to **bool** | Enable Multi-AZ deployment (higher availability and cost) | [optional] [default to false]

## Methods

### NewCreateApplicationRequestDatabase

`func NewCreateApplicationRequestDatabase() *CreateApplicationRequestDatabase`

NewCreateApplicationRequestDatabase instantiates a new CreateApplicationRequestDatabase object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreateApplicationRequestDatabaseWithDefaults

`func NewCreateApplicationRequestDatabaseWithDefaults() *CreateApplicationRequestDatabase`

NewCreateApplicationRequestDatabaseWithDefaults instantiates a new CreateApplicationRequestDatabase object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetClass

`func (o *CreateApplicationRequestDatabase) GetClass() string`

GetClass returns the Class field if non-nil, zero value otherwise.

### GetClassOk

`func (o *CreateApplicationRequestDatabase) GetClassOk() (*string, bool)`

GetClassOk returns a tuple with the Class field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClass

`func (o *CreateApplicationRequestDatabase) SetClass(v string)`

SetClass sets Class field to given value.

### HasClass

`func (o *CreateApplicationRequestDatabase) HasClass() bool`

HasClass returns a boolean if a field has been set.

### GetMaxAcu

`func (o *CreateApplicationRequestDatabase) GetMaxAcu() float32`

GetMaxAcu returns the MaxAcu field if non-nil, zero value otherwise.

### GetMaxAcuOk

`func (o *CreateApplicationRequestDatabase) GetMaxAcuOk() (*float32, bool)`

GetMaxAcuOk returns a tuple with the MaxAcu field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaxAcu

`func (o *CreateApplicationRequestDatabase) SetMaxAcu(v float32)`

SetMaxAcu sets MaxAcu field to given value.

### HasMaxAcu

`func (o *CreateApplicationRequestDatabase) HasMaxAcu() bool`

HasMaxAcu returns a boolean if a field has been set.

### GetEngine

`func (o *CreateApplicationRequestDatabase) GetEngine() string`

GetEngine returns the Engine field if non-nil, zero value otherwise.

### GetEngineOk

`func (o *CreateApplicationRequestDatabase) GetEngineOk() (*string, bool)`

GetEngineOk returns a tuple with the Engine field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEngine

`func (o *CreateApplicationRequestDatabase) SetEngine(v string)`

SetEngine sets Engine field to given value.

### HasEngine

`func (o *CreateApplicationRequestDatabase) HasEngine() bool`

HasEngine returns a boolean if a field has been set.

### GetInstanceClass

`func (o *CreateApplicationRequestDatabase) GetInstanceClass() string`

GetInstanceClass returns the InstanceClass field if non-nil, zero value otherwise.

### GetInstanceClassOk

`func (o *CreateApplicationRequestDatabase) GetInstanceClassOk() (*string, bool)`

GetInstanceClassOk returns a tuple with the InstanceClass field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInstanceClass

`func (o *CreateApplicationRequestDatabase) SetInstanceClass(v string)`

SetInstanceClass sets InstanceClass field to given value.

### HasInstanceClass

`func (o *CreateApplicationRequestDatabase) HasInstanceClass() bool`

HasInstanceClass returns a boolean if a field has been set.

### GetStorageGb

`func (o *CreateApplicationRequestDatabase) GetStorageGb() int32`

GetStorageGb returns the StorageGb field if non-nil, zero value otherwise.

### GetStorageGbOk

`func (o *CreateApplicationRequestDatabase) GetStorageGbOk() (*int32, bool)`

GetStorageGbOk returns a tuple with the StorageGb field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStorageGb

`func (o *CreateApplicationRequestDatabase) SetStorageGb(v int32)`

SetStorageGb sets StorageGb field to given value.

### HasStorageGb

`func (o *CreateApplicationRequestDatabase) HasStorageGb() bool`

HasStorageGb returns a boolean if a field has been set.

### GetMultiAz

`func (o *CreateApplicationRequestDatabase) GetMultiAz() bool`

GetMultiAz returns the MultiAz field if non-nil, zero value otherwise.

### GetMultiAzOk

`func (o *CreateApplicationRequestDatabase) GetMultiAzOk() (*bool, bool)`

GetMultiAzOk returns a tuple with the MultiAz field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMultiAz

`func (o *CreateApplicationRequestDatabase) SetMultiAz(v bool)`

SetMultiAz sets MultiAz field to given value.

### HasMultiAz

`func (o *CreateApplicationRequestDatabase) HasMultiAz() bool`

HasMultiAz returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


