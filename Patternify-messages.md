
# Error messages

## PF0001
### Title
The class should be partial
### Message
A class marked with this attribute should be partial. Add "partial" keyword.
### How to fix
```csharp
[Singleton] // This will generate an error because the class is not partial
public class PublicConfiguration // PF0001
{
    public string Property { get; set; } = string.Empty;
}
```
```csharp
using Patternify.Singleton;

namespace Patternify.Examples.Singleton.Configurations;

[Singleton] 
public partial class PublicConfiguration // Adding the keyword "partial" fixed an error
{
    public string Property { get; set; } = string.Empty;
}
```