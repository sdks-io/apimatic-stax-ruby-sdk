# Sandbox

```ruby
sandbox_api = client.sandbox
```

## Class Name

`SandboxApi`

## Methods

* [Post Quick Demo](../../doc/controllers/sandbox.md#post-quick-demo)
* [Post Sandbox](../../doc/controllers/sandbox.md#post-sandbox)


# Post Quick Demo

```ruby
def post_quick_demo(body: nil)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | `Object` | Body, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ruby
result = sandbox_api.post_quick_demo

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```


# Post Sandbox

```ruby
def post_sandbox(body: nil)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | `Object` | Body, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ruby
result = sandbox_api.post_sandbox

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```

