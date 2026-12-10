# ListOrchestrationBatches200Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**OrchestrationId** | Pointer to **string** |  | [optional] 
**Status** | Pointer to **string** | Current orchestration status | [optional] 
**Progress** | Pointer to **map[string]interface{}** | Orchestration progress counters | [optional] 
**Batches** | Pointer to [**[]ListOrchestrationBatches200ResponseBatchesInner**](ListOrchestrationBatches200ResponseBatchesInner.md) |  | [optional] 
**NextToken** | Pointer to **int32** | Batch index to pass as &#x60;startAfter&#x60; to fetch the next page. Absent on the last page. | [optional] 
**NextCursor** | Pointer to **string** | Deprecated alias of &#x60;nextToken&#x60; as a string, for clients written before &#x60;startAfter&#x60;. Pass it as &#x60;cursor&#x60; or &#x60;startAfter&#x60;. | [optional] 

## Methods

### NewListOrchestrationBatches200Response

`func NewListOrchestrationBatches200Response() *ListOrchestrationBatches200Response`

NewListOrchestrationBatches200Response instantiates a new ListOrchestrationBatches200Response object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListOrchestrationBatches200ResponseWithDefaults

`func NewListOrchestrationBatches200ResponseWithDefaults() *ListOrchestrationBatches200Response`

NewListOrchestrationBatches200ResponseWithDefaults instantiates a new ListOrchestrationBatches200Response object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetOrchestrationId

`func (o *ListOrchestrationBatches200Response) GetOrchestrationId() string`

GetOrchestrationId returns the OrchestrationId field if non-nil, zero value otherwise.

### GetOrchestrationIdOk

`func (o *ListOrchestrationBatches200Response) GetOrchestrationIdOk() (*string, bool)`

GetOrchestrationIdOk returns a tuple with the OrchestrationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrchestrationId

`func (o *ListOrchestrationBatches200Response) SetOrchestrationId(v string)`

SetOrchestrationId sets OrchestrationId field to given value.

### HasOrchestrationId

`func (o *ListOrchestrationBatches200Response) HasOrchestrationId() bool`

HasOrchestrationId returns a boolean if a field has been set.

### GetStatus

`func (o *ListOrchestrationBatches200Response) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *ListOrchestrationBatches200Response) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *ListOrchestrationBatches200Response) SetStatus(v string)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *ListOrchestrationBatches200Response) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### GetProgress

`func (o *ListOrchestrationBatches200Response) GetProgress() map[string]interface{}`

GetProgress returns the Progress field if non-nil, zero value otherwise.

### GetProgressOk

`func (o *ListOrchestrationBatches200Response) GetProgressOk() (*map[string]interface{}, bool)`

GetProgressOk returns a tuple with the Progress field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProgress

`func (o *ListOrchestrationBatches200Response) SetProgress(v map[string]interface{})`

SetProgress sets Progress field to given value.

### HasProgress

`func (o *ListOrchestrationBatches200Response) HasProgress() bool`

HasProgress returns a boolean if a field has been set.

### GetBatches

`func (o *ListOrchestrationBatches200Response) GetBatches() []ListOrchestrationBatches200ResponseBatchesInner`

GetBatches returns the Batches field if non-nil, zero value otherwise.

### GetBatchesOk

`func (o *ListOrchestrationBatches200Response) GetBatchesOk() (*[]ListOrchestrationBatches200ResponseBatchesInner, bool)`

GetBatchesOk returns a tuple with the Batches field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBatches

`func (o *ListOrchestrationBatches200Response) SetBatches(v []ListOrchestrationBatches200ResponseBatchesInner)`

SetBatches sets Batches field to given value.

### HasBatches

`func (o *ListOrchestrationBatches200Response) HasBatches() bool`

HasBatches returns a boolean if a field has been set.

### GetNextToken

`func (o *ListOrchestrationBatches200Response) GetNextToken() int32`

GetNextToken returns the NextToken field if non-nil, zero value otherwise.

### GetNextTokenOk

`func (o *ListOrchestrationBatches200Response) GetNextTokenOk() (*int32, bool)`

GetNextTokenOk returns a tuple with the NextToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNextToken

`func (o *ListOrchestrationBatches200Response) SetNextToken(v int32)`

SetNextToken sets NextToken field to given value.

### HasNextToken

`func (o *ListOrchestrationBatches200Response) HasNextToken() bool`

HasNextToken returns a boolean if a field has been set.

### GetNextCursor

`func (o *ListOrchestrationBatches200Response) GetNextCursor() string`

GetNextCursor returns the NextCursor field if non-nil, zero value otherwise.

### GetNextCursorOk

`func (o *ListOrchestrationBatches200Response) GetNextCursorOk() (*string, bool)`

GetNextCursorOk returns a tuple with the NextCursor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNextCursor

`func (o *ListOrchestrationBatches200Response) SetNextCursor(v string)`

SetNextCursor sets NextCursor field to given value.

### HasNextCursor

`func (o *ListOrchestrationBatches200Response) HasNextCursor() bool`

HasNextCursor returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


