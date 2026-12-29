# CreateFavoriteInfo

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**EntityId** | **string** | The ID of the group, resource, or app to favorite. | 
**EntityType** | [**FavoriteEntityTypeEnum**](FavoriteEntityTypeEnum.md) |  | 

## Methods

### NewCreateFavoriteInfo

`func NewCreateFavoriteInfo(entityId string, entityType FavoriteEntityTypeEnum, ) *CreateFavoriteInfo`

NewCreateFavoriteInfo instantiates a new CreateFavoriteInfo object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreateFavoriteInfoWithDefaults

`func NewCreateFavoriteInfoWithDefaults() *CreateFavoriteInfo`

NewCreateFavoriteInfoWithDefaults instantiates a new CreateFavoriteInfo object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetEntityId

`func (o *CreateFavoriteInfo) GetEntityId() string`

GetEntityId returns the EntityId field if non-nil, zero value otherwise.

### GetEntityIdOk

`func (o *CreateFavoriteInfo) GetEntityIdOk() (*string, bool)`

GetEntityIdOk returns a tuple with the EntityId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEntityId

`func (o *CreateFavoriteInfo) SetEntityId(v string)`

SetEntityId sets EntityId field to given value.


### GetEntityType

`func (o *CreateFavoriteInfo) GetEntityType() FavoriteEntityTypeEnum`

GetEntityType returns the EntityType field if non-nil, zero value otherwise.

### GetEntityTypeOk

`func (o *CreateFavoriteInfo) GetEntityTypeOk() (*FavoriteEntityTypeEnum, bool)`

GetEntityTypeOk returns a tuple with the EntityType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEntityType

`func (o *CreateFavoriteInfo) SetEntityType(v FavoriteEntityTypeEnum)`

SetEntityType sets EntityType field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


