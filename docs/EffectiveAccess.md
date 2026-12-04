# EffectiveAccess

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**EffectiveAccessSnapshotId** | **string** | The snapshot ID (&#x60;target_id&#x60; of an EFFECTIVE_ACCESS campaign item). | 
**SnapshotAt** | **time.Time** | When the paths were captured from the live graph. | 
**PrincipalId** | **string** |  | 
**PrincipalType** | [**EntityTypeEnum**](EntityTypeEnum.md) |  | 
**EntityId** | **string** |  | 
**EntityType** | [**EntityTypeEnum**](EntityTypeEnum.md) |  | 
**AccessLevelRemoteId** | **string** |  | 
**EffectiveExpiration** | Pointer to **time.Time** | The latest expiry across the paths as of the snapshot. Null when a path never expires.  | [optional] 
**Paths** | [**[]EffectiveAccessPath**](EffectiveAccessPath.md) |  | 

## Methods

### NewEffectiveAccess

`func NewEffectiveAccess(effectiveAccessSnapshotId string, snapshotAt time.Time, principalId string, principalType EntityTypeEnum, entityId string, entityType EntityTypeEnum, accessLevelRemoteId string, paths []EffectiveAccessPath, ) *EffectiveAccess`

NewEffectiveAccess instantiates a new EffectiveAccess object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewEffectiveAccessWithDefaults

`func NewEffectiveAccessWithDefaults() *EffectiveAccess`

NewEffectiveAccessWithDefaults instantiates a new EffectiveAccess object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetEffectiveAccessSnapshotId

`func (o *EffectiveAccess) GetEffectiveAccessSnapshotId() string`

GetEffectiveAccessSnapshotId returns the EffectiveAccessSnapshotId field if non-nil, zero value otherwise.

### GetEffectiveAccessSnapshotIdOk

`func (o *EffectiveAccess) GetEffectiveAccessSnapshotIdOk() (*string, bool)`

GetEffectiveAccessSnapshotIdOk returns a tuple with the EffectiveAccessSnapshotId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEffectiveAccessSnapshotId

`func (o *EffectiveAccess) SetEffectiveAccessSnapshotId(v string)`

SetEffectiveAccessSnapshotId sets EffectiveAccessSnapshotId field to given value.


### GetSnapshotAt

`func (o *EffectiveAccess) GetSnapshotAt() time.Time`

GetSnapshotAt returns the SnapshotAt field if non-nil, zero value otherwise.

### GetSnapshotAtOk

`func (o *EffectiveAccess) GetSnapshotAtOk() (*time.Time, bool)`

GetSnapshotAtOk returns a tuple with the SnapshotAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSnapshotAt

`func (o *EffectiveAccess) SetSnapshotAt(v time.Time)`

SetSnapshotAt sets SnapshotAt field to given value.


### GetPrincipalId

`func (o *EffectiveAccess) GetPrincipalId() string`

GetPrincipalId returns the PrincipalId field if non-nil, zero value otherwise.

### GetPrincipalIdOk

`func (o *EffectiveAccess) GetPrincipalIdOk() (*string, bool)`

GetPrincipalIdOk returns a tuple with the PrincipalId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrincipalId

`func (o *EffectiveAccess) SetPrincipalId(v string)`

SetPrincipalId sets PrincipalId field to given value.


### GetPrincipalType

`func (o *EffectiveAccess) GetPrincipalType() EntityTypeEnum`

GetPrincipalType returns the PrincipalType field if non-nil, zero value otherwise.

### GetPrincipalTypeOk

`func (o *EffectiveAccess) GetPrincipalTypeOk() (*EntityTypeEnum, bool)`

GetPrincipalTypeOk returns a tuple with the PrincipalType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrincipalType

`func (o *EffectiveAccess) SetPrincipalType(v EntityTypeEnum)`

SetPrincipalType sets PrincipalType field to given value.


### GetEntityId

`func (o *EffectiveAccess) GetEntityId() string`

GetEntityId returns the EntityId field if non-nil, zero value otherwise.

### GetEntityIdOk

`func (o *EffectiveAccess) GetEntityIdOk() (*string, bool)`

GetEntityIdOk returns a tuple with the EntityId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEntityId

`func (o *EffectiveAccess) SetEntityId(v string)`

SetEntityId sets EntityId field to given value.


### GetEntityType

`func (o *EffectiveAccess) GetEntityType() EntityTypeEnum`

GetEntityType returns the EntityType field if non-nil, zero value otherwise.

### GetEntityTypeOk

`func (o *EffectiveAccess) GetEntityTypeOk() (*EntityTypeEnum, bool)`

GetEntityTypeOk returns a tuple with the EntityType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEntityType

`func (o *EffectiveAccess) SetEntityType(v EntityTypeEnum)`

SetEntityType sets EntityType field to given value.


### GetAccessLevelRemoteId

`func (o *EffectiveAccess) GetAccessLevelRemoteId() string`

GetAccessLevelRemoteId returns the AccessLevelRemoteId field if non-nil, zero value otherwise.

### GetAccessLevelRemoteIdOk

`func (o *EffectiveAccess) GetAccessLevelRemoteIdOk() (*string, bool)`

GetAccessLevelRemoteIdOk returns a tuple with the AccessLevelRemoteId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccessLevelRemoteId

`func (o *EffectiveAccess) SetAccessLevelRemoteId(v string)`

SetAccessLevelRemoteId sets AccessLevelRemoteId field to given value.


### GetEffectiveExpiration

`func (o *EffectiveAccess) GetEffectiveExpiration() time.Time`

GetEffectiveExpiration returns the EffectiveExpiration field if non-nil, zero value otherwise.

### GetEffectiveExpirationOk

`func (o *EffectiveAccess) GetEffectiveExpirationOk() (*time.Time, bool)`

GetEffectiveExpirationOk returns a tuple with the EffectiveExpiration field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEffectiveExpiration

`func (o *EffectiveAccess) SetEffectiveExpiration(v time.Time)`

SetEffectiveExpiration sets EffectiveExpiration field to given value.

### HasEffectiveExpiration

`func (o *EffectiveAccess) HasEffectiveExpiration() bool`

HasEffectiveExpiration returns a boolean if a field has been set.

### GetPaths

`func (o *EffectiveAccess) GetPaths() []EffectiveAccessPath`

GetPaths returns the Paths field if non-nil, zero value otherwise.

### GetPathsOk

`func (o *EffectiveAccess) GetPathsOk() (*[]EffectiveAccessPath, bool)`

GetPathsOk returns a tuple with the Paths field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPaths

`func (o *EffectiveAccess) SetPaths(v []EffectiveAccessPath)`

SetPaths sets Paths field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


