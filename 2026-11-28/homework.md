# 🏠 การบ้าน — 28 พ.ย. 2026

- 🆕 **ยังไม่เคยเรียน decorator ก่อนวันนี้:** ทำ Level 1–3 ใน `2026-11-14/decorators_guided.ipynb` (โจทย์คนละชุดกับวันนี้ ได้ฝึกเพิ่ม)
- ✅ **เคยเรียนแล้ว:** ทำ Level 5–6 ในไฟล์วันนี้ให้จบ (⭐ Level 7–8 ไม่บังคับ)
- ✍️ **ทุกคน:** ทายผลก่อนรัน แล้วอธิบาย 1 ประโยคว่าทำไม
  ```python
  def box(func):
      def wrapper():
          return "[" + func() + "]"
      return wrapper

  def heart(func):
      def wrapper():
          return "♥" + func() + "♥"
      return wrapper

  @box
  @heart
  def name():
      return "Bolt"

  print(name())
  ```
