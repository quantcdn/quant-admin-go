# PromoteApplicationDatabaseResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Message** | Pointer to **string** |  | [optional] 
**OrgName** | Pointer to **string** |  | [optional] 
**AppName** | Pointer to **string** |  | [optional] 
**Active** | Pointer to **string** | The database now in use. | [optional] 
**Previous** | Pointer to **string** | The database kept for rollback. Absent when there was none. | [optional] 
**Environments** | Pointer to **[]string** | Every environment that uses the database. | [optional] 
**Redeployed** | Pointer to **[]string** | Environments whose service was updated onto a new task definition revision with a forced new deployment. | [optional] 
**RedeployQueued** | Pointer to **[]string** | Environments whose redeploy did not fit the request&#39;s time budget and was queued. Not done yet; a failure is only logged. | [optional] 
**RedeployFailed** | Pointer to [**[]PromoteApplicationDatabaseResponseRedeployFailedInner**](PromoteApplicationDatabaseResponseRedeployFailedInner.md) | Environments whose redeploy could not be started. The switch is done; they still run the previous revision, which still works. | [optional] 
**UpToDate** | Pointer to **[]string** | Environments that needed no redeploy: already on the new revision, or without a running service. | [optional] 
**RedeployRequired** | Pointer to **[]string** | redeployFailed plus redeployQueued: the environments that still run the previous task definition. | [optional] 
**Warnings** | Pointer to **[]string** | Environments whose variables could not be updated. Repeat the request. | [optional] 
**Note** | Pointer to **string** |  | [optional] 

## Methods

### NewPromoteApplicationDatabaseResponse

`func NewPromoteApplicationDatabaseResponse() *PromoteApplicationDatabaseResponse`

NewPromoteApplicationDatabaseResponse instantiates a new PromoteApplicationDatabaseResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPromoteApplicationDatabaseResponseWithDefaults

`func NewPromoteApplicationDatabaseResponseWithDefaults() *PromoteApplicationDatabaseResponse`

NewPromoteApplicationDatabaseResponseWithDefaults instantiates a new PromoteApplicationDatabaseResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMessage

