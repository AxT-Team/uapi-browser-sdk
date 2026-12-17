# AIModelsApi

All URIs are relative to *https://uapis.cn*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**getAiModels**](AIModelsApi.md#getaimodels) | **GET** /ai/models | 查询 AI 模型列表 |



## getAiModels

> GetAiModels200Response getAiModels(q, provider, type, modality, capability, sort, order, page, limit)

查询 AI 模型列表

想要在你的 AI 应用里做一个动态的“模型选择器”？或者想对比一下市面上各类大模型的参数和计费价格？这个接口帮你一网打尽全网主流的 AI 模型信息。  ## 功能概述 调用此接口，即可获取全网主流 AI 模型的详细名录。不仅包含模型的 ID、名称和所属厂商，还详细标注了该模型支持的输入/输出模态（文本、图像、文件等）以及进阶能力（如深度推理 Reasoning、工具调用 Tools）。  **多维度的筛选与排序** 你可以通过参数对庞大的模型库进行精准过滤。例如，只筛选 &#x60;deepseek&#x60; 厂商的模型，或者只看支持 &#x60;image&#x60; 视觉模态的模型；同时还支持按模型发布时间或上下文窗口大小进行排序。  **分页与数量控制** 如果需要完整拉取，可以直接将 &#x60;limit&#x60; 设为 &#x60;0&#x60;（默认值）。若仅作展示测试，推荐设定合理的 &#x60;limit&#x60; 数值。

### Example

```ts
import {
  Configuration,
  AIModelsApi,
} from 'uapi-browser-sdk-browser';
import type { GetAiModelsRequest } from 'uapi-browser-sdk-browser';

async function example() {
  console.log("🚀 Testing uapi-browser-sdk-browser SDK...");
  const api = new AIModelsApi();

  const body = {
    // string | 全局模糊搜索关键词，支持匹配模型 ID、名称、厂商或模型描述。 (optional)
    q: q_example,
    // 'openai' | 'anthropic' | 'google' | 'deepseek' | 'meta' | 'mistral' | 'xai' | 'alibaba' | 'tencent' | 'baidu' | 'bytedance' | 'zhipu' | 'minimax' | 'moonshot' | 按模型所属厂商过滤。支持逗号分隔多选，例如 `deepseek,openai`。查看[全部支持厂商](#enum-list)。 (optional)
    provider: deepseek,
    // 'language' | 'embedding' | 'reranking' | 'image' | 'video' | 'speech' | 'transcription' | 'ocr' | 按模型的基础用途类型过滤。 (optional)
    type: type_example,
    // 'text' | 'image' | 'audio' | 'video' | 'file' | 'pdf' | 按模型支持的模态过滤。只要模型的输入或输出支持该模态即算命中。 (optional)
    modality: modality_example,
    // 'reasoning' | 'tools' | 'structured_output' | 'web_search' | 'long_context' | 按模型支持的进阶功能能力过滤。 (optional)
    capability: capability_example,
    // 'released_at' | 'name' | 'provider' | 'context_window' | 排序字段。不传则使用系统默认排序。 (optional)
    sort: sort_example,
    // 'asc' | 'desc' | 排序方向。 (optional)
    order: order_example,
    // number | 当前请求的页码。默认为 1。 (optional)
    page: 56,
    // number | 单次返回的最大数量。范围 0 - 5000。默认值为 0，表示不做分页限制，直接返回全部。 (optional)
    limit: 100,
  } satisfies GetAiModelsRequest;

  try {
    const data = await api.getAiModels(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **q** | `string` | 全局模糊搜索关键词，支持匹配模型 ID、名称、厂商或模型描述。 | [Optional] [Defaults to `undefined`] |
| **provider** | `openai`, `anthropic`, `google`, `deepseek`, `meta`, `mistral`, `xai`, `alibaba`, `tencent`, `baidu`, `bytedance`, `zhipu`, `minimax`, `moonshot` | 按模型所属厂商过滤。支持逗号分隔多选，例如 &#x60;deepseek,openai&#x60;。查看[全部支持厂商](#enum-list)。 | [Optional] [Defaults to `undefined`] [Enum: openai, anthropic, google, deepseek, meta, mistral, xai, alibaba, tencent, baidu, bytedance, zhipu, minimax, moonshot] |
| **type** | `language`, `embedding`, `reranking`, `image`, `video`, `speech`, `transcription`, `ocr` | 按模型的基础用途类型过滤。 | [Optional] [Defaults to `undefined`] [Enum: language, embedding, reranking, image, video, speech, transcription, ocr] |
| **modality** | `text`, `image`, `audio`, `video`, `file`, `pdf` | 按模型支持的模态过滤。只要模型的输入或输出支持该模态即算命中。 | [Optional] [Defaults to `undefined`] [Enum: text, image, audio, video, file, pdf] |
| **capability** | `reasoning`, `tools`, `structured_output`, `web_search`, `long_context` | 按模型支持的进阶功能能力过滤。 | [Optional] [Defaults to `undefined`] [Enum: reasoning, tools, structured_output, web_search, long_context] |
| **sort** | `released_at`, `name`, `provider`, `context_window` | 排序字段。不传则使用系统默认排序。 | [Optional] [Defaults to `undefined`] [Enum: released_at, name, provider, context_window] |
| **order** | `asc`, `desc` | 排序方向。 | [Optional] [Defaults to `undefined`] [Enum: asc, desc] |
| **page** | `number` | 当前请求的页码。默认为 1。 | [Optional] [Defaults to `1`] |
| **limit** | `number` | 单次返回的最大数量。范围 0 - 5000。默认值为 0，表示不做分页限制，直接返回全部。 | [Optional] [Defaults to `0`] |

### Return type

[**GetAiModels200Response**](GetAiModels200Response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | 查询成功，返回符合条件的模型列表及分页元数据。 |  -  |
| **400** | 查询参数不合法。例如给定的 limit 超出范围，或传入了不支持的模态/排序类型。 |  -  |
| **502** | 模型目录服务暂时不可用，请稍后重试。 |  -  |
| **504** | 模型目录加载超时，系统在处理海量模型数据时耗时过长，请稍后重试。 |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)

