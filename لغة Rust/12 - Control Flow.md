**Control Flow**

تُعد القدرة على تشغيل جزء من الـ `code` اعتمادًا على ما إذا كان شرط ما `true`، والقدرة على تشغيل جزء من الـ `code` بشكل متكرر طالما أن شرطًا ما `true`، من اللبنات الأساسية في معظم لغات البرمجة. وأكثر التراكيب شيوعًا التي تتيح لك التحكم في `flow of execution` لـ `Rust code` هي `if expressions` و `loops`.

### `if` Expressions

يتيح لك الـ `if expression` عمل `branch` للـ `code` الخاص بك اعتمادًا على الشروط. أنت تقدم شرطًا ثم تحدد: "إذا تحقق هذا الشرط، قم بتشغيل هذا الـ `block` من الـ `code`. وإذا لم يتحقق الشرط، لا تقم بتشغيل هذا الـ `block` من الـ `code`."

أنشئ مشروعًا جديدًا باسم `branches` في مجلد `projects` الخاص بك لاستكشاف الـ `if expression`. في الملف `src/main.rs`، أدخل ما يلي:

اسم الملف: `src/main.rs`

```rust
fn main() {
    let number = 3;

    if number < 5 {
        println!("condition was true");
    } else {
        println!("condition was false");
    }
}
```

تبدأ جميع الـ `if expressions` بالـ `keyword` `if`، متبوعةً بشرط. في هذه الحالة، يتحقق الشرط مما إذا كان للمتغير `number` قيمة أقل من 5 أم لا. نضع الـ `block` من الـ `code` المراد تنفيذه إذا كان الشرط `true` مباشرةً بعد الشرط داخل `curly brackets`. تُسمى الـ `blocks` من الـ `code` المرتبطة بالشروط في الـ `if expressions` أحيانًا بـ `arms`، تمامًا مثل الـ `arms` في الـ `match expressions` التي ناقشناها في قسم "Comparing the Guess to the Secret Number" من الفصل الثاني.

اختياريًا، يمكننا أيضًا تضمين `else expression`، وهو ما اخترنا فعله هنا، لمنح البرنامج `block` بديلًا من الـ `code` لتنفيذه في حال تم تقييم الشرط إلى `false`. إذا لم تقدم `else expression` وكان الشرط `false`، فسيتخطى البرنامج الـ `if block` وينتقل إلى الجزء التالي من الـ `code`.

جرب تشغيل هذا الـ `code`؛ يجب أن ترى الـ `output` التالي:

```text
$ cargo run
   Compiling branches v0.1.0 (file:///projects/branches)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.31s
     Running `target/debug/branches`
condition was true
```

لنجرب تغيير قيمة `number` إلى قيمة تجعل الشرط `false` لنرى ما سيحدث:

```rust
    let number = 7;
```

شغل البرنامج مرة أخرى، وانظر إلى الـ `output`:

```text
$ cargo run
   Compiling branches v0.1.0 (file:///projects/branches)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.31s
     Running `target/debug/branches`
condition was false
```

تجدر الإشارة أيضًا إلى أن الشرط في هذا الـ `code` يجب أن يكون `bool`. إذا لم يكن الشرط `bool`، فسنحصل على `error`. على سبيل المثال، جرب تشغيل الـ `code` التالي:

اسم الملف: `src/main.rs`

هذا الـ `code` لا يتم عمل `compile` له!
```rust
fn main() {
    let number = 3;

    if number {
        println!("number was three");
    }
}
```

يتم تقييم شرط `if` إلى القيمة `3` هذه المرة، وتُظهر `Rust` هذا الـ `error`:

```text
$ cargo run
   Compiling branches v0.1.0 (file:///projects/branches)
error[E0308]: mismatched types
 --> src/main.rs:4:8
  |
4 |     if number {
  |        ^^^^^^ expected `bool`, found integer

For more information about this error, try `rustc --explain E0308`.
error: could not compile `branches` (bin "branches") due to 1 previous error
```

يشير الـ `error` إلى أن `Rust` توقعت `bool` لكنها حصلت على `integer`. على عكس لغات مثل `Ruby` و `JavaScript`، لن تحاول `Rust` تلقائيًا تحويل الأنواع غير الـ `Boolean` إلى `Boolean`. يجب أن تكون صريحًا وتزود `if` دائمًا بـ `Boolean` كشرط لها. إذا أردنا أن يعمل الـ `if code block` فقط عندما لا يساوي الرقم `0`، على سبيل المثال، يمكننا تغيير الـ `if expression` إلى التالي:

اسم الملف: `src/main.rs`

```rust
fn main() {
    let number = 3;

    if number != 0 {
        println!("number was something other than zero");
    }
}
```

سيؤدي تشغيل هذا الـ `code` إلى طباعة `number was something other than zero`.

#لغة_rust

---

التالي: [[13 - التعامل مع الشروط المتعددة باستخدام else if]]
