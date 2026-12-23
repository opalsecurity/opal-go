# ScheduledGrant

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | The ID of the scheduled grant. | 
**Status** | [**ScheduledGrantStatusEnum**](ScheduledGrantStatusEnum.md) |  | 
**StartAt** | **time.Time** | When access is scheduled to begin. | 
**Expiration** | Pointer to **time.Time** | When the granted access expires. Null if it does not expire or if &#x60;duration_minutes&#x60; sets it. | [optional] 
**DurationMinutes** | Pointer to **int32** | How long access lasts after &#x60;start_at&#x60;. Null if the access does not expire. | [optional] 
**PrincipalId** | Pointer to **string** | The ID of the user or group that will receive access. | [optional] 
**PrincipalType** | Pointer to [**EntityTypeEnum**](EntityTypeEnum.md) |  | [optional] 
**EntityId** | Pointer to **string** | The ID of the resource or group the access is for. | [optional] 
**EntityType** | Pointer to [**EntityTypeEnum**](EntityTypeEnum.md) |  | [optional] 
**AccessLevelRemoteId** | Pointer to **string** | The remote ID of the access level being granted. | [optional] 
**RequestId** | Pointer to **string** | The access request this grant was created from. Null for grants an admin added directly. | [optional] 
**CreatedByUserId** | Pointer to **string** | The requester for grants created from a request, or the admin who added the grant. | [optional] 
**FailedAt** | Pointer to **time.Time** | When provisioning permanently failed. Null unless &#x60;status&#x60; is FAILED. | [optional] 
**FailedReason** | Pointer to **string** | Why provisioning permanently failed. Null unless &#x60;status&#x60; is FAILED. | [optional] 

## Methods

### NewScheduledGrant

`func NewScheduledGrant(id string, status ScheduledGrantStatusEnum, startAt time.Time, ) *ScheduledGrant`

NewScheduledGrant instantiates a new ScheduledGrant object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewScheduledGrantWithDefaults

`func NewScheduledGrantWithDefaults() *ScheduledGrant`

NewScheduledGrantWithDefaults instantiates a new ScheduledGrant object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *ScheduledGrant) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ScheduledGrant) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ScheduledGrant) SetId(v string)`

SetId sets Id field to given value.


### GetStatus

`func (o *ScheduledGrant) GetStatus() ScheduledGrantStatusEnum`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *ScheduledGrant) GetStatusOk() (*ScheduledGrantStatusEnum, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *ScheduledGrant) SetStatus(v ScheduledGrantStatusEnum)`

SetStatus sets Status field to given value.


### GetStartAt

`func (o *ScheduledGrant) GetStartAt() time.Time`

GetStartAt returns the StartAt field if non-nil, zero value otherwise.

### GetStartAtOk

`func (o *ScheduledGrant) GetStartAtOk() (*time.Time, bool)`

GetStartAtOk returns a tuple with the StartAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStartAt

`func (o *ScheduledGrant) SetStartAt(v time.Time)`

SetStartAt sets StartAt field to given value.


### GetExpiration

`func (o *ScheduledGrant) GetExpiration() time.Time`

GetExpiration returns the Expiration field if non-nil, zero value otherwise.

### GetExpirationOk

`func (o *ScheduledGrant) GetExpirationOk() (*time.Time, bool)`

GetExpirationOk returns a tuple with the Expiration field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExpiration

`func (o *ScheduledGrant) SetExpiration(v time.Time)`

SetExpiration sets Expiration field to given value.

### HasExpiration

`func (o *ScheduledGrant) HasExpiration() bool`

HasExpiration returns a boolean if a field has been set.

### GetDurationMinutes

`func (o *ScheduledGrant) GetDurationMinutes() int32`

GetDurationMinutes returns the DurationMinutes field if non-nil, zero value otherwise.

### GetDurationMinutesOk

`func (o *ScheduledGrant) GetDurationMinutesOk() (*int32, bool)`

GetDurationMinutesOk returns a tuple with the DurationMinutes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDurationMinutes

`func (o *ScheduledGrant) SetDurationMinutes(v int32)`

SetDurationMinutes sets DurationMinutes field to given value.

### HasDurationMinutes

`func (o *ScheduledGrant) HasDurationMinutes() bool`

HasDurationMinutes returns a boolean if a field has been set.

### GetPrincipalId

`func (o *ScheduledGrant) GetPrincipalId() string`

GetPrincipalId returns the PrincipalId field if non-nil, zero value otherwise.

### GetPrincipalIdOk

`func (o *ScheduledGrant) GetPrincipalIdOk() (*string, bool)`

GetPrincipalIdOk returns a tuple with the PrincipalId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrincipalId

`func (o *ScheduledGrant) SetPrincipalId(v string)`

SetPrincipalId sets PrincipalId field to given value.

### HasPrincipalId

`func (o *ScheduledGrant) HasPrincipalId() bool`

HasPrincipalId returns a boolean if a field has been set.

### GetPrincipalType

`func (o *ScheduledGrant) GetPrincipalType() EntityTypeEnum`

GetPrincipalType returns the PrincipalType field if non-nil, zero value otherwise.

