

يسعى جميع المبرمجين إلى جعل الـ code الخاص بهم سهل الفهم، ولكن في بعض الأحيان يكون هناك ما يبرر تقديم شرح إضافي. في هذه الحالات، يترك المبرمجون comments في الـ source code الخاص بهم سيتجاهلها الـ compiler، ولكن قد يجدها الأشخاص الذين يقرؤون الـ source code مفيدة.

إليك comment بسيط:

```rust
// hello, world
```

في Rust، يبدأ الأسلوب المتعارف عليه (idiomatic) للـ comment ببدء الـ comment بشرطتين مائلتين (slashes)، ويستمر الـ comment حتى نهاية السطر. بالنسبة للـ comments التي تمتد إلى ما بعد سطر واحد، ستحتاج إلى تضمين `//` في كل سطر، هكذا:

```rust
// So we're doing something complicated here, long enough that we need
// multiple lines of comments to do it! Whew! Hopefully, this comment will
// explain what's going on.
```

يمكن أيضاً وضع الـ comments في نهاية الأسطر التي تحتوي على code:

اسم الملف: `src/main.rs`

```rust
fn main() {
    let lucky_number = 7; // I'm feeling lucky today
}
```

ولكنك ستراها في أغلب الأحيان مستخدمة بهذا التنسيق، مع وجود الـ comment في سطر منفصل أعلى الـ code الذي يوضحه:

اسم الملف: `src/main.rs`

```rust
fn main() {
    // I'm feeling lucky today
    let lucky_number = 7;
}
```

تمتلك Rust أيضاً نوعاً آخر من الـ comments، وهو documentation comments، والذي سنناقشه في قسم "Publishing a Crate to Crates.io" من الفصل 14.

#لغة_rust

---

التالي: [[12 - Control Flow]]
