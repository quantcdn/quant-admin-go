# ApplicationDatabaseInstance

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**InstanceId** | Pointer to **string** |  | [optional] 
**Role** | Pointer to **string** |  | [optional] 
**Status** | Pointer to **string** | Poll this for a database being added. | [optional] 
**StatusMessage** | Pointer to **string** | Why a database failed. | [optional] 
**Engine** | Pointer to **string** |  | [optional] 
**Class** | Pointer to **string** | Present for an Aurora Serverless cluster only. Absent: an RDS instance. A serverless database has minAcu, maxAcu and secondsUntilAutoPause and no instanceClass, storageGb, multiAz or pendingModifications; rdsStatus is the cluster status. | [optional] 
**MinAcu** | Pointer to **float32** | aurora-serverless only. | [optional] 
**MaxAcu** | Pointer to **float32** | aurora-serverless only. | [optional] 
**SecondsUntilAutoPause** | Pointer to **int32** | aurora-serverless only. | [optional] 
**RdsStatus** | Pointer to **string** | The live instance status. Absent when it could not be read. | [optional] 
**Endpoint** | Pointer to **string** |  | [optional] 
**Port** | Pointer to **int32** |  | [optional] 
**InstanceClass** | Pointer to **string** |  | [optional] 
**StorageGb** | Pointer to **int32** |  | [optional] 
**MultiAz** | Pointer to **bool** |  | [optional] 
**PendingModifications** | Pointer to [**ApplicationDatabaseInstancePendingModifications**](ApplicationDatabaseInstancePendingModifications.md) |  | [optional] 
**CreatedAt** | Pointer to **int64** | Unix epoch milliseconds. | [optional] 
**RetiredAt** | Pointer to **int64** | previous only: when it stopped being the active database. | [optional] 
**Environments** | Pointer to **[]string** | next only: the environments that have a user on this instance. | [optional] 
**EnvironmentCredentialsSecrets** | Pointer to [**[]ApplicationDatabaseInstanceEnvironmentCredentialsSecretsInner**](ApplicationDatabaseInstanceEnvironmentCredentialsSecretsInner.md) | next only: the names of the secrets that hold each environment&#39;s credentials for this instance. Names, never values. | [optional] 
**EnvironmentVariables** | Pointer to **[]string** | next only: DB_NEXT_HOST, DB_NEXT_PORT, DB_NEXT_DATABASE, DB_NEXT_ENGINE. | [optional] 
**EnvironmentSecretReferences** | Pointer to **[]string** | next only: DB_NEXT_USERNAME and DB_NEXT_PASSWORD, secret references to the per-environment secrets above. Never values. | [optional] 

## Methods

### NewApplicationDatabaseInstance

`func NewApplicationDatabaseInstance() *ApplicationDatabaseInstance`

NewApplicationDatabaseInstance instantiates a new ApplicationDatabaseInstance object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewApplicationDatabaseInstanceWithDefaults

`func NewApplicationDatabaseInstanceWithDefaults() *ApplicationDatabaseInstance`

NewApplicationDatabaseInstanceWithDefaults instantiates a new ApplicationDatabaseInstance object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetInstanceId

`func (o *ApplicationDatabaseInstance) GetInstanceId() string`

GetInstanceId returns the InstanceId field if non-nil, zero value otherwise.

### GetInstanceIdOk

`func (o *ApplicationDatabaseInstance) GetInstanceIdOk() (*string, bool)`

GetInstanceIdOk returns a tuple with the InstanceId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInstanceId

`func (o *ApplicationDatabaseInstance) SetInstanceId(v string)`

SetInstanceId sets InstanceId field to given value.

### HasInstanceId

`func (o *ApplicationDatabaseInstance) HasInstanceId() bool`

HasInstanceId returns a boolean if a field has been set.

### GetRole

`func (o *ApplicationDatabaseInstance) GetRole() string`

GetRole returns the Role field if non-nil, zero value otherwise.

### GetRoleOk

`func (o *ApplicationDatabaseInstance) GetRoleOk() (*string, bool)`

GetRoleOk returns a tuple with the Role field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRole

`func (o *ApplicationDatabaseInstance) SetRole(v string)`

SetRole sets Role field to given value.

### HasRole

`func (o *ApplicationDatabaseInstance) HasRole() bool`

HasRole returns a boolean if a field has been set.

### GetStatus

