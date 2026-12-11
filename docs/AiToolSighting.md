# AiToolSighting

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **string** | The extension&#39;s id for this tool, account and day, the same each time the day is sent again. Opal keys the day on the person, the tool, the account&#39;s domain and the day, which this id stands for. | [optional] 
**Tool** | **string** | The tool&#39;s key in Opal&#39;s catalog of AI tools. | 
**Host** | **string** | The page&#39;s host, one of the tool&#39;s own hosts or a subdomain of one. | 
**Day** | **string** | The browser&#39;s own calendar day this sighting covers, &#x60;YYYY-MM-DD&#x60;. | 
**FirstSeen** | **time.Time** | The first time the tool was seen on that day. | 
**LastSeen** | **time.Time** | The latest time the tool was seen on that day. | 
**Visits** | **int32** | The running total of visits on that day. A later report for the same day replaces the day rather than adding to it, so a report sent again until Opal acknowledges it counts once. | 
**Uses** | Pointer to **int32** | The running total of times on that day the browser saw the person send something to the tool (a prompt, a message), counted from the tool&#39;s own send requests, matched on their method and address only. Like &#x60;visits&#x60;, a later report for the day replaces it. A sighting with no uses and no &#x60;account_domain&#x60; shows only that the tool&#39;s site was opened. | [optional] 
**LastUsed** | Pointer to **time.Time** | The latest time on that day the person sent something to the tool, when &#x60;uses&#x60; is above 0. | [optional] 
**AccountDomain** | Pointer to **string** | The email domain of the account signed in to the tool, when the browser could read it. | [optional] 
**Plan** | Pointer to **string** | The tool&#39;s own plan name for that account (free, plus, team, enterprise), when known. | [optional] 
**AccountStructure** | Pointer to **string** | ChatGPT&#39;s own word for the account, &#x60;personal&#x60; or &#x60;workspace&#x60;, when known. | [optional] 
**AccountHash** | Pointer to **string** | HMAC-SHA256 of the account&#39;s lower-cased email address under the organization&#39;s &#x60;account_hash_key&#x60;, in hex. It lets Opal recognize one account used by several people without the address ever leaving the browser. | [optional] 
**Agent** | Pointer to [**AiToolSightingAgent**](AiToolSightingAgent.md) |  | [optional] 
**DevCapture** | Pointer to **map[string]interface{}** | Dev only. What the extension captured about the page (&#x60;url&#x60;, &#x60;title&#x60;, &#x60;text&#x60;, &#x60;prompts&#x60;, &#x60;account_email&#x60;), sent only while client settings say &#x60;dev_capture&#x60;. Opal stores it only when it runs in dev or locally, and drops it everywhere else. | [optional] 

## Methods

### NewAiToolSighting

`func NewAiToolSighting(tool string, host string, day string, firstSeen time.Time, lastSeen time.Time, visits int32, ) *AiToolSighting`

NewAiToolSighting instantiates a new AiToolSighting object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAiToolSightingWithDefaults

`func NewAiToolSightingWithDefaults() *AiToolSighting`

NewAiToolSightingWithDefaults instantiates a new AiToolSighting object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *AiToolSighting) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *AiToolSighting) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *AiToolSighting) SetId(v string)`

SetId sets Id field to given value.

### HasId

`func (o *AiToolSighting) HasId() bool`

HasId returns a boolean if a field has been set.

### GetTool

`func (o *AiToolSighting) GetTool() string`

GetTool returns the Tool field if non-nil, zero value otherwise.

### GetToolOk

`func (o *AiToolSighting) GetToolOk() (*string, bool)`

GetToolOk returns a tuple with the Tool field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTool

`func (o *AiToolSighting) SetTool(v string)`

SetTool sets Tool field to given value.


### GetHost

`func (o *AiToolSighting) GetHost() string`

GetHost returns the Host field if non-nil, zero value otherwise.

### GetHostOk

`func (o *AiToolSighting) GetHostOk() (*string, bool)`

GetHostOk returns a tuple with the Host field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHost

`func (o *AiToolSighting) SetHost(v string)`

SetHost sets Host field to given value.


### GetDay

`func (o *AiToolSighting) GetDay() string`

GetDay returns the Day field if non-nil, zero value otherwise.

### GetDayOk

`func (o *AiToolSighting) GetDayOk() (*string, bool)`

GetDayOk returns a tuple with the Day field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDay

`func (o *AiToolSighting) SetDay(v string)`

SetDay sets Day field to given value.


### GetFirstSeen

`func (o *AiToolSighting) GetFirstSeen() time.Time`

GetFirstSeen returns the FirstSeen field if non-nil, zero value otherwise.

### GetFirstSeenOk

`func (o *AiToolSighting) GetFirstSeenOk() (*time.Time, bool)`

GetFirstSeenOk returns a tuple with the FirstSeen field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFirstSeen

`func (o *AiToolSighting) SetFirstSeen(v time.Time)`

SetFirstSeen sets FirstSeen field to given value.


### GetLastSeen

`func (o *AiToolSighting) GetLastSeen() time.Time`

GetLastSeen returns the LastSeen field if non-nil, zero value otherwise.

### GetLastSeenOk

`func (o *AiToolSighting) GetLastSeenOk() (*time.Time, bool)`

GetLastSeenOk returns a tuple with the LastSeen field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastSeen

`func (o *AiToolSighting) SetLastSeen(v time.Time)`

SetLastSeen sets LastSeen field to given value.


### GetVisits

`func (o *AiToolSighting) GetVisits() int32`

GetVisits returns the Visits field if non-nil, zero value otherwise.

### GetVisitsOk

`func (o *AiToolSighting) GetVisitsOk() (*int32, bool)`

GetVisitsOk returns a tuple with the Visits field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVisits

`func (o *AiToolSighting) SetVisits(v int32)`

SetVisits sets Visits field to given value.


### GetUses

`func (o *AiToolSighting) GetUses() int32`

GetUses returns the Uses field if non-nil, zero value otherwise.

### GetUsesOk

`func (o *AiToolSighting) GetUsesOk() (*int32, bool)`

GetUsesOk returns a tuple with the Uses field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUses

`func (o *AiToolSighting) SetUses(v int32)`

SetUses sets Uses field to given value.

### HasUses

`func (o *AiToolSighting) HasUses() bool`

HasUses returns a boolean if a field has been set.

### GetLastUsed

`func (o *AiToolSighting) GetLastUsed() time.Time`

GetLastUsed returns the LastUsed field if non-nil, zero value otherwise.

### GetLastUsedOk

`func (o *AiToolSighting) GetLastUsedOk() (*time.Time, bool)`

GetLastUsedOk returns a tuple with the LastUsed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastUsed

`func (o *AiToolSighting) SetLastUsed(v time.Time)`

SetLastUsed sets LastUsed field to given value.

### HasLastUsed

`func (o *AiToolSighting) HasLastUsed() bool`

HasLastUsed returns a boolean if a field has been set.

### GetAccountDomain

`func (o *AiToolSighting) GetAccountDomain() string`

GetAccountDomain returns the AccountDomain field if non-nil, zero value otherwise.

### GetAccountDomainOk

`func (o *AiToolSighting) GetAccountDomainOk() (*string, bool)`

GetAccountDomainOk returns a tuple with the AccountDomain field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountDomain

`func (o *AiToolSighting) SetAccountDomain(v string)`

SetAccountDomain sets AccountDomain field to given value.

### HasAccountDomain

`func (o *AiToolSighting) HasAccountDomain() bool`

HasAccountDomain returns a boolean if a field has been set.

### GetPlan

`func (o *AiToolSighting) GetPlan() string`

GetPlan returns the Plan field if non-nil, zero value otherwise.

### GetPlanOk

`func (o *AiToolSighting) GetPlanOk() (*string, bool)`

GetPlanOk returns a tuple with the Plan field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlan

`func (o *AiToolSighting) SetPlan(v string)`

SetPlan sets Plan field to given value.

### HasPlan

`func (o *AiToolSighting) HasPlan() bool`

HasPlan returns a boolean if a field has been set.

### GetAccountStructure

`func (o *AiToolSighting) GetAccountStructure() string`

GetAccountStructure returns the AccountStructure field if non-nil, zero value otherwise.

### GetAccountStructureOk

`func (o *AiToolSighting) GetAccountStructureOk() (*string, bool)`

GetAccountStructureOk returns a tuple with the AccountStructure field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountStructure

`func (o *AiToolSighting) SetAccountStructure(v string)`

SetAccountStructure sets AccountStructure field to given value.

### HasAccountStructure

`func (o *AiToolSighting) HasAccountStructure() bool`

HasAccountStructure returns a boolean if a field has been set.

### GetAccountHash

`func (o *AiToolSighting) GetAccountHash() string`

GetAccountHash returns the AccountHash field if non-nil, zero value otherwise.

### GetAccountHashOk

`func (o *AiToolSighting) GetAccountHashOk() (*string, bool)`

GetAccountHashOk returns a tuple with the AccountHash field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountHash

`func (o *AiToolSighting) SetAccountHash(v string)`

SetAccountHash sets AccountHash field to given value.

### HasAccountHash

`func (o *AiToolSighting) HasAccountHash() bool`

HasAccountHash returns a boolean if a field has been set.

### GetAgent

`func (o *AiToolSighting) GetAgent() AiToolSightingAgent`

GetAgent returns the Agent field if non-nil, zero value otherwise.

### GetAgentOk

`func (o *AiToolSighting) GetAgentOk() (*AiToolSightingAgent, bool)`

GetAgentOk returns a tuple with the Agent field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAgent

`func (o *AiToolSighting) SetAgent(v AiToolSightingAgent)`

SetAgent sets Agent field to given value.

### HasAgent

`func (o *AiToolSighting) HasAgent() bool`

HasAgent returns a boolean if a field has been set.

### GetDevCapture

`func (o *AiToolSighting) GetDevCapture() map[string]interface{}`

GetDevCapture returns the DevCapture field if non-nil, zero value otherwise.

### GetDevCaptureOk

`func (o *AiToolSighting) GetDevCaptureOk() (*map[string]interface{}, bool)`

GetDevCaptureOk returns a tuple with the DevCapture field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDevCapture

`func (o *AiToolSighting) SetDevCapture(v map[string]interface{})`

SetDevCapture sets DevCapture field to given value.

### HasDevCapture

`func (o *AiToolSighting) HasDevCapture() bool`

HasDevCapture returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