### GetPrincipalTypeOk

`func (o *ScheduledGrant) GetPrincipalTypeOk() (*EntityTypeEnum, bool)`

GetPrincipalTypeOk returns a tuple with the PrincipalType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrincipalType

`func (o *ScheduledGrant) SetPrincipalType(v EntityTypeEnum)`

SetPrincipalType sets PrincipalType field to given value.

### HasPrincipalType

`func (o *ScheduledGrant) HasPrincipalType() bool`

HasPrincipalType returns a boolean if a field has been set.

### GetEntityId

`func (o *ScheduledGrant) GetEntityId() string`

GetEntityId returns the EntityId field if non-nil, zero value otherwise.

### GetEntityIdOk

`func (o *ScheduledGrant) GetEntityIdOk() (*string, bool)`

GetEntityIdOk returns a tuple with the EntityId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEntityId

`func (o *ScheduledGrant) SetEntityId(v string)`

SetEntityId sets EntityId field to given value.

### HasEntityId

`func (o *ScheduledGrant) HasEntityId() bool`

HasEntityId returns a boolean if a field has been set.

### GetEntityType

`func (o *ScheduledGrant) GetEntityType() EntityTypeEnum`

GetEntityType returns the EntityType field if non-nil, zero value otherwise.

### GetEntityTypeOk

`func (o *ScheduledGrant) GetEntityTypeOk() (*EntityTypeEnum, bool)`

GetEntityTypeOk returns a tuple with the EntityType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEntityType

`func (o *ScheduledGrant) SetEntityType(v EntityTypeEnum)`

SetEntityType sets EntityType field to given value.

### HasEntityType

`func (o *ScheduledGrant) HasEntityType() bool`

HasEntityType returns a boolean if a field has been set.

### GetAccessLevelRemoteId

`func (o *ScheduledGrant) GetAccessLevelRemoteId() string`

GetAccessLevelRemoteId returns the AccessLevelRemoteId field if non-nil, zero value otherwise.

### GetAccessLevelRemoteIdOk

`func (o *ScheduledGrant) GetAccessLevelRemoteIdOk() (*string, bool)`

GetAccessLevelRemoteIdOk returns a tuple with the AccessLevelRemoteId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccessLevelRemoteId

`func (o *ScheduledGrant) SetAccessLevelRemoteId(v string)`

SetAccessLevelRemoteId sets AccessLevelRemoteId field to given value.

### HasAccessLevelRemoteId

`func (o *ScheduledGrant) HasAccessLevelRemoteId() bool`

HasAccessLevelRemoteId returns a boolean if a field has been set.

### GetRequestId

`func (o *ScheduledGrant) GetRequestId() string`

GetRequestId returns the RequestId field if non-nil, zero value otherwise.

### GetRequestIdOk

`func (o *ScheduledGrant) GetRequestIdOk() (*string, bool)`

GetRequestIdOk returns a tuple with the RequestId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequestId

`func (o *ScheduledGrant) SetRequestId(v string)`

SetRequestId sets RequestId field to given value.

### HasRequestId

`func (o *ScheduledGrant) HasRequestId() bool`

HasRequestId returns a boolean if a field has been set.

### GetCreatedByUserId

`func (o *ScheduledGrant) GetCreatedByUserId() string`

GetCreatedByUserId returns the CreatedByUserId field if non-nil, zero value otherwise.

### GetCreatedByUserIdOk

`func (o *ScheduledGrant) GetCreatedByUserIdOk() (*string, bool)`

GetCreatedByUserIdOk returns a tuple with the CreatedByUserId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedByUserId

`func (o *ScheduledGrant) SetCreatedByUserId(v string)`

SetCreatedByUserId sets CreatedByUserId field to given value.

### HasCreatedByUserId

`func (o *ScheduledGrant) HasCreatedByUserId() bool`

HasCreatedByUserId returns a boolean if a field has been set.

### GetFailedAt

`func (o *ScheduledGrant) GetFailedAt() time.Time`

GetFailedAt returns the FailedAt field if non-nil, zero value otherwise.

### GetFailedAtOk

`func (o *ScheduledGrant) GetFailedAtOk() (*time.Time, bool)`

GetFailedAtOk returns a tuple with the FailedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFailedAt

`func (o *ScheduledGrant) SetFailedAt(v time.Time)`

SetFailedAt sets FailedAt field to given value.

### HasFailedAt

`func (o *ScheduledGrant) HasFailedAt() bool`

HasFailedAt returns a boolean if a field has been set.

### GetFailedReason

`func (o *ScheduledGrant) GetFailedReason() string`

GetFailedReason returns the FailedReason field if non-nil, zero value otherwise.

### GetFailedReasonOk

`func (o *ScheduledGrant) GetFailedReasonOk() (*string, bool)`

GetFailedReasonOk returns a tuple with the FailedReason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFailedReason

`func (o *ScheduledGrant) SetFailedReason(v string)`

SetFailedReason sets FailedReason field to given value.

### HasFailedReason

`func (o *ScheduledGrant) HasFailedReason() bool`

HasFailedReason returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


