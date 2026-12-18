# ApplicationDeploymentInformationInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DeploymentId** | Pointer to **string** | Deprecated: not returned | [optional] 
**TaskDefinitionArn** | Pointer to **string** | Deprecated: not returned | [optional] 
**CreatedAt** | Pointer to **time.Time** | Deployment creation timestamp | [optional] 
**UpdatedAt** | Pointer to **NullableTime** | Last change to the deployment | [optional] 
**Status** | Pointer to **string** | Deployment status: PRIMARY, ACTIVE or INACTIVE | [optional] 
**RolloutState** | Pointer to **NullableString** | IN_PROGRESS, COMPLETED or FAILED | [optional] 
**RolloutStateReason** | Pointer to **NullableString** | Why the rollout is in its state | [optional] 
**DesiredCount** | Pointer to **NullableInt32** | Tasks the deployment wants | [optional] 
**PendingCount** | Pointer to **NullableInt32** | Tasks that are starting | [optional] 
**RunningCount** | Pointer to **NullableInt32** | Tasks that run | [optional] 
**FailedTasks** | Pointer to **NullableInt32** | Tasks that failed to start | [optional] 
**ImageTag** | Pointer to **string** | Deprecated: not returned | [optional] 

## Methods

### NewApplicationDeploymentInformationInner

`func NewApplicationDeploymentInformationInner() *ApplicationDeploymentInformationInner`

NewApplicationDeploymentInformationInner instantiates a new ApplicationDeploymentInformationInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewApplicationDeploymentInformationInnerWithDefaults

`func NewApplicationDeploymentInformationInnerWithDefaults() *ApplicationDeploymentInformationInner`

NewApplicationDeploymentInformationInnerWithDefaults instantiates a new ApplicationDeploymentInformationInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDeploymentId

`func (o *ApplicationDeploymentInformationInner) GetDeploymentId() string`

GetDeploymentId returns the DeploymentId field if non-nil, zero value otherwise.

### GetDeploymentIdOk

`func (o *ApplicationDeploymentInformationInner) GetDeploymentIdOk() (*string, bool)`

GetDeploymentIdOk returns a tuple with the DeploymentId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeploymentId

`func (o *ApplicationDeploymentInformationInner) SetDeploymentId(v string)`

SetDeploymentId sets DeploymentId field to given value.

### HasDeploymentId

`func (o *ApplicationDeploymentInformationInner) HasDeploymentId() bool`

HasDeploymentId returns a boolean if a field has been set.

### GetTaskDefinitionArn

`func (o *ApplicationDeploymentInformationInner) GetTaskDefinitionArn() string`

GetTaskDefinitionArn returns the TaskDefinitionArn field if non-nil, zero value otherwise.

### GetTaskDefinitionArnOk

`func (o *ApplicationDeploymentInformationInner) GetTaskDefinitionArnOk() (*string, bool)`

GetTaskDefinitionArnOk returns a tuple with the TaskDefinitionArn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTaskDefinitionArn

`func (o *ApplicationDeploymentInformationInner) SetTaskDefinitionArn(v string)`

SetTaskDefinitionArn sets TaskDefinitionArn field to given value.

### HasTaskDefinitionArn

`func (o *ApplicationDeploymentInformationInner) HasTaskDefinitionArn() bool`

HasTaskDefinitionArn returns a boolean if a field has been set.

### GetCreatedAt

`func (o *ApplicationDeploymentInformationInner) GetCreatedAt() time.Time`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *ApplicationDeploymentInformationInner) GetCreatedAtOk() (*time.Time, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *ApplicationDeploymentInformationInner) SetCreatedAt(v time.Time)`

SetCreatedAt sets CreatedAt field to given value.

### HasCreatedAt

`func (o *ApplicationDeploymentInformationInner) HasCreatedAt() bool`

HasCreatedAt returns a boolean if a field has been set.

### GetUpdatedAt

`func (o *ApplicationDeploymentInformationInner) GetUpdatedAt() time.Time`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *ApplicationDeploymentInformationInner) GetUpdatedAtOk() (*time.Time, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *ApplicationDeploymentInformationInner) SetUpdatedAt(v time.Time)`

