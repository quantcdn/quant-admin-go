# CreateOrchestrationRequestRetryPolicy

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**MaxRetries** | Pointer to **int32** | Maximum retry attempts per item for agent and tool items (retries 408, 429, 5xx and timeouts) | [optional] [default to 3]
**BackoffMs** | Pointer to **int32** | Base backoff in milliseconds; doubles per retry with jitter, capped at 30 seconds | [optional] [default to 1000]

## Methods

### NewCreateOrchestrationRequestRetryPolicy

`func NewCreateOrchestrationRequestRetryPolicy() *CreateOrchestrationRequestRetryPolicy`

NewCreateOrchestrationRequestRetryPolicy instantiates a new CreateOrchestrationRequestRetryPolicy object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreateOrchestrationRequestRetryPolicyWithDefaults

`func NewCreateOrchestrationRequestRetryPolicyWithDefaults() *CreateOrchestrationRequestRetryPolicy`

NewCreateOrchestrationRequestRetryPolicyWithDefaults instantiates a new CreateOrchestrationRequestRetryPolicy object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMaxRetries

`func (o *CreateOrchestrationRequestRetryPolicy) GetMaxRetries() int32`

GetMaxRetries returns the MaxRetries field if non-nil, zero value otherwise.

### GetMaxRetriesOk

`func (o *CreateOrchestrationRequestRetryPolicy) GetMaxRetriesOk() (*int32, bool)`

GetMaxRetriesOk returns a tuple with the MaxRetries field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaxRetries

`func (o *CreateOrchestrationRequestRetryPolicy) SetMaxRetries(v int32)`

SetMaxRetries sets MaxRetries field to given value.

### HasMaxRetries

`func (o *CreateOrchestrationRequestRetryPolicy) HasMaxRetries() bool`

HasMaxRetries returns a boolean if a field has been set.

### GetBackoffMs

`func (o *CreateOrchestrationRequestRetryPolicy) GetBackoffMs() int32`

GetBackoffMs returns the BackoffMs field if non-nil, zero value otherwise.

### GetBackoffMsOk

`func (o *CreateOrchestrationRequestRetryPolicy) GetBackoffMsOk() (*int32, bool)`

GetBackoffMsOk returns a tuple with the BackoffMs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBackoffMs

`func (o *CreateOrchestrationRequestRetryPolicy) SetBackoffMs(v int32)`

SetBackoffMs sets BackoffMs field to given value.

### HasBackoffMs

`func (o *CreateOrchestrationRequestRetryPolicy) HasBackoffMs() bool`

HasBackoffMs returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


