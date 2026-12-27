# go-roman

电影片尾、古籍页码碰到 XLVII 这种罗马数字，还得掰手指换算。

## 用法

```bash
go-roman to 1994      # 输出 MCMXCIV
go-roman from MCMXCIV # 输出 1994
```

- `to`：整数转罗马数字
- `from`：罗马数字转整数，非法字符会报错

核心逻辑在 `roman.go`，库函数 `ToRoman` / `FromRoman` 可直接调用。
