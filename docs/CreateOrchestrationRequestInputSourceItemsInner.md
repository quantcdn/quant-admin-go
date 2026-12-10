# CreateOrchestrationRequestInputSourceItemsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ItemKey** | Pointer to **string** | Caller-chosen item key, unique within the orchestration. Identifies the item in the batch results. Defaults to &#x60;item-&lt;position&gt;&#x60;. | [optional] 

## Methods

### NewCreateOrchestrationRequestInputSourceItemsInner

`func NewCreateOrchestrationRequestInputSourceItemsInner() *CreateOrchestrationRequestInputSourceItemsInner`

NewCreateOrchestrationRequestInputSourceItemsInner instantiates a new CreateOrchestrationRequestInputSourceItemsInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreateOrchestrationRequestInputSourceItemsInnerWithDefaults

`func NewCreateOrchestrationRequestInputSourceItemsInnerWithDefaults() *CreateOrchestrationRequestInputSourceItemsInner`

NewCreateOrchestrationRequestInputSourceItemsInnerWithDefaults instantiates a new CreateOrchestrationRequestInputSourceItemsInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetItemKey

`func (o *CreateOrchestrationRequestInputSourceItemsInner) GetItemKey() string`

GetItemKey returns the ItemKey field if non-nil, zero value otherwise.

### GetItemKeyOk

`func (o *CreateOrchestrationRequestInputSourceItemsInner) GetItemKeyOk() (*string, bool)`

GetItemKeyOk returns a tuple with the ItemKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetItemKey

`func (o *CreateOrchestrationRequestInputSourceItemsInner) SetItemKey(v string)`

SetItemKey sets ItemKey field to given value.

### HasItemKey

`func (o *CreateOrchestrationRequestInputSourceItemsInner) HasItemKey() bool`

HasItemKey returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


