# C99 指定初始化器简要笔记

## 1. 概念

- 语法：`arr[] = { [index] = value, ... };`
- 功能：按下标初始化，未写的元素默认 0/NULL。
- 要求：C99 及以上标准。

## 2. 示例

```c
int a[5] = { [3] = 7, [0] = 1 }; // => {1,0,0,7,0}

typedef enum { P_NONE, P_X, P_Y, P_MMS, P__COUNT } ParamID;
const char* PARAM_SYMBOL_TABLE[P__COUNT] = {
    [P_NONE] = "-----",
    [P_X]    = "X",
    [P_Y]    = "Y",
    [P_MMS]  = "MM/S"
};
```

## 3. 注意

- 顺序可乱：`[0]`, `[3]`, `[2]` 都行。
- **不能**写 `[0]=` 空值。
- 未写的元素自动置零。
- 重复下标 → 后面的覆盖前面的。

## 4. 用法

```c
const char* s = PARAM_SYMBOL_TABLE[P_X]; // "X"
```

```c
static const Instruction CMD_DEFAULT_TEMPLATES[] = 
{
    // CMD_ID           // Parameter 1                               // Parameter 2
    // -----------------------------------------------------------------------------------------------------
    [CMD_NONE]  = { .p1 = {.is_numeric=0, .sym_val=P_NONE},  .p2 = {.is_numeric=0, .sym_val=P_NONE}  },
    [CMD_FWD]   = { .p1 = {.is_numeric=1, .num_val=0},       .p2 = {.is_numeric=0, .sym_val=P_X}     },
    [CMD_REV]   = { .p1 = {.is_numeric=1, .num_val=0},       .p2 = {.is_numeric=0, .sym_val=P_X}     },
    [CMD_SPEED] = { .p1 = {.is_numeric=1, .num_val=1000},    .p2 = {.is_numeric=0, .sym_val=P_MMS}   },
    [CMD_STOP]  = { .p1 = {.is_numeric=0, .sym_val=P_X},     .p2 = {.is_numeric=0, .sym_val=P_WAIT}  },
    [CMD_DELAY] = { .p1 = {.is_numeric=1, .num_val=1000},    .p2 = {.is_numeric=0, .sym_val=P_NONE}  },
    [CMD_OUT]   = { .p1 = {.is_numeric=1, .num_val=1},       .p2 = {.is_numeric=0, .sym_val=P_HIGH}  },
    [CMD_INPUT] = { .p1 = {.is_numeric=1, .num_val=1},       .p2 = {.is_numeric=1, .num_val=0}     }, // 示例: INPUT 00001 T0000 (WH001格式需特殊处理)
    [CMD_LOOP]  = { .p1 = {.is_numeric=1, .num_val=1},       .p2 = {.is_numeric=1, .num_val=1}     }, // 示例: LOOP L0001 L0001
    [CMD_JUMP]  = { .p1 = {.is_numeric=1, .num_val=1},       .p2 = {.is_numeric=0, .sym_val=P_NONE}  },
    [CMD_COUNT] = { .p1 = {.is_numeric=0, .sym_val=P_ADD},   .p2 = {.is_numeric=0, .sym_val=P_NONE}  },
    [CMD_HOME]  = { .p1 = {.is_numeric=0, .sym_val=P_X},     .p2 = {.is_numeric=0, .sym_val=P_POS}   },
    [CMD_END]   = { .p1 = {.is_numeric=0, .sym_val=P_STOP},  .p2 = {.is_numeric=0, .sym_val=P_NONE}  },
    [CMD_CJEQ]  = { .p1 = {.is_numeric=1, .num_val=10},      .p2 = {.is_numeric=1, .num_val=1}     }  // 示例: CJEQ 00010 L0001
};
```

