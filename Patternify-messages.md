
# Error messages

## PF0001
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