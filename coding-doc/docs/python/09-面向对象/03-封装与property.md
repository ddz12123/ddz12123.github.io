# 9.3 封装与 @property

**封装**只解决一件事：**不让外部代码乱改对象的数据，把校验规则锁在类里面。**

这一节只用 `BankAccount`（银行账户）这一个例子，从“漏洞百出”一步步改到“安全又好写”。

## 痛点：属性裸露会发生什么

```python live_py title=公开属性可以被随便改
class BankAccount:
    def __init__(self, owner, balance):
        self.owner = owner
        self.balance = balance

account = BankAccount("小明", 100)
account.balance = -999          # 不会报错，但余额变成负数了
print(account.balance)
```

预期输出：

```text
-999
```

`balance` 裸露在外面，外部代码想填负数、字符串都可以，类完全管不住。

## 第一步：命名约定（公开、`_`、`__`）

Python **没有** Java 那种真正的 `private` 关键字，而是用下划线数量表达访问意图：

| 写法 | 外部能直接访问吗 | 作用 | 日常怎么用 |
| --- | --- | --- | --- |
| `balance` | 能 | 公开属性，外部随便读写 | 没限制的数据 |
| `_balance` | 能（靠自觉别碰） | 约定为**内部属性** | **最推荐，95% 的情况用它** |
| `__balance` | `obj.__balance` 会报错，但 `obj._类名__balance` 仍能访问 | 触发**名称改写**，防子类撞名 | 极少数担心子类同名冲突时才用 |

验证一下单下划线和双下划线的真实区别：

```python live_py title=单下划线与双下划线的区别
class BankAccount:
    def __init__(self, balance):
        self._balance = balance     # 单下划线：只是提醒“内部用”
        self.__secret = "123456"    # 双下划线：会被改名为 _BankAccount__secret

acc = BankAccount(100)
print(acc._balance)                 # 语法上照样能读
print(acc._BankAccount__secret)     # 改名后照样能读
```

预期输出：

```text
100
123456
```

直接写 `acc.__secret` 则会报 `AttributeError`：

```python
print(acc.__secret)
# AttributeError: 'BankAccount' object has no attribute '__secret'
```

> **记住结论**：Python 的 `_` 和 `__` 都是**“防手滑”，不是“防黑客”**。平时把内部数据写成单下划线 `_balance`，就足以表达“别在外面直接改它”的意思。

## 第二步：用方法把关业务操作

把真正存钱的变量改成 `_balance`，外部只能通过 `deposit()`（存钱）和 `withdraw()`（取钱）来改余额：

```python live_py title=用方法保护余额
class BankAccount:
    def __init__(self, owner, balance=0):
        self.owner = owner
        self._balance = balance

    def deposit(self, amount):
        if amount <= 0:
            raise ValueError("存款金额必须大于 0")
        self._balance += amount

    def withdraw(self, amount):
        if amount <= 0:
            raise ValueError("取款金额必须大于 0")
        if amount > self._balance:
            raise ValueError("余额不足")
        self._balance -= amount

account = BankAccount("小明", 100)
account.deposit(50)
account.withdraw(30)
print(account._balance)
```

预期输出：

```text
120
```

但这里还有两个小尴尬：

1. 想读余额时，外部得去碰内部变量 `account._balance`，不够优雅；
2. 万一外面写了 `account.balance = -50`，还是拦不住。

**`@property`** 正好解决这两个问题。

## 第三步：用 `@property` 让读写属性自动走校验

`@property` 的作用是：**外面看起来像普通属性（`account.balance`），实际执行的是类里的方法。**

### 用法 1：只读属性（不让改）

只写 `@property`，不写 setter，这个属性就是**只读**的，而且每次读取都会现算：

```python live_py title=只读property
class BankAccount:
    def __init__(self, owner, balance=0):
        self.owner = owner
        self._balance = balance

    @property
    def is_empty(self):             # 访问时不用加括号
        return self._balance == 0

account = BankAccount("小明", 100)
print(account.is_empty)

account._balance = 0
print(account.is_empty)             # 余额变了，它会自动跟着变
```