`func (o *ApplicationDatabaseInstance) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *ApplicationDatabaseInstance) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *ApplicationDatabaseInstance) SetStatus(v string)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *ApplicationDatabaseInstance) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### GetStatusMessage

`func (o *ApplicationDatabaseInstance) GetStatusMessage() string`

GetStatusMessage returns the StatusMessage field if non-nil, zero value otherwise.

### GetStatusMessageOk

`func (o *ApplicationDatabaseInstance) GetStatusMessageOk() (*string, bool)`

GetStatusMessageOk returns a tuple with the StatusMessage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatusMessage

`func (o *ApplicationDatabaseInstance) SetStatusMessage(v string)`

SetStatusMessage sets StatusMessage field to given value.

### HasStatusMessage

`func (o *ApplicationDatabaseInstance) HasStatusMessage() bool`

HasStatusMessage returns a boolean if a field has been set.

### GetEngine

`func (o *ApplicationDatabaseInstance) GetEngine() string`

GetEngine returns the Engine field if non-nil, zero value otherwise.

### GetEngineOk

`func (o *ApplicationDatabaseInstance) GetEngineOk() (*string, bool)`

GetEngineOk returns a tuple with the Engine field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEngine

`func (o *ApplicationDatabaseInstance) SetEngine(v string)`

SetEngine sets Engine field to given value.

### HasEngine

`func (o *ApplicationDatabaseInstance) HasEngine() bool`

HasEngine returns a boolean if a field has been set.

### GetClass

`func (o *ApplicationDatabaseInstance) GetClass() string`

GetClass returns the Class field if non-nil, zero value otherwise.

### GetClassOk

`func (o *ApplicationDatabaseInstance) GetClassOk() (*string, bool)`

GetClassOk returns a tuple with the Class field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClass

`func (o *ApplicationDatabaseInstance) SetClass(v string)`

SetClass sets Class field to given value.

### HasClass

`func (o *ApplicationDatabaseInstance) HasClass() bool`

HasClass returns a boolean if a field has been set.

### GetMinAcu

`func (o *ApplicationDatabaseInstance) GetMinAcu() float32`

GetMinAcu returns the MinAcu field if non-nil, zero value otherwise.

### GetMinAcuOk

`func (o *ApplicationDatabaseInstance) GetMinAcuOk() (*float32, bool)`

GetMinAcuOk returns a tuple with the MinAcu field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMinAcu

`func (o *ApplicationDatabaseInstance) SetMinAcu(v float32)`

SetMinAcu sets MinAcu field to given value.

### HasMinAcu

`func (o *ApplicationDatabaseInstance) HasMinAcu() bool`

HasMinAcu returns a boolean if a field has been set.

### GetMaxAcu

`func (o *ApplicationDatabaseInstance) GetMaxAcu() float32`

GetMaxAcu returns the MaxAcu field if non-nil, zero value otherwise.

### GetMaxAcuOk

`func (o *ApplicationDatabaseInstance) GetMaxAcuOk() (*float32, bool)`

GetMaxAcuOk returns a tuple with the MaxAcu field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaxAcu

`func (o *ApplicationDatabaseInstance) SetMaxAcu(v float32)`

SetMaxAcu sets MaxAcu field to given value.

### HasMaxAcu

`func (o *ApplicationDatabaseInstance) HasMaxAcu() bool`

HasMaxAcu returns a boolean if a field has been set.

### GetSecondsUntilAutoPause

`func (o *ApplicationDatabaseInstance) GetSecondsUntilAutoPause() int32`

GetSecondsUntilAutoPause returns the SecondsUntilAutoPause field if non-nil, zero value otherwise.

### GetSecondsUntilAutoPauseOk

`func (o *ApplicationDatabaseInstance) GetSecondsUntilAutoPauseOk() (*int32, bool)`

GetSecondsUntilAutoPauseOk returns a tuple with the SecondsUntilAutoPause field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSecondsUntilAutoPause

`func (o *ApplicationDatabaseInstance) SetSecondsUntilAutoPause(v int32)`

SetSecondsUntilAutoPause sets SecondsUntilAutoPause field to given value.

### HasSecondsUntilAutoPause

`func (o *ApplicationDatabaseInstance) HasSecondsUntilAutoPause() bool`

HasSecondsUntilAutoPause returns a boolean if a field has been set.

### GetRdsStatus

`func (o *ApplicationDatabaseInstance) GetRdsStatus() string`

GetRdsStatus returns the RdsStatus field if non-nil, zero value otherwise.

### GetRdsStatusOk

`func (o *ApplicationDatabaseInstance) GetRdsStatusOk() (*string, bool)`

GetRdsStatusOk returns a tuple with the RdsStatus field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRdsStatus

`func (o *ApplicationDatabaseInstance) SetRdsStatus(v string)`

SetRdsStatus sets RdsStatus field to given value.

### HasRdsStatus

`func (o *ApplicationDatabaseInstance) HasRdsStatus() bool`

HasRdsStatus returns a boolean if a field has been set.

### GetEndpoint

`func (o *ApplicationDatabaseInstance) GetEndpoint() string`

GetEndpoint returns the Endpoint field if non-nil, zero value otherwise.

### GetEndpointOk

`func (o *ApplicationDatabaseInstance) GetEndpointOk() (*string, bool)`

GetEndpointOk returns a tuple with the Endpoint field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndpoint

`func (o *ApplicationDatabaseInstance) SetEndpoint(v string)`

SetEndpoint sets Endpoint field to given value.

### HasEndpoint

`func (o *ApplicationDatabaseInstance) HasEndpoint() bool`

HasEndpoint returns a boolean if a field has been set.

### GetPort

`func (o *ApplicationDatabaseInstance) GetPort() int32`

GetPort returns the Port field if non-nil, zero value otherwise.

### GetPortOk

`func (o *ApplicationDatabaseInstance) GetPortOk() (*int32, bool)`

GetPortOk returns a tuple with the Port field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPort

`func (o *ApplicationDatabaseInstance) SetPort(v int32)`

SetPort sets Port field to given value.

### HasPort

`func (o *ApplicationDatabaseInstance) HasPort() bool`

HasPort returns a boolean if a field has been set.

### GetInstanceClass

`func (o *ApplicationDatabaseInstance) GetInstanceClass() string`

GetInstanceClass returns the InstanceClass field if non-nil, zero value otherwise.

### GetInstanceClassOk

`func (o *ApplicationDatabaseInstance) GetInstanceClassOk() (*string, bool)`

GetInstanceClassOk returns a tuple with the InstanceClass field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInstanceClass

`func (o *ApplicationDatabaseInstance) SetInstanceClass(v string)`

SetInstanceClass sets InstanceClass field to given value.

### HasInstanceClass

`func (o *ApplicationDatabaseInstance) HasInstanceClass() bool`

HasInstanceClass returns a boolean if a field has been set.

### GetStorageGb

`func (o *ApplicationDatabaseInstance) GetStorageGb() int32`

GetStorageGb returns the StorageGb field if non-nil, zero value otherwise.

### GetStorageGbOk

`func (o *ApplicationDatabaseInstance) GetStorageGbOk() (*int32, bool)`

GetStorageGbOk returns a tuple with the StorageGb field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStorageGb

`func (o *ApplicationDatabaseInstance) SetStorageGb(v int32)`

SetStorageGb sets StorageGb field to given value.

### HasStorageGb

`func (o *ApplicationDatabaseInstance) HasStorageGb() bool`

HasStorageGb returns a boolean if a field has been set.

### GetMultiAz

`func (o *ApplicationDatabaseInstance) GetMultiAz() bool`

GetMultiAz returns the MultiAz field if non-nil, zero value otherwise.

### GetMultiAzOk

`func (o *ApplicationDatabaseInstance) GetMultiAzOk() (*bool, bool)`

GetMultiAzOk returns a tuple with the MultiAz field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMultiAz

`func (o *ApplicationDatabaseInstance) SetMultiAz(v bool)`

SetMultiAz sets MultiAz field to given value.

### HasMultiAz

`func (o *ApplicationDatabaseInstance) HasMultiAz() bool`

HasMultiAz returns a boolean if a field has been set.

### GetPendingModifications

`func (o *ApplicationDatabaseInstance) GetPendingModifications() ApplicationDatabaseInstancePendingModifications`

GetPendingModifications returns the PendingModifications field if non-nil, zero value otherwise.

### GetPendingModificationsOk

`func (o *ApplicationDatabaseInstance) GetPendingModificationsOk() (*ApplicationDatabaseInstancePendingModifications, bool)`

GetPendingModificationsOk returns a tuple with the PendingModifications field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPendingModifications

`func (o *ApplicationDatabaseInstance) SetPendingModifications(v ApplicationDatabaseInstancePendingModifications)`

SetPendingModifications sets PendingModifications field to given value.

### HasPendingModifications

`func (o *ApplicationDatabaseInstance) HasPendingModifications() bool`

HasPendingModifications returns a boolean if a field has been set.

### GetCreatedAt

`func (o *ApplicationDatabaseInstance) GetCreatedAt() int64`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *ApplicationDatabaseInstance) GetCreatedAtOk() (*int64, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *ApplicationDatabaseInstance) SetCreatedAt(v int64)`

