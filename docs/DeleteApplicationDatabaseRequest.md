# DeleteApplicationDatabaseRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AcknowledgeDataloss** | **bool** | Must be true: the database and its automated backups are deleted with no final snapshot. | 

## Methods

### NewDeleteApplicationDatabaseRequest

`func NewDeleteApplicationDatabaseRequest(acknowledgeDataloss bool, ) *DeleteApplicationDatabaseRequest`

NewDeleteApplicationDatabaseRequest instantiates a new DeleteApplicationDatabaseRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewDeleteApplicationDatabaseRequestWithDefaults

`func NewDeleteApplicationDatabaseRequestWithDefaults() *DeleteApplicationDatabaseRequest`

NewDeleteApplicationDatabaseRequestWithDefaults instantiates a new DeleteApplicationDatabaseRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAcknowledgeDataloss

`func (o *DeleteApplicationDatabaseRequest) GetAcknowledgeDataloss() bool`

GetAcknowledgeDataloss returns the AcknowledgeDataloss field if non-nil, zero value otherwise.

### GetAcknowledgeDatalossOk

`func (o *DeleteApplicationDatabaseRequest) GetAcknowledgeDatalossOk() (*bool, bool)`

GetAcknowledgeDatalossOk returns a tuple with the AcknowledgeDataloss field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAcknowledgeDataloss

`func (o *DeleteApplicationDatabaseRequest) SetAcknowledgeDataloss(v bool)`

SetAcknowledgeDataloss sets AcknowledgeDataloss field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