预期输出：

```text
False
True
```

如果外部强行赋值 `account.is_empty = True`，会直接报 `AttributeError`。

### 用法 2：可读可写 + 自动校验（getter + setter）

再加一个 `@balance.setter`，外部写 `account.balance = ...` 时就会自动先校验：

```python live_py title=带校验的property
class BankAccount:
    def __init__(self, owner, balance=0):
        self.owner = owner
        self.balance = balance      # 会自动走下面的 setter！

    @property
    def balance(self):
        return self._balance        # 读：返回内部保存的值

    @balance.setter
    def balance(self, value):
        if value < 0:
            raise ValueError("余额不能为负数")
        self._balance = value       # 写：先校验，再存到 _balance

    @property
    def is_empty(self):
        return self._balance == 0

    def deposit(self, amount):
        if amount <= 0:
            raise ValueError("存款金额必须大于 0")
        self.balance += amount

    def withdraw(self, amount):
        if amount <= 0:
            raise ValueError("取款金额必须大于 0")
        if amount > self.balance:
            raise ValueError("余额不足")
        self.balance -= amount

account = BankAccount("小明", 100)
print(account.balance, account.is_empty)

account.deposit(50)
account.withdraw(150)
print(account.balance, account.is_empty)

try:
    account.balance = -50           # 触发 setter，直接被拦住
except ValueError as e:
    print("拦截成功:", e)
```

预期输出：

```text
100 False
0 True
拦截成功: 余额不能为负数
```

写 `@property` 时**只需要盯紧 3 个细节**：

1. **内部存值的名字要加下划线**（`self._balance`）。如果 setter 里不小心写成 `self.balance = value`，会再次触发 setter 自己，陷入无限循环报错（`RecursionError`）；
2. **getter 和 setter 的方法名必须相同**（都叫 `balance`），`@balance.setter` 才能正确挂上去；
3. **`__init__` 里的 `self.balance = balance` 也会走 setter**，所以对象一创建就自动完成了校验。

## 常见坑速查

| 现象 | 原因 | 解法 |
| --- | --- | --- |
| `RecursionError: maximum recursion depth exceeded` | 在 setter 或 getter 里写了 `self.balance`（没加下划线），自己调自己 | 内部读写统一改用 `self._balance` |
| `AttributeError: property 'xxx' ... has no setter` | 只写了 `@property`，却试图给它赋值 | 要么别赋值（只读），要么补上 `@xxx.setter` |
| 加了 `@property` 后还写 `account.balance()` | 把属性当成方法加了括号 | 直接写 `account.balance` |

## 怎么选：普通属性 vs `@property` vs 方法

| 写法 | 适用场景 | 例子 |
| --- | --- | --- |
| 普通属性 `self.owner` | 没有校验、也不需要动态计算 | 用户名、标题 |
| `@property` | 看起来是个“值”，但要**只读**、**现算**或**赋值校验** | `account.balance`、`account.is_empty` |
| 普通方法 `def deposit()` | 代表一个**动作**，或者需要传额外参数 | `account.deposit(50)`、`account.withdraw(30)` |

不要一上来把所有属性都套上 `@property`。先写普通属性，**等真的需要校验或动态计算时再改成 `@property`**——调用方的代码一行都不用改。

## 本节小结

- 封装 = 藏起内部数据（`_xxx`）+ 在统一入口里校验；
- Python 没有真 `private`：日常用单下划线 `_name` 就够，双下划线 `__name` 只是防子类撞名的名称改写；
- `@property` 让方法像属性一样访问（不加括号），不写 setter 就是只读属性；
- 加 `@属性名.setter` 可在赋值时校验；**内部存储必须用另一个名字**（如 `_balance`）防无限递归；
- 先写普通属性，有校验或动态计算需求时再升级成 `@property`。

下一节学**继承与多态**，解决多个类之间代码重复和接口统一的问题。
