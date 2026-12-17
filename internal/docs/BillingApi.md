# BillingApi

All URIs are relative to *https://uapis.cn*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**getBillingBalance**](BillingApi.md#getbillingbalance) | **GET** /billing/balance | 查询账户余额与配额快照 |



## getBillingBalance

> GetBillingBalance200Response getBillingBalance()

查询账户余额与配额快照

使用 API Key 查询当前账户余额、积分与配额桶快照；匿名请求时返回当前访客 IP 的免费月度配额快照。

### Example

```ts
import {
  Configuration,
  BillingApi,
} from 'uapi-browser-sdk-browser';
import type { GetBillingBalanceRequest } from 'uapi-browser-sdk-browser';

async function example() {
  console.log("🚀 Testing uapi-browser-sdk-browser SDK...");
  const api = new BillingApi();

  try {
    const data = await api.getBillingBalance();
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**GetBillingBalance200Response**](GetBillingBalance200Response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | 成功返回余额与配额快照 |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)

