يمكن لـ functions إرجاع قيم إلى الكود الذي يستدعيها. نحن لا نُسمّي return values، ولكن يجب علينا تحديد نوعها بعد سهم (`->`). في Rust، تكون return value الخاصة بـ function مرادفة لقيمة final expression الموجود في block الخاص بجسم function. يمكنك الإرجاع المبكر من function باستخدام الكلمة المفتاحية `return` وتحديد قيمة، ولكن معظم functions تُرجع last expression ضمنيًا. فيما يلي مثال على function تُرجع قيمة:

  

اسم الملف: `src/main.rs`

  

Rust

```
fn five() -> i32 {
    5
}

fn main() {
    let x = five();

    println!("The value of x is: {x}");
}
```

لا توجد أي function calls أو macros أو حتى `let` statements داخل `five` function، بل يوجد الرقم `5` وحده فقط، وهذه function صحيحة تمامًا في Rust. لاحظ أن return type الخاص بـ function مُحدَّد أيضًا على هيئة `-> i32`. جرّب تشغيل هذا الكود، وستكون المخرجات شبيهة بما يلي:

  

Plaintext

```
$ cargo run
   Compiling functions v0.1.0 (file:///projects/functions)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.30s
     Running `target/debug/functions`
The value of x is: 5
```

إن الرقم `5` في `five` هو return value الخاص بـ function، ولهذا السبب فإن return type هو `i32`. دعنا نفحص هذا الأمر بتفصيل أكبر؛ فهناك نقطتان مهمتان: أولًا، يُظهر السطر `let x = five();` أننا نستخدم return value الخاص بـ function لتهيئة متغير، وبما أن `five` function تُرجع `5`، فإن هذا السطر يعادل السطر التالي:

  

Rust

```
let x = 5;
```

وثانيًا، لا تحتوي `five` function على أي parameters وتُحدِّد نوع return value، ولكن جسم function عبارة عن `5` منفرد من دون semicolon لأنه expression نريد إرجاع قيمته.

  

دعنا ننظر إلى مثال آخر:

  

اسم الملف: `src/main.rs`

  

Rust

```
fn main() {
    let x = plus_one(5);

    println!("The value of x is: {x}");
}

fn plus_one(x: i32) -> i32 {
    x + 1
}
```

عند تشغيل هذا الكود سيتم طباعة `The value of x is: 6`. ولكن ماذا يحدث إذا وضعنا semicolon في نهاية السطر الذي يحتوي على `x + 1`، فحوّلناه من expression إلى statement؟

  

اسم الملف: `src/main.rs`

  

Rust

```
fn main() {
    let x = plus_one(5);

    println!("The value of x is: {x}");
}

fn plus_one(x: i32) -> i32 {
    x + 1;
}
```

سيؤدي تجميع هذا الكود إلى ظهور error، كما يلي:

  

Plaintext

```
$ cargo run
   Compiling functions v0.1.0 (file:///projects/functions)
error[E0308]: mismatched types
 --> src/main.rs:7:24
  |
7 | fn plus_one(x: i32) -> i32 {
  |    --------            ^^^ expected `i32`, found `()`
  |    |                   |
  |    |                   implicitly returns `()` as its body has no tail or `return` expression
  |    help: try removing the semicolon
8 |     x + 1;
  |          - help: remove this semicolon to return this value

For more information about this error, try `rustc --explain E0308`.
error: could not compile `functions` (bin "functions") due to 1 previous error
```

تكشف رسالة الخطأ الرئيسية `mismatched types` عن جوهر المشكلة في هذا الكود؛ فتعريف `plus_one` function ينص على أنها ستُرجع `i32`، ولكن statements لا تُقيَّم إلى قيمة، وهو ما يُعبَّر عنه بـ `()` الذي يُسمّى unit type. ولذلك لا يتم إرجاع أي شيء، مما يتعارض مع تعريف function ويؤدي إلى حدوث error. وفي هذه المخرجات، يقدّم Rust رسالة قد تساعد في معالجة هذه المشكلة، حيث يقترح إزالة semicolon مما سيصلح هذا error.

#لغة_rust

---

التالي: [[11 - Comments]]
