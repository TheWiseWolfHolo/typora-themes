# 雨后的书店

那天下午，店员把门口的书架往里挪了半尺。屋檐滴下来的水刚好落在旧书架的印子上，一滴一滴，把水泥地染成了深灰色。

> The rain had stopped, but the bookshop still sounded like rain.

## 书页之间

我翻开一本旧地图册，里面夹着一张写着 **17:45** 的车票。铅笔在背面留了一句话，*到站记得往左看*。

| 书名 | 页数 | 标价 |
| --- | ---: | ---: |
| 城市散步 | 128 | 36.00 |
| A Field Guide to Rain | 216 | 58.50 |
| 岛屿地图集 | 304 | 112.00 |

## 阅读笔记

- [x] 找到地图上的旧站名
- [ ] 核对车票上的日期
- [ ] 把这页夹回原处

按每分钟两页估算，读完第一本需要 `64` 分钟。

```python
from math import ceil

def reading_minutes(pages: int, pace: float = 2.0) -> int:
    """Estimate reading time in whole minutes."""
    return ceil(pages / pace)

print(reading_minutes(128))
```

$$
t = \left\lceil \frac{N}{v} \right\rceil
$$

---

[返回主题目录](../README.md)
