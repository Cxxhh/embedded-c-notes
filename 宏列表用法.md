# X-Macro 与枚举使用笔记

## 1. 什么是 `##`

- 在 C 预处理器里，`##` 是 **token pasting operator（标记拼接运算符）**。
- 它会把前后两个记号直接拼接成一个新标识符。

### 示例

```c
#define JOIN(a, b) a##b
JOIN(HELLO, WORLD)  // => HELLOWORLD

#define MAKE_SETTING(name) SETTING_##name
MAKE_SETTING(UNIT)  // => SETTING_UNIT
```

- `#` 把参数变成字符串
- `##` 把参数拼成新符号

------

## 2. X-Macro 表的作用

X-Macro 是 C 里的一种技巧：

- 把所有数据项集中写在一张宏列表里
- 通过不同的 `#define X(...)` 方式展开，生成不同的代码（枚举、字符串表、函数表等）

这样做的好处：

- **单一来源（Single Source of Truth）**：只需修改一张表
- **避免重复**：不用在多个地方维护相同的数据
- **一致性**：枚举顺序、字符串表顺序永远匹配

------

## 3. 示例代码

### 定义表

```c
#define SETTING_ITEM_LIST \
    X(UNIT,        "Unit")       \
    X(PASSWORD,    "Password")   \
    X(POWERHOME,   "PowerHome")  \
    X(X_PLS_PER_REV, "X Pls/Rev") \
    X(X_DST_PER_REV, "X Dst/Rev") \
    X(X_DIR,       "X Dir")       \
    X(X_ACCEL,     "X Accel")     \
    X(X_HOME_SPD,  "X HomeSpd")   \
    X(Y_PLS_PER_REV, "Y Pls/Rev") \
    X(Y_DST_PER_REV, "Y Dst/Rev") \
    X(Y_DIR,       "Y Dir")       \
    X(Y_ACCEL,     "Y Accel")     \
    X(Y_HOME_SPD,  "Y HomeSpd")   \
    X(INTERRUPT1,  "Interrupt1")  \
    X(INTERRUPT2,  "Interrupt2")  \
    X(INTERRUPT3,  "Interrupt3")  \
    X(INTERRUPT4,  "Interrupt4")  \
    X(INTERRUPT5,  "Interrupt5")  \
    X(INTERRUPT6,  "Interrupt6")
```

### 生成枚举

```c
typedef enum {
#define X(name, str) SETTING_##name,
    SETTING_ITEM_LIST
#undef X
    SETTING_ITEM_COUNT
} SettingMenuItem;
```

结果：

```c
SETTING_UNIT,
SETTING_PASSWORD,
SETTING_POWERHOME,
SETTING_X_PLS_PER_REV,
...
SETTING_INTERRUPT6,
SETTING_ITEM_COUNT
```

### 生成字符串数组

```c
typedef struct {
    const char *name;
} MenuItem;

static const MenuItem menu_items[] = {
#define X(name, str) {str},
    SETTING_ITEM_LIST
#undef X
};
```

结果：

```c
{ "Unit" },
{ "Password" },
{ "PowerHome" },
...
{ "Interrupt6" }
```

这样就可以通过 **同一个表** 同时生成枚举和字符串表。

------

## 4. 使用方式

- 获取枚举值：

```c
SettingMenuItem item = SETTING_UNIT;
```

- 获取字符串：

```c
printf("%s\n", menu_items[item].name); // 输出 "Unit"
```

------

## 5. 总结

- `##` 用于宏参数拼接，生成新标识符。
- X-Macro 表的核心是：**一表多用**。
- 在嵌入式菜单、协议字段、命令字等场景非常有用。