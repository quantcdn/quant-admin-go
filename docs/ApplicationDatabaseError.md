# ApplicationDatabaseError

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Message** | Pointer to **string** |  | [optional] 
**Operation** | Pointer to **string** | 409 only: the operation that holds the application&#39;s lock. | [optional] 
**Requested** | Pointer to **string** | 409 only: the operation that was refused. | [optional] 
**InstanceId** | Pointer to **string** | 409 only: the pending or previous database that blocks the request, or the provision in flight. | [optional] 
**StatusUrl** | Pointer to **string** | 409 only: for a provision in flight, the path to poll on the platform (this API serves it at the database route). | [optional] 
**Environments** | Pointer to **[]string** | Promote 409 only: the environments that have no user, or unreadable credentials, on the instance. | [optional] 
**Errors** | Pointer to **[]string** | Delete 500 only: what could not be cleaned up. | [optional] 

## Methods

### NewApplicationDatabaseError

`func NewApplicationDatabaseError() *ApplicationDatabaseError`

NewApplicationDatabaseError instantiates a new ApplicationDatabaseError object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewApplicationDatabaseErrorWithDefaults

`func NewApplicationDatabaseErrorWithDefaults() *ApplicationDatabaseError`

NewApplicationDatabaseErrorWithDefaults instantiates a new ApplicationDatabaseError object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMessage

`func (o *ApplicationDatabaseError) GetMessage() string`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *ApplicationDatabaseError) GetMessageOk() (*string, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *ApplicationDatabaseError) SetMessage(v string)`

SetMessage sets Message field to given value.

### HasMessage

`func (o *ApplicationDatabaseError) HasMessage() bool`

HasMessage returns a boolean if a field has been set.

### GetOperation

`func (o *ApplicationDatabaseError) GetOperation() string`

GetOperation returns the Operation field if non-nil, zero value otherwise.

### GetOperationOk

`func (o *ApplicationDatabaseError) GetOperationOk() (*string, bool)`

GetOperationOk returns a tuple with the Operation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOperation

`func (o *ApplicationDatabaseError) SetOperation(v string)`

SetOperation sets Operation field to given value.

### HasOperation

`func (o *ApplicationDatabaseError) HasOperation() bool`

HasOperation returns a boolean if a field has been set.

### GetRequested

`func (o *ApplicationDatabaseError) GetRequested() string`

GetRequested returns the Requested field if non-nil, zero value otherwise.

### GetRequestedOk

`func (o *ApplicationDatabaseError) GetRequestedOk() (*string, bool)`

GetRequestedOk returns a tuple with the Requested field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequested

`func (o *ApplicationDatabaseError) SetRequested(v string)`

SetRequested sets Requested field to given value.

### HasRequested

`func (o *ApplicationDatabaseError) HasRequested() bool`

HasRequested returns a boolean if a field has been set.

### GetInstanceId

`func (o *ApplicationDatabaseError) GetInstanceId() string`

GetInstanceId returns the InstanceId field if non-nil, zero value otherwise.

### GetInstanceIdOk

`func (o *ApplicationDatabaseError) GetInstanceIdOk() (*string, bool)`

GetInstanceIdOk returns a tuple with the InstanceId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInstanceId

`func (o *ApplicationDatabaseError) SetInstanceId(v string)`

SetInstanceId sets InstanceId field to given value.

### HasInstanceId

`func (o *ApplicationDatabaseError) HasInstanceId() bool`

HasInstanceId returns a boolean if a field has been set.

### GetStatusUrl

`func (o *ApplicationDatabaseError) GetStatusUrl() string`

GetStatusUrl returns the StatusUrl field if non-nil, zero value otherwise.

### GetStatusUrlOk

`func (o *ApplicationDatabaseError) GetStatusUrlOk() (*string, bool)`

GetStatusUrlOk returns a tuple with the StatusUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatusUrl

`func (o *ApplicationDatabaseError) SetStatusUrl(v string)`

SetStatusUrl sets StatusUrl field to given value.

### HasStatusUrl

`func (o *ApplicationDatabaseError) HasStatusUrl() bool`

HasStatusUrl returns a boolean if a field has been set.

### GetEnvironments

`func (o *ApplicationDatabaseError) GetEnvironments() []string`

GetEnvironments returns the Environments field if non-nil, zero value otherwise.

### GetEnvironmentsOk

`func (o *ApplicationDatabaseError) GetEnvironmentsOk() (*[]string, bool)`

GetEnvironmentsOk returns a tuple with the Environments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnvironments

`func (o *ApplicationDatabaseError) SetEnvironments(v []string)`

SetEnvironments sets Environments field to given value.

### HasEnvironments

`func (o *ApplicationDatabaseError) HasEnvironments() bool`

HasEnvironments returns a boolean if a field has been set.

### GetErrors

`func (o *ApplicationDatabaseError) GetErrors() []string`

GetErrors returns the Errors field if non-nil, zero value otherwise.

### GetErrorsOk

`func (o *ApplicationDatabaseError) GetErrorsOk() (*[]string, bool)`

GetErrorsOk returns a tuple with the Errors field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetErrors

`func (o *ApplicationDatabaseError) SetErrors(v []string)`

SetErrors sets Errors field to given value.

### HasErrors

`func (o *ApplicationDatabaseError) HasErrors() bool`

HasErrors returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


