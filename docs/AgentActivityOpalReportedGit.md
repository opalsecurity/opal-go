# AgentActivityOpalReportedGit

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Branch** | Pointer to **string** | The checked-out branch, such as &#x60;jordan/bill-482-dupe-invoices&#x60;. | [optional] 
**Remote** | Pointer to **string** | The &#x60;origin&#x60; remote as host and path, with any user, password, port and &#x60;.git&#x60; removed, such as &#x60;github.com/acme/billing-service&#x60;. | [optional] 
**Worktree** | Pointer to **string** | The name of the working tree&#39;s top folder. | [optional] 
**CommitTicketKeys** | Pointer to **[]string** | Ticket keys such as &#x60;BILL-482&#x60; found in the subjects of the branch&#39;s last ten commits. The subjects themselves are never sent. | [optional] 

## Methods

### NewAgentActivityOpalReportedGit

`func NewAgentActivityOpalReportedGit() *AgentActivityOpalReportedGit`

NewAgentActivityOpalReportedGit instantiates a new AgentActivityOpalReportedGit object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAgentActivityOpalReportedGitWithDefaults

`func NewAgentActivityOpalReportedGitWithDefaults() *AgentActivityOpalReportedGit`

NewAgentActivityOpalReportedGitWithDefaults instantiates a new AgentActivityOpalReportedGit object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetBranch

`func (o *AgentActivityOpalReportedGit) GetBranch() string`

GetBranch returns the Branch field if non-nil, zero value otherwise.

### GetBranchOk

`func (o *AgentActivityOpalReportedGit) GetBranchOk() (*string, bool)`

GetBranchOk returns a tuple with the Branch field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBranch

`func (o *AgentActivityOpalReportedGit) SetBranch(v string)`

SetBranch sets Branch field to given value.

### HasBranch

`func (o *AgentActivityOpalReportedGit) HasBranch() bool`

HasBranch returns a boolean if a field has been set.

### GetRemote

`func (o *AgentActivityOpalReportedGit) GetRemote() string`

GetRemote returns the Remote field if non-nil, zero value otherwise.

### GetRemoteOk

`func (o *AgentActivityOpalReportedGit) GetRemoteOk() (*string, bool)`

GetRemoteOk returns a tuple with the Remote field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRemote

`func (o *AgentActivityOpalReportedGit) SetRemote(v string)`

SetRemote sets Remote field to given value.

### HasRemote

`func (o *AgentActivityOpalReportedGit) HasRemote() bool`

HasRemote returns a boolean if a field has been set.

### GetWorktree

`func (o *AgentActivityOpalReportedGit) GetWorktree() string`

GetWorktree returns the Worktree field if non-nil, zero value otherwise.

### GetWorktreeOk

`func (o *AgentActivityOpalReportedGit) GetWorktreeOk() (*string, bool)`

GetWorktreeOk returns a tuple with the Worktree field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWorktree

`func (o *AgentActivityOpalReportedGit) SetWorktree(v string)`

SetWorktree sets Worktree field to given value.

### HasWorktree

`func (o *AgentActivityOpalReportedGit) HasWorktree() bool`

HasWorktree returns a boolean if a field has been set.

### GetCommitTicketKeys

`func (o *AgentActivityOpalReportedGit) GetCommitTicketKeys() []string`

GetCommitTicketKeys returns the CommitTicketKeys field if non-nil, zero value otherwise.

### GetCommitTicketKeysOk

`func (o *AgentActivityOpalReportedGit) GetCommitTicketKeysOk() (*[]string, bool)`

GetCommitTicketKeysOk returns a tuple with the CommitTicketKeys field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCommitTicketKeys

`func (o *AgentActivityOpalReportedGit) SetCommitTicketKeys(v []string)`

SetCommitTicketKeys sets CommitTicketKeys field to given value.

### HasCommitTicketKeys

`func (o *AgentActivityOpalReportedGit) HasCommitTicketKeys() bool`

HasCommitTicketKeys returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


