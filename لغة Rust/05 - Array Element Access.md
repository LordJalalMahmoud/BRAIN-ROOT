إن الـ array هي عبارة عن قطعة واحدة من الـ memory ذات حجم معروف وثابت ويمكن أن يتم تخصيصها على الـ stack. يمكنك الوصول إلى الـ elements الخاصة بالـ array باستخدام الـ indexing، بهذا الشكل:

  

Filename: src/main.rs

  

Rust

```
fn main() {
    let a = [1, 2, 3, 4, 5];

    let first = a[0];
    let second = a[1];
}
```

في هذا المثال، الـ variable الذي يحمل اسم first سيحصل على الـ value رقم 1 لأن تلك هي الـ value الموجودة عند الـ index رقم [0] في الـ array. والـ variable الذي يحمل اسم second سيحصل على الـ value رقم 2 من الـ index رقم [1] في الـ array.

#لغة_rust

---

التالي: [[06 - Invalid Array Element Access]]