`func (o *PromoteApplicationDatabaseResponse) GetMessage() string`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *PromoteApplicationDatabaseResponse) GetMessageOk() (*string, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *PromoteApplicationDatabaseResponse) SetMessage(v string)`

SetMessage sets Message field to given value.

### HasMessage

`func (o *PromoteApplicationDatabaseResponse) HasMessage() bool`

HasMessage returns a boolean if a field has been set.

### GetOrgName

`func (o *PromoteApplicationDatabaseResponse) GetOrgName() string`

GetOrgName returns the OrgName field if non-nil, zero value otherwise.

### GetOrgNameOk

`func (o *PromoteApplicationDatabaseResponse) GetOrgNameOk() (*string, bool)`

GetOrgNameOk returns a tuple with the OrgName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrgName

`func (o *PromoteApplicationDatabaseResponse) SetOrgName(v string)`

SetOrgName sets OrgName field to given value.

### HasOrgName

`func (o *PromoteApplicationDatabaseResponse) HasOrgName() bool`

HasOrgName returns a boolean if a field has been set.

### GetAppName

`func (o *PromoteApplicationDatabaseResponse) GetAppName() string`

GetAppName returns the AppName field if non-nil, zero value otherwise.

### GetAppNameOk

`func (o *PromoteApplicationDatabaseResponse) GetAppNameOk() (*string, bool)`

GetAppNameOk returns a tuple with the AppName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAppName

`func (o *PromoteApplicationDatabaseResponse) SetAppName(v string)`

SetAppName sets AppName field to given value.

### HasAppName

`func (o *PromoteApplicationDatabaseResponse) HasAppName() bool`

HasAppName returns a boolean if a field has been set.

### GetActive

`func (o *PromoteApplicationDatabaseResponse) GetActive() string`

GetActive returns the Active field if non-nil, zero value otherwise.

### GetActiveOk

`func (o *PromoteApplicationDatabaseResponse) GetActiveOk() (*string, bool)`

GetActiveOk returns a tuple with the Active field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActive

`func (o *PromoteApplicationDatabaseResponse) SetActive(v string)`

SetActive sets Active field to given value.

### HasActive

`func (o *PromoteApplicationDatabaseResponse) HasActive() bool`

HasActive returns a boolean if a field has been set.

### GetPrevious

`func (o *PromoteApplicationDatabaseResponse) GetPrevious() string`

GetPrevious returns the Previous field if non-nil, zero value otherwise.

### GetPreviousOk

`func (o *PromoteApplicationDatabaseResponse) GetPreviousOk() (*string, bool)`

GetPreviousOk returns a tuple with the Previous field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrevious

`func (o *PromoteApplicationDatabaseResponse) SetPrevious(v string)`

SetPrevious sets Previous field to given value.

### HasPrevious

`func (o *PromoteApplicationDatabaseResponse) HasPrevious() bool`

HasPrevious returns a boolean if a field has been set.

### GetEnvironments

`func (o *PromoteApplicationDatabaseResponse) GetEnvironments() []string`

GetEnvironments returns the Environments field if non-nil, zero value otherwise.

### GetEnvironmentsOk

`func (o *PromoteApplicationDatabaseResponse) GetEnvironmentsOk() (*[]string, bool)`

GetEnvironmentsOk returns a tuple with the Environments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnvironments

`func (o *PromoteApplicationDatabaseResponse) SetEnvironments(v []string)`

SetEnvironments sets Environments field to given value.

### HasEnvironments

`func (o *PromoteApplicationDatabaseResponse) HasEnvironments() bool`

HasEnvironments returns a boolean if a field has been set.

### GetRedeployed

`func (o *PromoteApplicationDatabaseResponse) GetRedeployed() []string`

GetRedeployed returns the Redeployed field if non-nil, zero value otherwise.

### GetRedeployedOk

`func (o *PromoteApplicationDatabaseResponse) GetRedeployedOk() (*[]string, bool)`

GetRedeployedOk returns a tuple with the Redeployed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRedeployed

`func (o *PromoteApplicationDatabaseResponse) SetRedeployed(v []string)`

SetRedeployed sets Redeployed field to given value.

### HasRedeployed

`func (o *PromoteApplicationDatabaseResponse) HasRedeployed() bool`

HasRedeployed returns a boolean if a field has been set.

### GetRedeployQueued

`func (o *PromoteApplicationDatabaseResponse) GetRedeployQueued() []string`

GetRedeployQueued returns the RedeployQueued field if non-nil, zero value otherwise.

### GetRedeployQueuedOk

`func (o *PromoteApplicationDatabaseResponse) GetRedeployQueuedOk() (*[]string, bool)`

GetRedeployQueuedOk returns a tuple with the RedeployQueued field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRedeployQueued

`func (o *PromoteApplicationDatabaseResponse) SetRedeployQueued(v []string)`

SetRedeployQueued sets RedeployQueued field to given value.

### HasRedeployQueued

`func (o *PromoteApplicationDatabaseResponse) HasRedeployQueued() bool`

HasRedeployQueued returns a boolean if a field has been set.

### GetRedeployFailed

`func (o *PromoteApplicationDatabaseResponse) GetRedeployFailed() []PromoteApplicationDatabaseResponseRedeployFailedInner`

GetRedeployFailed returns the RedeployFailed field if non-nil, zero value otherwise.

### GetRedeployFailedOk

`func (o *PromoteApplicationDatabaseResponse) GetRedeployFailedOk() (*[]PromoteApplicationDatabaseResponseRedeployFailedInner, bool)`

GetRedeployFailedOk returns a tuple with the RedeployFailed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRedeployFailed

`func (o *PromoteApplicationDatabaseResponse) SetRedeployFailed(v []PromoteApplicationDatabaseResponseRedeployFailedInner)`

SetRedeployFailed sets RedeployFailed field to given value.

### HasRedeployFailed

`func (o *PromoteApplicationDatabaseResponse) HasRedeployFailed() bool`

HasRedeployFailed returns a boolean if a field has been set.

### GetUpToDate

`func (o *PromoteApplicationDatabaseResponse) GetUpToDate() []string`

GetUpToDate returns the UpToDate field if non-nil, zero value otherwise.

### GetUpToDateOk

`func (o *PromoteApplicationDatabaseResponse) GetUpToDateOk() (*[]string, bool)`

GetUpToDateOk returns a tuple with the UpToDate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpToDate

`func (o *PromoteApplicationDatabaseResponse) SetUpToDate(v []string)`

SetUpToDate sets UpToDate field to given value.

### HasUpToDate

`func (o *PromoteApplicationDatabaseResponse) HasUpToDate() bool`

HasUpToDate returns a boolean if a field has been set.

### GetRedeployRequired

`func (o *PromoteApplicationDatabaseResponse) GetRedeployRequired() []string`

GetRedeployRequired returns the RedeployRequired field if non-nil, zero value otherwise.

### GetRedeployRequiredOk

`func (o *PromoteApplicationDatabaseResponse) GetRedeployRequiredOk() (*[]string, bool)`

GetRedeployRequiredOk returns a tuple with the RedeployRequired field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRedeployRequired

`func (o *PromoteApplicationDatabaseResponse) SetRedeployRequired(v []string)`

SetRedeployRequired sets RedeployRequired field to given value.

### HasRedeployRequired

`func (o *PromoteApplicationDatabaseResponse) HasRedeployRequired() bool`

HasRedeployRequired returns a boolean if a field has been set.

### GetWarnings

`func (o *PromoteApplicationDatabaseResponse) GetWarnings() []string`

GetWarnings returns the Warnings field if non-nil, zero value otherwise.

### GetWarningsOk

`func (o *PromoteApplicationDatabaseResponse) GetWarningsOk() (*[]string, bool)`

GetWarningsOk returns a tuple with the Warnings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWarnings

`func (o *PromoteApplicationDatabaseResponse) SetWarnings(v []string)`

SetWarnings sets Warnings field to given value.

### HasWarnings

`func (o *PromoteApplicationDatabaseResponse) HasWarnings() bool`

HasWarnings returns a boolean if a field has been set.

### GetNote

`func (o *PromoteApplicationDatabaseResponse) GetNote() string`

GetNote returns the Note field if non-nil, zero value otherwise.

### GetNoteOk

`func (o *PromoteApplicationDatabaseResponse) GetNoteOk() (*string, bool)`

GetNoteOk returns a tuple with the Note field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNote

`func (o *PromoteApplicationDatabaseResponse) SetNote(v string)`

SetNote sets Note field to given value.

### HasNote

`func (o *PromoteApplicationDatabaseResponse) HasNote() bool`

HasNote returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


