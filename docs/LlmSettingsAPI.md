# \LlmSettingsAPI

All URIs are relative to *https://api.opal.dev/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**DeleteLlmSettings**](LlmSettingsAPI.md#DeleteLlmSettings) | **Delete** /llm-settings | Reset LLM settings
[**GetLlmSettings**](LlmSettingsAPI.md#GetLlmSettings) | **Get** /llm-settings | Get LLM settings
[**UpdateLlmSettings**](LlmSettingsAPI.md#UpdateLlmSettings) | **Put** /llm-settings | Update LLM settings



## DeleteLlmSettings

> LlmSettings DeleteLlmSettings(ctx).Execute()

Reset LLM settings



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
	resp, r, err := apiClient.LlmSettingsAPI.DeleteLlmSettings(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `LlmSettingsAPI.DeleteLlmSettings``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `DeleteLlmSettings`: LlmSettings
	fmt.Fprintf(os.Stdout, "Response from `LlmSettingsAPI.DeleteLlmSettings`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteLlmSettingsRequest struct via the builder pattern


### Return type

[**LlmSettings**](LlmSettings.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetLlmSettings

> LlmSettings GetLlmSettings(ctx).Execute()

Get LLM settings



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
	resp, r, err := apiClient.LlmSettingsAPI.GetLlmSettings(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `LlmSettingsAPI.GetLlmSettings``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetLlmSettings`: LlmSettings
	fmt.Fprintf(os.Stdout, "Response from `LlmSettingsAPI.GetLlmSettings`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetLlmSettingsRequest struct via the builder pattern


### Return type

[**LlmSettings**](LlmSettings.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateLlmSettings

> LlmSettings UpdateLlmSettings(ctx).UpdateLlmSettingsInfo(updateLlmSettingsInfo).Execute()

Update LLM settings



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
	updateLlmSettingsInfo := *openapiclient.NewUpdateLlmSettingsInfo(openapiclient.LlmProvider("ANTHROPIC")) // UpdateLlmSettingsInfo | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.LlmSettingsAPI.UpdateLlmSettings(context.Background()).UpdateLlmSettingsInfo(updateLlmSettingsInfo).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `LlmSettingsAPI.UpdateLlmSettings``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateLlmSettings`: LlmSettings
	fmt.Fprintf(os.Stdout, "Response from `LlmSettingsAPI.UpdateLlmSettings`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiUpdateLlmSettingsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateLlmSettingsInfo** | [**UpdateLlmSettingsInfo**](UpdateLlmSettingsInfo.md) |  | 

### Return type

[**LlmSettings**](LlmSettings.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