SetCreatedAt sets CreatedAt field to given value.

### HasCreatedAt

`func (o *ApplicationDatabaseInstance) HasCreatedAt() bool`

HasCreatedAt returns a boolean if a field has been set.

### GetRetiredAt

`func (o *ApplicationDatabaseInstance) GetRetiredAt() int64`

GetRetiredAt returns the RetiredAt field if non-nil, zero value otherwise.

### GetRetiredAtOk

`func (o *ApplicationDatabaseInstance) GetRetiredAtOk() (*int64, bool)`

GetRetiredAtOk returns a tuple with the RetiredAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRetiredAt

`func (o *ApplicationDatabaseInstance) SetRetiredAt(v int64)`

SetRetiredAt sets RetiredAt field to given value.

### HasRetiredAt

`func (o *ApplicationDatabaseInstance) HasRetiredAt() bool`

HasRetiredAt returns a boolean if a field has been set.

### GetEnvironments

`func (o *ApplicationDatabaseInstance) GetEnvironments() []string`

GetEnvironments returns the Environments field if non-nil, zero value otherwise.

### GetEnvironmentsOk

`func (o *ApplicationDatabaseInstance) GetEnvironmentsOk() (*[]string, bool)`

GetEnvironmentsOk returns a tuple with the Environments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnvironments

