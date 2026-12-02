---
title: 错误包装 / errors.Is / errors.As
weight: 4
date: 2026-11-30
draft: false
---

用 `fmt.Errorf` 的小写 `%w` 给错误补充上下文，并保留原始错误供调用方检查。查包装链里的指定错误值用 `errors.Is`，提取指定类型的错误用 `errors.As`。

## 1. 包装后的错误还能用 == 比较吗

**题目**

```go
var ErrNotFound = errors.New("not found")

func main() {
	err := fmt.Errorf("query user 42: %w", ErrNotFound)
	textOnly := fmt.Errorf("query user 42: %v", ErrNotFound)
	fmt.Println(err == ErrNotFound, errors.Is(err, ErrNotFound))
	fmt.Println(errors.Is(textOnly, ErrNotFound))
}
```

**答案**

```text
false true
false
```

**推演**

`err` 是 `fmt.Errorf` 新建的外层错误，直接和 `ErrNotFound` 比较得到 `false`。`errors.Is` 会检查外层错误，再按包装关系往里找，因此能匹配到 `ErrNotFound`。这里的 `%v` 只把原错误的文本写进新错误，`errors.Is` 没有包装关系可查。

**模型**

```text
%w 保留包装关系，%v 在这个例子里只保留文本。
errors.Is(err, target) 判断包装链里是否有匹配的错误值。
```

## 2. 怎样取出包装错误里的字段

**题目**

```go
type QueryError struct {
	UserID int
}

func (e *QueryError) Error() string {
	return fmt.Sprintf("user %d not found", e.UserID)
}

func main() {
	err := fmt.Errorf("load profile: %w", &QueryError{UserID: 42})
	var queryErr *QueryError
	if errors.As(err, &queryErr) {
		fmt.Println(queryErr.UserID)
	}
}
```

**答案**

```text
42
```

**推演**

`errors.As` 找到了可赋给 `queryErr` 的 `*QueryError`，把它存入 `queryErr`，然后返回 `true`。`queryErr` 的类型是 `*QueryError`，这里传的是变量的地址 `&queryErr`，因为 `errors.As` 需要给这个变量赋值。

**模型**

```text
先声明要接收的错误类型，再把变量地址传给 errors.As。
匹配成功后，可以从变量读取该类型的字段或调用它的方法。
```
