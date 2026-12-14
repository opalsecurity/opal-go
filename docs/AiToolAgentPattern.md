# AiToolAgentPattern

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Kind** | **string** |  | 
**PathRegex** | **string** | Matches the page&#39;s path. Without &#x60;query_param&#x60;, its first capture group is the agent&#39;s id. | 
**QueryParam** | Pointer to **string** | The query parameter that carries the agent&#39;s id on a matching path. | [optional] 
**ExcludeIds** | Pointer to **[]string** | Ids the pattern matches that are pages of the tool, not agents (compared without case). | [optional] 

## Methods

### NewAiToolAgentPattern

`func NewAiToolAgentPattern(kind string, pathRegex string, ) *AiToolAgentPattern`

NewAiToolAgentPattern instantiates a new AiToolAgentPattern object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAiToolAgentPatternWithDefaults

`func NewAiToolAgentPatternWithDefaults() *AiToolAgentPattern`

NewAiToolAgentPatternWithDefaults instantiates a new AiToolAgentPattern object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetKind

`func (o *AiToolAgentPattern) GetKind() string`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *AiToolAgentPattern) GetKindOk() (*string, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *AiToolAgentPattern) SetKind(v string)`

SetKind sets Kind field to given value.


### GetPathRegex

`func (o *AiToolAgentPattern) GetPathRegex() string`

GetPathRegex returns the PathRegex field if non-nil, zero value otherwise.

### GetPathRegexOk

`func (o *AiToolAgentPattern) GetPathRegexOk() (*string, bool)`

GetPathRegexOk returns a tuple with the PathRegex field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPathRegex

`func (o *AiToolAgentPattern) SetPathRegex(v string)`

SetPathRegex sets PathRegex field to given value.


### GetQueryParam

`func (o *AiToolAgentPattern) GetQueryParam() string`

GetQueryParam returns the QueryParam field if non-nil, zero value otherwise.

### GetQueryParamOk

`func (o *AiToolAgentPattern) GetQueryParamOk() (*string, bool)`

GetQueryParamOk returns a tuple with the QueryParam field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQueryParam

`func (o *AiToolAgentPattern) SetQueryParam(v string)`

SetQueryParam sets QueryParam field to given value.

### HasQueryParam

`func (o *AiToolAgentPattern) HasQueryParam() bool`

HasQueryParam returns a boolean if a field has been set.

### GetExcludeIds

`func (o *AiToolAgentPattern) GetExcludeIds() []string`

GetExcludeIds returns the ExcludeIds field if non-nil, zero value otherwise.

### GetExcludeIdsOk

`func (o *AiToolAgentPattern) GetExcludeIdsOk() (*[]string, bool)`

GetExcludeIdsOk returns a tuple with the ExcludeIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExcludeIds

`func (o *AiToolAgentPattern) SetExcludeIds(v []string)`

SetExcludeIds sets ExcludeIds field to given value.

### HasExcludeIds

`func (o *AiToolAgentPattern) HasExcludeIds() bool`

HasExcludeIds returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