SetUpdatedAt sets UpdatedAt field to given value.

### HasUpdatedAt

`func (o *ApplicationDeploymentInformationInner) HasUpdatedAt() bool`

HasUpdatedAt returns a boolean if a field has been set.

### SetUpdatedAtNil

`func (o *ApplicationDeploymentInformationInner) SetUpdatedAtNil(b bool)`

 SetUpdatedAtNil sets the value for UpdatedAt to be an explicit nil

### UnsetUpdatedAt
`func (o *ApplicationDeploymentInformationInner) UnsetUpdatedAt()`

UnsetUpdatedAt ensures that no value is present for UpdatedAt, not even an explicit nil
### GetStatus

`func (o *ApplicationDeploymentInformationInner) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *ApplicationDeploymentInformationInner) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *ApplicationDeploymentInformationInner) SetStatus(v string)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *ApplicationDeploymentInformationInner) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### GetRolloutState

`func (o *ApplicationDeploymentInformationInner) GetRolloutState() string`

GetRolloutState returns the RolloutState field if non-nil, zero value otherwise.

### GetRolloutStateOk

`func (o *ApplicationDeploymentInformationInner) GetRolloutStateOk() (*string, bool)`

GetRolloutStateOk returns a tuple with the RolloutState field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRolloutState

`func (o *ApplicationDeploymentInformationInner) SetRolloutState(v string)`

SetRolloutState sets RolloutState field to given value.

### HasRolloutState

`func (o *ApplicationDeploymentInformationInner) HasRolloutState() bool`

HasRolloutState returns a boolean if a field has been set.

### SetRolloutStateNil

`func (o *ApplicationDeploymentInformationInner) SetRolloutStateNil(b bool)`

 SetRolloutStateNil sets the value for RolloutState to be an explicit nil

### UnsetRolloutState
`func (o *ApplicationDeploymentInformationInner) UnsetRolloutState()`

UnsetRolloutState ensures that no value is present for RolloutState, not even an explicit nil
### GetRolloutStateReason

`func (o *ApplicationDeploymentInformationInner) GetRolloutStateReason() string`

GetRolloutStateReason returns the RolloutStateReason field if non-nil, zero value otherwise.

### GetRolloutStateReasonOk

`func (o *ApplicationDeploymentInformationInner) GetRolloutStateReasonOk() (*string, bool)`

GetRolloutStateReasonOk returns a tuple with the RolloutStateReason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRolloutStateReason

`func (o *ApplicationDeploymentInformationInner) SetRolloutStateReason(v string)`

SetRolloutStateReason sets RolloutStateReason field to given value.

### HasRolloutStateReason

`func (o *ApplicationDeploymentInformationInner) HasRolloutStateReason() bool`

HasRolloutStateReason returns a boolean if a field has been set.

### SetRolloutStateReasonNil

`func (o *ApplicationDeploymentInformationInner) SetRolloutStateReasonNil(b bool)`

 SetRolloutStateReasonNil sets the value for RolloutStateReason to be an explicit nil

### UnsetRolloutStateReason
`func (o *ApplicationDeploymentInformationInner) UnsetRolloutStateReason()`

UnsetRolloutStateReason ensures that no value is present for RolloutStateReason, not even an explicit nil
### GetDesiredCount

`func (o *ApplicationDeploymentInformationInner) GetDesiredCount() int32`

GetDesiredCount returns the DesiredCount field if non-nil, zero value otherwise.

### GetDesiredCountOk

`func (o *ApplicationDeploymentInformationInner) GetDesiredCountOk() (*int32, bool)`

GetDesiredCountOk returns a tuple with the DesiredCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDesiredCount

`func (o *ApplicationDeploymentInformationInner) SetDesiredCount(v int32)`

SetDesiredCount sets DesiredCount field to given value.

### HasDesiredCount

`func (o *ApplicationDeploymentInformationInner) HasDesiredCount() bool`

HasDesiredCount returns a boolean if a field has been set.

### SetDesiredCountNil

`func (o *ApplicationDeploymentInformationInner) SetDesiredCountNil(b bool)`

 SetDesiredCountNil sets the value for DesiredCount to be an explicit nil

### UnsetDesiredCount
`func (o *ApplicationDeploymentInformationInner) UnsetDesiredCount()`

UnsetDesiredCount ensures that no value is present for DesiredCount, not even an explicit nil
### GetPendingCount

`func (o *ApplicationDeploymentInformationInner) GetPendingCount() int32`

GetPendingCount returns the PendingCount field if non-nil, zero value otherwise.

### GetPendingCountOk

`func (o *ApplicationDeploymentInformationInner) GetPendingCountOk() (*int32, bool)`

GetPendingCountOk returns a tuple with the PendingCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPendingCount

`func (o *ApplicationDeploymentInformationInner) SetPendingCount(v int32)`

SetPendingCount sets PendingCount field to given value.

### HasPendingCount

`func (o *ApplicationDeploymentInformationInner) HasPendingCount() bool`

HasPendingCount returns a boolean if a field has been set.

### SetPendingCountNil

`func (o *ApplicationDeploymentInformationInner) SetPendingCountNil(b bool)`

 SetPendingCountNil sets the value for PendingCount to be an explicit nil

### UnsetPendingCount
`func (o *ApplicationDeploymentInformationInner) UnsetPendingCount()`

UnsetPendingCount ensures that no value is present for PendingCount, not even an explicit nil
### GetRunningCount

`func (o *ApplicationDeploymentInformationInner) GetRunningCount() int32`

GetRunningCount returns the RunningCount field if non-nil, zero value otherwise.

### GetRunningCountOk

`func (o *ApplicationDeploymentInformationInner) GetRunningCountOk() (*int32, bool)`

GetRunningCountOk returns a tuple with the RunningCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRunningCount

`func (o *ApplicationDeploymentInformationInner) SetRunningCount(v int32)`

SetRunningCount sets RunningCount field to given value.

### HasRunningCount

`func (o *ApplicationDeploymentInformationInner) HasRunningCount() bool`

HasRunningCount returns a boolean if a field has been set.

### SetRunningCountNil

`func (o *ApplicationDeploymentInformationInner) SetRunningCountNil(b bool)`

 SetRunningCountNil sets the value for RunningCount to be an explicit nil

### UnsetRunningCount
`func (o *ApplicationDeploymentInformationInner) UnsetRunningCount()`

UnsetRunningCount ensures that no value is present for RunningCount, not even an explicit nil
### GetFailedTasks

`func (o *ApplicationDeploymentInformationInner) GetFailedTasks() int32`

GetFailedTasks returns the FailedTasks field if non-nil, zero value otherwise.

### GetFailedTasksOk

`func (o *ApplicationDeploymentInformationInner) GetFailedTasksOk() (*int32, bool)`

GetFailedTasksOk returns a tuple with the FailedTasks field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFailedTasks

`func (o *ApplicationDeploymentInformationInner) SetFailedTasks(v int32)`

SetFailedTasks sets FailedTasks field to given value.

### HasFailedTasks

`func (o *ApplicationDeploymentInformationInner) HasFailedTasks() bool`

HasFailedTasks returns a boolean if a field has been set.

### SetFailedTasksNil

`func (o *ApplicationDeploymentInformationInner) SetFailedTasksNil(b bool)`

 SetFailedTasksNil sets the value for FailedTasks to be an explicit nil

### UnsetFailedTasks
`func (o *ApplicationDeploymentInformationInner) UnsetFailedTasks()`

UnsetFailedTasks ensures that no value is present for FailedTasks, not even an explicit nil
### GetImageTag

`func (o *ApplicationDeploymentInformationInner) GetImageTag() string`

GetImageTag returns the ImageTag field if non-nil, zero value otherwise.

### GetImageTagOk

`func (o *ApplicationDeploymentInformationInner) GetImageTagOk() (*string, bool)`

GetImageTagOk returns a tuple with the ImageTag field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetImageTag

`func (o *ApplicationDeploymentInformationInner) SetImageTag(v string)`

SetImageTag sets ImageTag field to given value.

### HasImageTag

`func (o *ApplicationDeploymentInformationInner) HasImageTag() bool`

HasImageTag returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


