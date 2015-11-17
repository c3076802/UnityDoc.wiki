```C#
using Newtonsoft.Json;
//反串行化，将json编程C#对象, 反之就是SerializeObject
Dictionary<string, object> _config = null;
_config = JsonConvert.DeserializeObject<Dictionary<string, object>>(content);
```

***

```C#
using Newtonsoft.Json;
//直接反串行化json到一个对象
    public class FileInfo
    {
        public string path { get; set; }
        public int    size { get; set; }
        public string crc { get; set; }
    }

    public class AssetInfo
    {
        public Dictionary<string, FileInfo> files { get; set; }
        public string baseurl { get; set; }

    }

    private static AssetInfo _mAssetInfo = null;

    _mAssetInfo = JsonConvert.DeserializeObject<AssetInfo>(content);
```
**上文对应的json**
```json
{
    "baseurl" : "http://localhost/asset/",
    "files" : {
        "tanktest": { "path" : "tanktest", "size" : 0, "crc" : "" },
        "tanktest_mat": { "path" : "tanktest_mat", "size" : 0, "crc" : "" },
        "uitest": { "path" : "uitest", "size" : 0, "crc" : "" },
		"cubetank": { "path" : "cubetank", "size" : 0, "crc" : "" },
		"tanktex": { "path" : "tanktex", "size" : 0, "crc" : "" },
		"windowtest": { "path" : "windowtest", "size" : 0, "crc" : "" }
    }
}
```