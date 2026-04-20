# Comment Templates

Load this file only when language-specific syntax examples are needed.

## C# — XML Documentation

```xml
/// <summary>中文描述。English description.</summary>
/// <param name="paramName">参数说明。Parameter description.</param>
/// <returns>返回值说明。Return value description.</returns>
/// <exception cref="ExceptionType">异常说明。Exception description.</exception>
/// <example>
/// <code>
/// await TypeName.MethodName(arg1, "example1", "example2");
/// </code>
/// </example>
```

## Java — Javadoc

```java
/**
 * 中文描述。English description.
 *
 * @param paramName 参数说明。Parameter description.
 * @return 返回值说明。Return value description.
 * @throws ExceptionType 异常说明。Exception description.
 *
 * Example:
 * <pre>{@code
 * object.method(arg1, "example");
 * }</pre>
 */
```

## TypeScript / JavaScript — JSDoc

```typescript
/**
 * 中文描述。English description.
 * @param paramName 参数说明。Parameter description.
 * @returns 返回值说明。Return value description.
 * @example
 * object.method(arg1, "example");
 */
```

## Python — Docstrings

```python
def function_name(param: str) -> bool:
    """中文描述。English description.

    Args:
        param: 参数说明。Parameter description.

    Returns:
        返回值说明。Return value description.

    Raises:
        ValueError: 异常说明。Exception description.

    Examples:
        >>> function_name("example")
        True
    """
```

## Go — Godoc

```go
// FunctionName 中文描述。English description.
//
// 参数说明。
// Parameter description.
//
// 返回值说明。
// Return value description.
//
// Example:
//
//	result := FunctionName("example")
func FunctionName(param string) bool {
```

## Rust — Rustdoc

```rust
/// 中文描述。English description.
///
/// # Arguments
///
/// * `param` - 参数说明。Parameter description.
///
/// # Returns
///
/// 返回值说明。Return value description.
///
/// # Examples
///
/// ```
/// let result = function_name("example");
/// ```
fn function_name(param: &str) -> bool {
```

## C / C++ — Doxygen-Style Block Comment

```cpp
/**
 * @brief 中文描述。English description.
 * @param param 参数说明。Parameter description.
 * @return 返回值说明。Return value description.
 * @throw std::exception 异常说明。Exception description.
 * @code
 * auto result = function_name("example");
 * @endcode
 */
```

## Inline Comment Example

<Good>
```csharp
// 帧头长度包含自身 4 字节，接收端会先按这个总长度拆包。
// The frame length includes the 4-byte header itself, so the receiver splits the packet using the total size.
var totalLength = payload.Length + 4;
```
</Good>

<Bad>
```csharp
// 设置总长度。
// Set total length.
var totalLength = payload.Length + 4;
```
</Bad>
