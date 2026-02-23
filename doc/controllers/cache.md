# Cache

```ruby
cache_api = client.cache
```

## Class Name

`CacheApi`


# Post Cache Test

```ruby
def post_cache_test(body: nil)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`PostCacheTestRequestBodyJson`](../../doc/models/post-cache-test-request-body-json.md) | Body, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ruby
body = PostCacheTestRequestBodyJson.new(
  key: 'string'
)

result = cache_api.post_cache_test(body: body)

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```

