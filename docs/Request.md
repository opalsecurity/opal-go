# Request

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | The unique identifier of the request. | 
**CreatedAt** | **time.Time** | The date and time the request was created. | 
**UpdatedAt** | **time.Time** | The date and time the request was last updated. | 
**RequesterId** | **string** | The unique identifier of the user who created the request. | 
**InitiatedByUserId** | Pointer to **string** | The unique identifier of the user the caller asserted asked for this access. Unverified - Opal records the claim as given. Absent unless the caller supplied it. | [optional] 
**TargetUserId** | Pointer to **string** | The unique identifier of the user who is the target of the request. | [optional] 
**TargetGroupId** | Pointer to **string** | The unique identifier of the group who is the target of the request. | [optional] 
**Status** | [**RequestStatusEnum**](RequestStatusEnum.md) | The status of the request. | 
**Source** | Pointer to **string** | The channel that created the request. Omitted when the source was not recorded. MCP counts only OAuth sessions. An agent using an API token or a person&#39;s credentials is counted as API, CLI, or WEB. | [optional] 
**Reason** | **string** | The reason for the request. | 
**DurationMinutes** | Pointer to **int32** | The duration of the request in minutes. | [optional] 
**ScheduledAccessStartAt** | Pointer to **time.Time** | When access is scheduled to begin. Null if access begins as soon as the request is approved. | [optional] 
**Revision** | Pointer to **int32** | How many times the requester has edited the request. Pass it as &#x60;expected_revision&#x60; when approving so the approval fails if the request changed after you loaded it. | [optional] 
**RequestedItemsList** | Pointer to [**[]RequestedItem**](RequestedItem.md) | The list of targets for the request. Items a reviewer denied individually are omitted. | [optional] 
**CustomFieldsResponses** | Pointer to [**[]RequestCustomFieldResponse**](RequestCustomFieldResponse.md) | The responses given to the custom fields associated to the request | [optional] 
**Stages** | Pointer to [**RequestItemStages**](RequestItemStages.md) | The stages configuration for this request | [optional] 
**ReviewerStages** | Pointer to [**RequestReviewerStages**](RequestReviewerStages.md) |  | [optional] 

## Methods

### NewRequest

`func NewRequest(id string, createdAt time.Time, updatedAt time.Time, requesterId string, status RequestStatusEnum, reason string, ) *Request`

NewRequest instantiates a new Request object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewRequestWithDefaults

`func NewRequestWithDefaults() *Request`

NewRequestWithDefaults instantiates a new Request object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *Request) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *Request) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *Request) SetId(v string)`

SetId sets Id field to given value.


### GetCreatedAt

`func (o *Request) GetCreatedAt() time.Time`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *Request) GetCreatedAtOk() (*time.Time, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *Request) SetCreatedAt(v time.Time)`

SetCreatedAt sets CreatedAt field to given value.


### GetUpdatedAt

`func (o *Request) GetUpdatedAt() time.Time`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *Request) GetUpdatedAtOk() (*time.Time, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *Request) SetUpdatedAt(v time.Time)`

SetUpdatedAt sets UpdatedAt field to given value.


### GetRequesterId

`func (o *Request) GetRequesterId() string`

GetRequesterId returns the RequesterId field if non-nil, zero value otherwise.

### GetRequesterIdOk

`func (o *Request) GetRequesterIdOk() (*string, bool)`

GetRequesterIdOk returns a tuple with the RequesterId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequesterId

`func (o *Request) SetRequesterId(v string)`

SetRequesterId sets RequesterId field to given value.


### GetInitiatedByUserId

`func (o *Request) GetInitiatedByUserId() string`

GetInitiatedByUserId returns the InitiatedByUserId field if non-nil, zero value otherwise.

### GetInitiatedByUserIdOk

`func (o *Request) GetInitiatedByUserIdOk() (*string, bool)`

GetInitiatedByUserIdOk returns a tuple with the InitiatedByUserId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInitiatedByUserId

`func (o *Request) SetInitiatedByUserId(v string)`

SetInitiatedByUserId sets InitiatedByUserId field to given value.

### HasInitiatedByUserId

`func (o *Request) HasInitiatedByUserId() bool`

HasInitiatedByUserId returns a boolean if a field has been set.

### GetTargetUserId

`func (o *Request) GetTargetUserId() string`

GetTargetUserId returns the TargetUserId field if non-nil, zero value otherwise.

### GetTargetUserIdOk

`func (o *Request) GetTargetUserIdOk() (*string, bool)`

GetTargetUserIdOk returns a tuple with the TargetUserId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTargetUserId

`func (o *Request) SetTargetUserId(v string)`

SetTargetUserId sets TargetUserId field to given value.

### HasTargetUserId

`func (o *Request) HasTargetUserId() bool`

HasTargetUserId returns a boolean if a field has been set.

### GetTargetGroupId

`func (o *Request) GetTargetGroupId() string`

GetTargetGroupId returns the TargetGroupId field if non-nil, zero value otherwise.

### GetTargetGroupIdOk

`func (o *Request) GetTargetGroupIdOk() (*string, bool)`

GetTargetGroupIdOk returns a tuple with the TargetGroupId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTargetGroupId

`func (o *Request) SetTargetGroupId(v string)`

SetTargetGroupId sets TargetGroupId field to given value.

### HasTargetGroupId

`func (o *Request) HasTargetGroupId() bool`

HasTargetGroupId returns a boolean if a field has been set.

### GetStatus

`func (o *Request) GetStatus() RequestStatusEnum`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *Request) GetStatusOk() (*RequestStatusEnum, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *Request) SetStatus(v RequestStatusEnum)`

