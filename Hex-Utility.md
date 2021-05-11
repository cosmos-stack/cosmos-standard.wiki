The Hex Utility of Cosmos.Standard is located under the namespace `Cosmos.Conversions`, and it provides two methods:

- Convert hexadecimal value to `byte[]`
- Convert `byte[]` to hexadecimal value

Usage:

```c#
var dec = "1234567890";
var hex = ScaleConv.X2X(dec, 10, 16); // Should be 499602D2

var bytes = Hex.ToBytes(hex);

Console.Writeline(Hex.ToString(bytes)); 
// => 499602D2
```

> Suggestion
> You can use it in conjunction with `ScaleConv`.

---

- Kanban: https://trello.com/c/RaKQFBg1
- Chinese Version: [https://gitee.com/cosmos-loops/cosmos-standard/wikis/Hex%20%E5%B7%A5%E5%85%B7](https://gitee.com/cosmos-loops/cosmos-standard/wikis/Hex%20%E5%B7%A5%E5%85%B7?sort_id=4000893)