```C#
using Newtonsoft.Json;
//反串行化，将json编程C#对象, 反之就是SerializeObject
Dictionary<string, object> _config = null;
_config = JsonConvert.DeserializeObject<Dictionary<string, object>>(content);
```