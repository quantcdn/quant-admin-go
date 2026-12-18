# ApplicationEnvironmentsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**EnvName** | Pointer to **string** | Environment name | [optional] 
**Status** | Pointer to **NullableString** | Service status, or CREATING or FAILED while the environment is created | [optional] 
**DeploymentStatus** | Pointer to **NullableString** | COMPLETED, IN_PROGRESS, FAILED or CREATING | [optional] 
**DesiredCount** | Pointer to **NullableInt32** | Desired task count | [optional] 
**RunningCount** | Pointer to **NullableInt32** | Running task count | [optional] 
**CreationStatus** | Pointer to **NullableString** | Present while the environment is created, and after a failed create | [optional] 
**CurrentStep** | Pointer to **NullableString** | The create step in progress | [optional] 
**ErrorMessage** | Pointer to **NullableString** | Why the create failed | [optional] 

## Methods

### NewApplicationEnvironmentsInner

`func NewApplicationEnvironmentsInner() *ApplicationEnvironmentsInner`

NewApplicationEnvironmentsInner instantiates a new ApplicationEnvironmentsInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewApplicationEnvironmentsInnerWithDefaults

`func NewApplicationEnvironmentsInnerWithDefaults() *ApplicationEnvironmentsInner`

NewApplicationEnvironmentsInnerWithDefaults instantiates a new ApplicationEnvironmentsInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetEnvName

`func (o *ApplicationEnvironmentsInner) GetEnvName() string`

GetEnvName returns the EnvName field if non-nil, zero value otherwise.

### GetEnvNameOk

`func (o *ApplicationEnvironmentsInner) GetEnvNameOk() (*string, bool)`

GetEnvNameOk returns a tuple with the EnvName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnvName

`func (o *ApplicationEnvironmentsInner) SetEnvName(v string)`

SetEnvName sets EnvName field to given value.

### HasEnvName

`func (o *ApplicationEnvironmentsInner) HasEnvName() bool`

HasEnvName returns a boolean if a field has been set.

### GetStatus

