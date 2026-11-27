# 📘 Student Guide — 28 พ.ย. 2026: Decorators ภาค 2

> เปิดดูระหว่างทำได้เลย แต่ละหัวข้อบอกว่าใช้กับ **ส่วนไหน**
> ตัวอย่างในนี้เป็น **คนละโจทย์** กับในไฟล์งาน ใช้ดูท่า แล้วเอาไปปรับเอง

---

## 1. function เป็น object → เรื่องที่ 1
| เขียน | ได้อะไร | เปรียบเทียบ |
|---|---|---|
| `sing` | ตัว function | ถือรีโมต |
| `sing()` | ผลจากการเรียก | กดปุ่ม |

```python
def sing():
    return "🎵"

def cheer(action):         # รับรีโมตเข้ามา
    return action() + "!"  # แล้วกดเอง

print(cheer(sing))         # ส่งรีโมต ไม่ใส่วงเล็บ

songs = {"a": sing}        # เก็บใน dict ไม่ใส่วงเล็บ
pick = songs.get("b")      # ไม่มีปุ่มนี้ → None
```

| อาการ | สาเหตุ |
|---|---|
| `'str' object is not callable` | เก็บหรือส่ง `f()` แทน `f` |
| ได้ `<function sing at 0x...>` | ลืมใส่ `()` ตอนจะเรียก |

---

## 2. closure + `nonlocal` → เรื่องที่ 2
function สร้าง function แล้วคืนออกไป ตัวที่ออกไป **จำตัวแปรชั้นนอก** ได้

```python
def make_piggy():
    coins = 0
    def drop(n):
        nonlocal coins      # จะเปลี่ยนค่าชั้นนอก ต้องบอก
        coins += n
        return coins
    return drop             # คืนตัว function (ไม่มีวงเล็บ)

pig = make_piggy()
print(pig(5), pig(2))       # 5 7
```

| ทำอะไรกับตัวแปรชั้นนอก | ต้อง `nonlocal` ไหม |
|---|:-:|
| แค่อ่าน | ไม่ต้อง |
| เปลี่ยนค่า (`+=`, `=`) | **ต้อง** |

| อาการ | สาเหตุ |
|---|---|
| `UnboundLocalError` | ลืม `nonlocal` |
| ค่าไม่สะสม เริ่มใหม่ทุกครั้ง | สร้างตัวนับไว้ **ใน** function ข้างใน |

---

## 3. decorator → เรื่องที่ 3 · ด่านประตู
**decorator** = function ที่รับ function แล้วคืน function ใหม่ (wrapper) ที่ทำอะไรเพิ่ม โดยไม่แก้ของเดิม

```python
def loud(func):             # คนห่อ
    def wrapper():          # กล่อง
        text = func()       # เปิดของข้างใน
        return text.upper() # ส่งผลออก
    return wrapper          # ส่งกล่อง (ไม่มีวงเล็บ)

@loud                       # = greet = loud(greet)
def greet():
    return "hi"
```

**3 กฎของ wrapper**
1. **เรียก** `func()`
2. **return** ผลลัพธ์
3. decorator **return wrapper** (ไม่มีวงเล็บ)

**ซ้อนหลายชั้น:** ตัวล่างห่อก่อน ตัวบนห่อทับข้างนอก
```python
@a
@b
def f(): ...     # = a(b(f))
```

---

## 4. กล่องที่ห่อได้ทุก function → Level 4
```python
from functools import wraps

def polite_log(func):
    @wraps(func)                     # ติดป้ายชื่อเดิม
    def wrapper(*args, **kwargs):    # รับทุกแบบ
        print("ได้รับ", len(args), "ค่า")
        return func(*args, **kwargs) # ส่งต่อให้ครบ
    return wrapper
```
| | เก็บเป็น | ตัวอย่าง |
|---|---|---|
| `*args` | tuple | `f(1, 2)` → `(1, 2)` |
| `**kwargs` | dict | `f(speed=5)` → `{'speed': 5}` |

`f"{x!r}"` แสดงค่าแบบในโค้ด: `'N'` (string มีเครื่องหมายคำพูด)

---

## 5. decorator ที่รับค่า → Level 5–6
```python
def add_tail(tail):              # ชั้น 1 รับค่าตั้งค่า
    def decorator(func):         # ชั้น 2 รับ function
        @wraps(func)
        def wrapper(*args, **kwargs):   # ชั้น 3 ทำงานจริง
            return func(*args, **kwargs) + tail
        return wrapper
    return decorator

@add_tail("~")                   # = f = add_tail("~")(f)
def f(): ...
```
- wrapper **ไม่จำเป็นต้องเรียก** func เสมอ ไม่ผ่านเงื่อนไขก็ return อย่างอื่นได้

---

## 🆘 อาการที่เจอบ่อย
| อาการ | ดูตรงไหน |
|---|---|
| ได้ `None` | wrapper ลืม `return` |
| `'str' object is not callable` | เก็บ `f()` แทน `f` |
| `UnboundLocalError` | ลืม `nonlocal` |
| `wrapper() takes 0 positional arguments` | ลืม `*args, **kwargs` |
| `'NoneType' object is not callable` | ลืม `return wrapper` หรือ `return decorator` |
| ชื่อ function กลายเป็น `wrapper` | ลืม `@wraps(func)` |

## 🗂️ สรุปคำ
| คำ | ความหมาย |
|---|---|
| decorator | function ที่รับ function แล้วคืน function ใหม่ที่ทำอะไรเพิ่ม |
| wrapper | function ใหม่ที่ห่อของเดิม |
| closure | function ข้างในที่จำตัวแปรชั้นนอกได้ |
| `@deco` | เขียนย่อของ `f = deco(f)` |
