# EffectiveAccessHop

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Kind** | [**EffectiveAccessHopKindEnum**](EffectiveAccessHopKindEnum.md) |  | 
**SourceId** | **string** | The hop&#39;s source (the principal, or the group the previous hop landed on). | 
**SourceType** | [**EntityTypeEnum**](EntityTypeEnum.md) |  | 
**TargetId** | **string** | The hop&#39;s target. | 
**TargetType** | [**EntityTypeEnum**](EntityTypeEnum.md) |  | 
**AccessLevelRemoteId** | **string** | The edge&#39;s access level remote ID. | 
**GrantedAt** | **time.Time** | When the edge was granted. | 
**ExpiresAt** | Pointer to **time.Time** | When the edge expires. Null when it never expires. | [optional] 

## Methods

### NewEffectiveAccessHop

`func NewEffectiveAccessHop(kind EffectiveAccessHopKindEnum, sourceId string, sourceType EntityTypeEnum, targetId string, targetType EntityTypeEnum, accessLevelRemoteId string, grantedAt time.Time, ) *EffectiveAccessHop`

NewEffectiveAccessHop instantiates a new EffectiveAccessHop object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewEffectiveAccessHopWithDefaults

`func NewEffectiveAccessHopWithDefaults() *EffectiveAccessHop`

NewEffectiveAccessHopWithDefaults instantiates a new EffectiveAccessHop object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetKind

`func (o *EffectiveAccessHop) GetKind() EffectiveAccessHopKindEnum`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *EffectiveAccessHop) GetKindOk() (*EffectiveAccessHopKindEnum, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *EffectiveAccessHop) SetKind(v EffectiveAccessHopKindEnum)`

SetKind sets Kind field to given value.


### GetSourceId

`func (o *EffectiveAccessHop) GetSourceId() string`

GetSourceId returns the SourceId field if non-nil, zero value otherwise.

### GetSourceIdOk

`func (o *EffectiveAccessHop) GetSourceIdOk() (*string, bool)`

GetSourceIdOk returns a tuple with the SourceId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceId

`func (o *EffectiveAccessHop) SetSourceId(v string)`

SetSourceId sets SourceId field to given value.


### GetSourceType

`func (o *EffectiveAccessHop) GetSourceType() EntityTypeEnum`

GetSourceType returns the SourceType field if non-nil, zero value otherwise.

### GetSourceTypeOk

`func (o *EffectiveAccessHop) GetSourceTypeOk() (*EntityTypeEnum, bool)`

GetSourceTypeOk returns a tuple with the SourceType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceType

`func (o *EffectiveAccessHop) SetSourceType(v EntityTypeEnum)`

SetSourceType sets SourceType field to given value.


### GetTargetId

`func (o *EffectiveAccessHop) GetTargetId() string`

GetTargetId returns the TargetId field if non-nil, zero value otherwise.

### GetTargetIdOk

`func (o *EffectiveAccessHop) GetTargetIdOk() (*string, bool)`

GetTargetIdOk returns a tuple with the TargetId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTargetId

`func (o *EffectiveAccessHop) SetTargetId(v string)`

SetTargetId sets TargetId field to given value.


### GetTargetType

`func (o *EffectiveAccessHop) GetTargetType() EntityTypeEnum`

GetTargetType returns the TargetType field if non-nil, zero value otherwise.

### GetTargetTypeOk

`func (o *EffectiveAccessHop) GetTargetTypeOk() (*EntityTypeEnum, bool)`

GetTargetTypeOk returns a tuple with the TargetType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTargetType

`func (o *EffectiveAccessHop) SetTargetType(v EntityTypeEnum)`

SetTargetType sets TargetType field to given value.


### GetAccessLevelRemoteId

`func (o *EffectiveAccessHop) GetAccessLevelRemoteId() string`

GetAccessLevelRemoteId returns the AccessLevelRemoteId field if non-nil, zero value otherwise.

### GetAccessLevelRemoteIdOk

`func (o *EffectiveAccessHop) GetAccessLevelRemoteIdOk() (*string, bool)`

GetAccessLevelRemoteIdOk returns a tuple with the AccessLevelRemoteId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccessLevelRemoteId

`func (o *EffectiveAccessHop) SetAccessLevelRemoteId(v string)`

SetAccessLevelRemoteId sets AccessLevelRemoteId field to given value.


### GetGrantedAt

`func (o *EffectiveAccessHop) GetGrantedAt() time.Time`

GetGrantedAt returns the GrantedAt field if non-nil, zero value otherwise.

### GetGrantedAtOk

`func (o *EffectiveAccessHop) GetGrantedAtOk() (*time.Time, bool)`

GetGrantedAtOk returns a tuple with the GrantedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGrantedAt

`func (o *EffectiveAccessHop) SetGrantedAt(v time.Time)`

SetGrantedAt sets GrantedAt field to given value.


### GetExpiresAt

`func (o *EffectiveAccessHop) GetExpiresAt() time.Time`

GetExpiresAt returns the ExpiresAt field if non-nil, zero value otherwise.

### GetExpiresAtOk

`func (o *EffectiveAccessHop) GetExpiresAtOk() (*time.Time, bool)`

GetExpiresAtOk returns a tuple with the ExpiresAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExpiresAt

`func (o *EffectiveAccessHop) SetExpiresAt(v time.Time)`

SetExpiresAt sets ExpiresAt field to given value.

### HasExpiresAt

`func (o *EffectiveAccessHop) HasExpiresAt() bool`

HasExpiresAt returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