SetStatus sets Status field to given value.


### GetSource

`func (o *Request) GetSource() string`

GetSource returns the Source field if non-nil, zero value otherwise.

### GetSourceOk

`func (o *Request) GetSourceOk() (*string, bool)`

GetSourceOk returns a tuple with the Source field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSource

`func (o *Request) SetSource(v string)`

SetSource sets Source field to given value.

### HasSource

`func (o *Request) HasSource() bool`

HasSource returns a boolean if a field has been set.

### GetReason

`func (o *Request) GetReason() string`

GetReason returns the Reason field if non-nil, zero value otherwise.

### GetReasonOk

`func (o *Request) GetReasonOk() (*string, bool)`

GetReasonOk returns a tuple with the Reason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReason

`func (o *Request) SetReason(v string)`

SetReason sets Reason field to given value.


### GetDurationMinutes

`func (o *Request) GetDurationMinutes() int32`

GetDurationMinutes returns the DurationMinutes field if non-nil, zero value otherwise.

### GetDurationMinutesOk

`func (o *Request) GetDurationMinutesOk() (*int32, bool)`

GetDurationMinutesOk returns a tuple with the DurationMinutes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDurationMinutes

`func (o *Request) SetDurationMinutes(v int32)`

SetDurationMinutes sets DurationMinutes field to given value.

### HasDurationMinutes

`func (o *Request) HasDurationMinutes() bool`

HasDurationMinutes returns a boolean if a field has been set.

### GetScheduledAccessStartAt

`func (o *Request) GetScheduledAccessStartAt() time.Time`

GetScheduledAccessStartAt returns the ScheduledAccessStartAt field if non-nil, zero value otherwise.

### GetScheduledAccessStartAtOk

`func (o *Request) GetScheduledAccessStartAtOk() (*time.Time, bool)`

GetScheduledAccessStartAtOk returns a tuple with the ScheduledAccessStartAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScheduledAccessStartAt

`func (o *Request) SetScheduledAccessStartAt(v time.Time)`

SetScheduledAccessStartAt sets ScheduledAccessStartAt field to given value.

### HasScheduledAccessStartAt

`func (o *Request) HasScheduledAccessStartAt() bool`

HasScheduledAccessStartAt returns a boolean if a field has been set.

### GetRevision

`func (o *Request) GetRevision() int32`

GetRevision returns the Revision field if non-nil, zero value otherwise.

### GetRevisionOk

`func (o *Request) GetRevisionOk() (*int32, bool)`

GetRevisionOk returns a tuple with the Revision field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRevision

`func (o *Request) SetRevision(v int32)`

SetRevision sets Revision field to given value.

### HasRevision

`func (o *Request) HasRevision() bool`

HasRevision returns a boolean if a field has been set.

### GetRequestedItemsList

`func (o *Request) GetRequestedItemsList() []RequestedItem`

GetRequestedItemsList returns the RequestedItemsList field if non-nil, zero value otherwise.

### GetRequestedItemsListOk

`func (o *Request) GetRequestedItemsListOk() (*[]RequestedItem, bool)`

GetRequestedItemsListOk returns a tuple with the RequestedItemsList field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequestedItemsList

`func (o *Request) SetRequestedItemsList(v []RequestedItem)`

SetRequestedItemsList sets RequestedItemsList field to given value.

### HasRequestedItemsList

`func (o *Request) HasRequestedItemsList() bool`

HasRequestedItemsList returns a boolean if a field has been set.

### GetCustomFieldsResponses

`func (o *Request) GetCustomFieldsResponses() []RequestCustomFieldResponse`

GetCustomFieldsResponses returns the CustomFieldsResponses field if non-nil, zero value otherwise.

### GetCustomFieldsResponsesOk

`func (o *Request) GetCustomFieldsResponsesOk() (*[]RequestCustomFieldResponse, bool)`

GetCustomFieldsResponsesOk returns a tuple with the CustomFieldsResponses field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomFieldsResponses

`func (o *Request) SetCustomFieldsResponses(v []RequestCustomFieldResponse)`

SetCustomFieldsResponses sets CustomFieldsResponses field to given value.

### HasCustomFieldsResponses

`func (o *Request) HasCustomFieldsResponses() bool`

HasCustomFieldsResponses returns a boolean if a field has been set.

### GetStages

`func (o *Request) GetStages() RequestItemStages`

GetStages returns the Stages field if non-nil, zero value otherwise.

### GetStagesOk

`func (o *Request) GetStagesOk() (*RequestItemStages, bool)`

GetStagesOk returns a tuple with the Stages field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStages

`func (o *Request) SetStages(v RequestItemStages)`

SetStages sets Stages field to given value.

### HasStages

`func (o *Request) HasStages() bool`

HasStages returns a boolean if a field has been set.

### GetReviewerStages

`func (o *Request) GetReviewerStages() RequestReviewerStages`

GetReviewerStages returns the ReviewerStages field if non-nil, zero value otherwise.

### GetReviewerStagesOk

`func (o *Request) GetReviewerStagesOk() (*RequestReviewerStages, bool)`

GetReviewerStagesOk returns a tuple with the ReviewerStages field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReviewerStages

`func (o *Request) SetReviewerStages(v RequestReviewerStages)`

SetReviewerStages sets ReviewerStages field to given value.

### HasReviewerStages

`func (o *Request) HasReviewerStages() bool`

HasReviewerStages returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