`func (o *ApplicationDatabaseInstance) SetEnvironments(v []string)`

SetEnvironments sets Environments field to given value.

### HasEnvironments

`func (o *ApplicationDatabaseInstance) HasEnvironments() bool`

HasEnvironments returns a boolean if a field has been set.

### GetEnvironmentCredentialsSecrets

`func (o *ApplicationDatabaseInstance) GetEnvironmentCredentialsSecrets() []ApplicationDatabaseInstanceEnvironmentCredentialsSecretsInner`

GetEnvironmentCredentialsSecrets returns the EnvironmentCredentialsSecrets field if non-nil, zero value otherwise.

### GetEnvironmentCredentialsSecretsOk

`func (o *ApplicationDatabaseInstance) GetEnvironmentCredentialsSecretsOk() (*[]ApplicationDatabaseInstanceEnvironmentCredentialsSecretsInner, bool)`

GetEnvironmentCredentialsSecretsOk returns a tuple with the EnvironmentCredentialsSecrets field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnvironmentCredentialsSecrets

`func (o *ApplicationDatabaseInstance) SetEnvironmentCredentialsSecrets(v []ApplicationDatabaseInstanceEnvironmentCredentialsSecretsInner)`

SetEnvironmentCredentialsSecrets sets EnvironmentCredentialsSecrets field to given value.

### HasEnvironmentCredentialsSecrets

`func (o *ApplicationDatabaseInstance) HasEnvironmentCredentialsSecrets() bool`

HasEnvironmentCredentialsSecrets returns a boolean if a field has been set.

### GetEnvironmentVariables

`func (o *ApplicationDatabaseInstance) GetEnvironmentVariables() []string`

GetEnvironmentVariables returns the EnvironmentVariables field if non-nil, zero value otherwise.

### GetEnvironmentVariablesOk

`func (o *ApplicationDatabaseInstance) GetEnvironmentVariablesOk() (*[]string, bool)`

GetEnvironmentVariablesOk returns a tuple with the EnvironmentVariables field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnvironmentVariables

`func (o *ApplicationDatabaseInstance) SetEnvironmentVariables(v []string)`

SetEnvironmentVariables sets EnvironmentVariables field to given value.

### HasEnvironmentVariables

`func (o *ApplicationDatabaseInstance) HasEnvironmentVariables() bool`

HasEnvironmentVariables returns a boolean if a field has been set.

### GetEnvironmentSecretReferences

`func (o *ApplicationDatabaseInstance) GetEnvironmentSecretReferences() []string`

GetEnvironmentSecretReferences returns the EnvironmentSecretReferences field if non-nil, zero value otherwise.

### GetEnvironmentSecretReferencesOk

`func (o *ApplicationDatabaseInstance) GetEnvironmentSecretReferencesOk() (*[]string, bool)`

GetEnvironmentSecretReferencesOk returns a tuple with the EnvironmentSecretReferences field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnvironmentSecretReferences

`func (o *ApplicationDatabaseInstance) SetEnvironmentSecretReferences(v []string)`

SetEnvironmentSecretReferences sets EnvironmentSecretReferences field to given value.

### HasEnvironmentSecretReferences

`func (o *ApplicationDatabaseInstance) HasEnvironmentSecretReferences() bool`

HasEnvironmentSecretReferences returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


