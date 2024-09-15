
# Error messages

## PF0001
### Title
The class should be partial
### Message
A class marked with this attribute should be partial. Add "partial" keyword.
### How to fix
```csharp
[Singleton] 
public class PublicConfiguration // PF0001
{
    public string Property { get; set; } = string.Empty;
}
```

```csharp
[Singleton] 
public partial class PublicConfiguration // Adding the keyword "partial" fixed an error
{
    public string Property { get; set; } = string.Empty;
}
```