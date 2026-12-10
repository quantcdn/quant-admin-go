# ListOrchestrationBatches200ResponseBatchesInnerResultsInnerOutcome

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Status** | Pointer to **string** |  | [optional] 
**Output** | Pointer to **interface{}** | The item&#39;s result. Present when &#x60;status&#x60; is &#x60;succeeded&#x60;. | [optional] 
**Error** | Pointer to [**ListOrchestrationBatches200ResponseBatchesInnerResultsInnerOutcomeError**](ListOrchestrationBatches200ResponseBatchesInnerResultsInnerOutcomeError.md) |  | [optional] 

## Methods

### NewListOrchestrationBatches200ResponseBatchesInnerResultsInnerOutcome

`func NewListOrchestrationBatches200ResponseBatchesInnerResultsInnerOutcome() *ListOrchestrationBatches200ResponseBatchesInnerResultsInnerOutcome`

NewListOrchestrationBatches200ResponseBatchesInnerResultsInnerOutcome instantiates a new ListOrchestrationBatches200ResponseBatchesInnerResultsInnerOutcome object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListOrchestrationBatches200ResponseBatchesInnerResultsInnerOutcomeWithDefaults

`func NewListOrchestrationBatches200ResponseBatchesInnerResultsInnerOutcomeWithDefaults() *ListOrchestrationBatches200ResponseBatchesInnerResultsInnerOutcome`

NewListOrchestrationBatches200ResponseBatchesInnerResultsInnerOutcomeWithDefaults instantiates a new ListOrchestrationBatches200ResponseBatchesInnerResultsInnerOutcome object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetStatus

`func (o *ListOrchestrationBatches200ResponseBatchesInnerResultsInnerOutcome) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *ListOrchestrationBatches200ResponseBatchesInnerResultsInnerOutcome) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *ListOrchestrationBatches200ResponseBatchesInnerResultsInnerOutcome) SetStatus(v string)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *ListOrchestrationBatches200ResponseBatchesInnerResultsInnerOutcome) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### GetOutput

`func (o *ListOrchestrationBatches200ResponseBatchesInnerResultsInnerOutcome) GetOutput() interface{}`

GetOutput returns the Output field if non-nil, zero value otherwise.

### GetOutputOk

`func (o *ListOrchestrationBatches200ResponseBatchesInnerResultsInnerOutcome) GetOutputOk() (*interface{}, bool)`

GetOutputOk returns a tuple with the Output field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOutput

`func (o *ListOrchestrationBatches200ResponseBatchesInnerResultsInnerOutcome) SetOutput(v interface{})`

SetOutput sets Output field to given value.

### HasOutput

`func (o *ListOrchestrationBatches200ResponseBatchesInnerResultsInnerOutcome) HasOutput() bool`

HasOutput returns a boolean if a field has been set.

### SetOutputNil

`func (o *ListOrchestrationBatches200ResponseBatchesInnerResultsInnerOutcome) SetOutputNil(b bool)`

 SetOutputNil sets the value for Output to be an explicit nil

### UnsetOutput
`func (o *ListOrchestrationBatches200ResponseBatchesInnerResultsInnerOutcome) UnsetOutput()`

UnsetOutput ensures that no value is present for Output, not even an explicit nil
### GetError

`func (o *ListOrchestrationBatches200ResponseBatchesInnerResultsInnerOutcome) GetError() ListOrchestrationBatches200ResponseBatchesInnerResultsInnerOutcomeError`

GetError returns the Error field if non-nil, zero value otherwise.

### GetErrorOk

`func (o *ListOrchestrationBatches200ResponseBatchesInnerResultsInnerOutcome) GetErrorOk() (*ListOrchestrationBatches200ResponseBatchesInnerResultsInnerOutcomeError, bool)`

GetErrorOk returns a tuple with the Error field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetError

`func (o *ListOrchestrationBatches200ResponseBatchesInnerResultsInnerOutcome) SetError(v ListOrchestrationBatches200ResponseBatchesInnerResultsInnerOutcomeError)`

SetError sets Error field to given value.

### HasError

`func (o *ListOrchestrationBatches200ResponseBatchesInnerResultsInnerOutcome) HasError() bool`

HasError returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


