---
title: string / byte / rune
weight: 3
date: 2026-11-30
draft: false
---

Go 的 `string` 是一串字节。处理 UTF-8 文本时，`byte` 表示单个字节，`rune` 表示一个 Unicode 码点。一个常见汉字占 3 个 UTF-8 字节，但在 `[]rune` 中只占一个元素。

## 1. 同一个字符串为什么会有两个长度

**题目**

```go
func main() {
	s := "Go语言"
	fmt.Println(len(s), len([]rune(s)))
}
```

**答案**

```text
8 4
```

**推演**

`len(s)` 返回字节数。`G`、`o` 各占 1 字节，`语`、`言` 各占 3 字节，合计 8 字节。`len([]rune(s))` 返回转换后切片的元素数，一共 4 个码点。只需要计数时，可以用 `utf8.RuneCountInString(s)`，省去创建 `[]rune`。

**模型**

```text
len(s) 返回字节数，len([]rune(s)) 返回 Unicode 码点数。
```

## 2. 遍历和截取时，索引按什么数

**题目**

```go
func main() {
	s := "Go语言"
	for i, r := range s {
		fmt.Printf("%d %c\n", i, r)
	}
	fmt.Printf("%x\n", s[2])
	fmt.Println(string([]rune(s)[2:3]))
}
```

**答案**

```text
0 G
1 o
2 语
5 言
e8
语
```

**推演**

`range` 每轮解码一个 `rune`，索引 `i` 是这个 `rune` 在原字符串里的起始字节位置。因此 `语` 从字节 `2` 开始，`言` 从字节 `5` 开始。`s[2]` 只拿到 `语` 的第一个字节 `0xe8`。同样，`s[2:3]` 只截取一个字节。转换成 `[]rune` 再截取 `[2:3]`，才能拿到完整的 `语`。

**模型**

```text
string 的下标和切片边界按字节算。
range string 给出字节偏移和 rune，[]rune 的下标按码点算。
```

`rune` 计数适合题目按 Unicode 码点计数的场景。带组合重音的字母和一些 emoji 看起来是一个字符，编码中可能包含多个码点。
