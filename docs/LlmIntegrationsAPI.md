# \LlmIntegrationsAPI

All URIs are relative to *https://api.opal.dev/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CreateLlmIntegration**](LlmIntegrationsAPI.md#CreateLlmIntegration) | **Post** /llm-integrations | Create an LLM integration
[**DeleteLlmIntegration**](LlmIntegrationsAPI.md#DeleteLlmIntegration) | **Delete** /llm-integrations/{llm_integration_id} | Delete an LLM integration
[**GetLlmIntegration**](LlmIntegrationsAPI.md#GetLlmIntegration) | **Get** /llm-integrations/{llm_integration_id} | Get an LLM integration
[**GetLlmIntegrations**](LlmIntegrationsAPI.md#GetLlmIntegrations) | **Get** /llm-integrations | List LLM integrations
[**UpdateLlmIntegration**](LlmIntegrationsAPI.md#UpdateLlmIntegration) | **Patch** /llm-integrations/{llm_integration_id} | Update an LLM integration



## CreateLlmIntegration

> LlmIntegration CreateLlmIntegration(ctx).CreateLlmIntegrationInfo(createLlmIntegrationInfo).Execute()

Create an LLM integration



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/opalsecurity/opal-go"
)

func main() {
	createLlmIntegrationInfo := *openapiclient.NewCreateLlmIntegrationInfo(openapiclient.LlmIntegrationType("ANTHROPIC_API"), "ApiKey_example") // CreateLlmIntegrationInfo | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.LlmIntegrationsAPI.CreateLlmIntegration(context.Background()).CreateLlmIntegrationInfo(createLlmIntegrationInfo).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `LlmIntegrationsAPI.CreateLlmIntegration``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateLlmIntegration`: LlmIntegration
	fmt.Fprintf(os.Stdout, "Response from `LlmIntegrationsAPI.CreateLlmIntegration`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateLlmIntegrationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createLlmIntegrationInfo** | [**CreateLlmIntegrationInfo**](CreateLlmIntegrationInfo.md) |  | 

### Return type

[**LlmIntegration**](LlmIntegration.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DeleteLlmIntegration

> DeleteLlmIntegration(ctx, llmIntegrationId).Execute()

Delete an LLM integration



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/opalsecurity/opal-go"
)

func main() {
	llmIntegrationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The ID of the LLM integration.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.LlmIntegrationsAPI.DeleteLlmIntegration(context.Background(), llmIntegrationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `LlmIntegrationsAPI.DeleteLlmIntegration``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**llmIntegrationId** | **string** | The ID of the LLM integration. | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteLlmIntegrationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

 (empty response body)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetLlmIntegration

> LlmIntegration GetLlmIntegration(ctx, llmIntegrationId).Execute()

Get an LLM integration



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/opalsecurity/opal-go"
)

func main() {
	llmIntegrationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The ID of the LLM integration.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.LlmIntegrationsAPI.GetLlmIntegration(context.Background(), llmIntegrationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `LlmIntegrationsAPI.GetLlmIntegration``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetLlmIntegration`: LlmIntegration
	fmt.Fprintf(os.Stdout, "Response from `LlmIntegrationsAPI.GetLlmIntegration`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**llmIntegrationId** | **string** | The ID of the LLM integration. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetLlmIntegrationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**LlmIntegration**](LlmIntegration.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetLlmIntegrations

> LlmIntegrationList GetLlmIntegrations(ctx).Execute()

List LLM integrations



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/opalsecurity/opal-go"
)

func main() {

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.LlmIntegrationsAPI.GetLlmIntegrations(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `LlmIntegrationsAPI.GetLlmIntegrations``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetLlmIntegrations`: LlmIntegrationList
	fmt.Fprintf(os.Stdout, "Response from `LlmIntegrationsAPI.GetLlmIntegrations`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetLlmIntegrationsRequest struct via the builder pattern


### Return type

[**LlmIntegrationList**](LlmIntegrationList.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateLlmIntegration

> LlmIntegration UpdateLlmIntegration(ctx, llmIntegrationId).UpdateLlmIntegrationInfo(updateLlmIntegrationInfo).Execute()

Update an LLM integration



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/opalsecurity/opal-go"
)

func main() {
	llmIntegrationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The ID of the LLM integration.
	updateLlmIntegrationInfo := *openapiclient.NewUpdateLlmIntegrationInfo() // UpdateLlmIntegrationInfo | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.LlmIntegrationsAPI.UpdateLlmIntegration(context.Background(), llmIntegrationId).UpdateLlmIntegrationInfo(updateLlmIntegrationInfo).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `LlmIntegrationsAPI.UpdateLlmIntegration``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateLlmIntegration`: LlmIntegration
	fmt.Fprintf(os.Stdout, "Response from `LlmIntegrationsAPI.UpdateLlmIntegration`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**llmIntegrationId** | **string** | The ID of the LLM integration. | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateLlmIntegrationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updateLlmIntegrationInfo** | [**UpdateLlmIntegrationInfo**](UpdateLlmIntegrationInfo.md) |  | 

### Return type

[**LlmIntegration**](LlmIntegration.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