`func (o *ApplicationEnvironmentsInner) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *ApplicationEnvironmentsInner) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *ApplicationEnvironmentsInner) SetStatus(v string)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *ApplicationEnvironmentsInner) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### SetStatusNil

`func (o *ApplicationEnvironmentsInner) SetStatusNil(b bool)`

 SetStatusNil sets the value for Status to be an explicit nil

### UnsetStatus
`func (o *ApplicationEnvironmentsInner) UnsetStatus()`

UnsetStatus ensures that no value is present for Status, not even an explicit nil
### GetDeploymentStatus

`func (o *ApplicationEnvironmentsInner) GetDeploymentStatus() string`

GetDeploymentStatus returns the DeploymentStatus field if non-nil, zero value otherwise.

### GetDeploymentStatusOk

`func (o *ApplicationEnvironmentsInner) GetDeploymentStatusOk() (*string, bool)`

GetDeploymentStatusOk returns a tuple with the DeploymentStatus field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeploymentStatus

`func (o *ApplicationEnvironmentsInner) SetDeploymentStatus(v string)`

SetDeploymentStatus sets DeploymentStatus field to given value.

### HasDeploymentStatus

`func (o *ApplicationEnvironmentsInner) HasDeploymentStatus() bool`

HasDeploymentStatus returns a boolean if a field has been set.

### SetDeploymentStatusNil

`func (o *ApplicationEnvironmentsInner) SetDeploymentStatusNil(b bool)`

 SetDeploymentStatusNil sets the value for DeploymentStatus to be an explicit nil

### UnsetDeploymentStatus
`func (o *ApplicationEnvironmentsInner) UnsetDeploymentStatus()`

UnsetDeploymentStatus ensures that no value is present for DeploymentStatus, not even an explicit nil
### GetDesiredCount

`func (o *ApplicationEnvironmentsInner) GetDesiredCount() int32`

GetDesiredCount returns the DesiredCount field if non-nil, zero value otherwise.

### GetDesiredCountOk

`func (o *ApplicationEnvironmentsInner) GetDesiredCountOk() (*int32, bool)`

GetDesiredCountOk returns a tuple with the DesiredCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDesiredCount

`func (o *ApplicationEnvironmentsInner) SetDesiredCount(v int32)`

SetDesiredCount sets DesiredCount field to given value.

### HasDesiredCount

`func (o *ApplicationEnvironmentsInner) HasDesiredCount() bool`

HasDesiredCount returns a boolean if a field has been set.

### SetDesiredCountNil

`func (o *ApplicationEnvironmentsInner) SetDesiredCountNil(b bool)`

 SetDesiredCountNil sets the value for DesiredCount to be an explicit nil

### UnsetDesiredCount
`func (o *ApplicationEnvironmentsInner) UnsetDesiredCount()`

UnsetDesiredCount ensures that no value is present for DesiredCount, not even an explicit nil
### GetRunningCount

`func (o *ApplicationEnvironmentsInner) GetRunningCount() int32`

GetRunningCount returns the RunningCount field if non-nil, zero value otherwise.

### GetRunningCountOk

`func (o *ApplicationEnvironmentsInner) GetRunningCountOk() (*int32, bool)`

GetRunningCountOk returns a tuple with the RunningCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRunningCount

`func (o *ApplicationEnvironmentsInner) SetRunningCount(v int32)`

SetRunningCount sets RunningCount field to given value.

### HasRunningCount

`func (o *ApplicationEnvironmentsInner) HasRunningCount() bool`

HasRunningCount returns a boolean if a field has been set.

### SetRunningCountNil

`func (o *ApplicationEnvironmentsInner) SetRunningCountNil(b bool)`

 SetRunningCountNil sets the value for RunningCount to be an explicit nil

### UnsetRunningCount
`func (o *ApplicationEnvironmentsInner) UnsetRunningCount()`

UnsetRunningCount ensures that no value is present for RunningCount, not even an explicit nil
### GetCreationStatus

`func (o *ApplicationEnvironmentsInner) GetCreationStatus() string`

GetCreationStatus returns the CreationStatus field if non-nil, zero value otherwise.

### GetCreationStatusOk

`func (o *ApplicationEnvironmentsInner) GetCreationStatusOk() (*string, bool)`

GetCreationStatusOk returns a tuple with the CreationStatus field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreationStatus

`func (o *ApplicationEnvironmentsInner) SetCreationStatus(v string)`

SetCreationStatus sets CreationStatus field to given value.

### HasCreationStatus

`func (o *ApplicationEnvironmentsInner) HasCreationStatus() bool`

HasCreationStatus returns a boolean if a field has been set.

### SetCreationStatusNil

`func (o *ApplicationEnvironmentsInner) SetCreationStatusNil(b bool)`

 SetCreationStatusNil sets the value for CreationStatus to be an explicit nil

### UnsetCreationStatus
`func (o *ApplicationEnvironmentsInner) UnsetCreationStatus()`

UnsetCreationStatus ensures that no value is present for CreationStatus, not even an explicit nil
### GetCurrentStep

`func (o *ApplicationEnvironmentsInner) GetCurrentStep() string`

GetCurrentStep returns the CurrentStep field if non-nil, zero value otherwise.

### GetCurrentStepOk

`func (o *ApplicationEnvironmentsInner) GetCurrentStepOk() (*string, bool)`

GetCurrentStepOk returns a tuple with the CurrentStep field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCurrentStep

`func (o *ApplicationEnvironmentsInner) SetCurrentStep(v string)`

SetCurrentStep sets CurrentStep field to given value.

### HasCurrentStep

`func (o *ApplicationEnvironmentsInner) HasCurrentStep() bool`

HasCurrentStep returns a boolean if a field has been set.

### SetCurrentStepNil

`func (o *ApplicationEnvironmentsInner) SetCurrentStepNil(b bool)`

 SetCurrentStepNil sets the value for CurrentStep to be an explicit nil

### UnsetCurrentStep
`func (o *ApplicationEnvironmentsInner) UnsetCurrentStep()`

UnsetCurrentStep ensures that no value is present for CurrentStep, not even an explicit nil
### GetErrorMessage

`func (o *ApplicationEnvironmentsInner) GetErrorMessage() string`

GetErrorMessage returns the ErrorMessage field if non-nil, zero value otherwise.

### GetErrorMessageOk

`func (o *ApplicationEnvironmentsInner) GetErrorMessageOk() (*string, bool)`

GetErrorMessageOk returns a tuple with the ErrorMessage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetErrorMessage

`func (o *ApplicationEnvironmentsInner) SetErrorMessage(v string)`

SetErrorMessage sets ErrorMessage field to given value.

### HasErrorMessage

`func (o *ApplicationEnvironmentsInner) HasErrorMessage() bool`

HasErrorMessage returns a boolean if a field has been set.

### SetErrorMessageNil

`func (o *ApplicationEnvironmentsInner) SetErrorMessageNil(b bool)`

 SetErrorMessageNil sets the value for ErrorMessage to be an explicit nil

### UnsetErrorMessage
`func (o *ApplicationEnvironmentsInner) UnsetErrorMessage()`

UnsetErrorMessage ensures that no value is present for ErrorMessage, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


