تتكوّن أجسام functions من سلسلة من statements تنتهي اختياريًا بـ expression. وحتى الآن، لم تتضمن functions التي تناولناها أي ending expression، ولكنك رأيت expression كجزء من statement. وبما أن Rust لغة قائمة على expressions، فإن فهم هذا التمييز أمر مهم؛ إذ لا تحتوي لغات أخرى على نفس هذه الفروق، لذلك دعنا نلقي نظرة على ما هي statements وما هي expressions وكيف تؤثر اختلافاتهما على أجسام functions.

  

تُعدّ statements تعليمات تنفّذ إجراءً معينًا ولا تُرجع قيمة، بينما تُقيَّم expressions لتنتج قيمة ناتجة. دعنا ننظر إلى بعض الأمثلة؛ فنحن في الواقع قد استخدمنا statements وexpressions بالفعل. يُعدّ إنشاء متغير وإسناد قيمة له باستخدام الكلمة المفتاحية `let` بمثابة statement، ففي Listing 3-1 يُعدّ `let y = 6;` عبارة عن statement.

  

اسم الملف: `src/main.rs`

  

Rust

```
fn main() {
    let y = 6;
}
```

Listing 3-1: تصريح دالة `main` يحتوي على statement واحد.

  

كما أن تعريفات functions تُعدّ أيضًا من statements، فالمثال السابق بالكامل يُعدّ statement في حد ذاته، ولكن كما سنرى قريبًا فإن استدعاء function ليس statement. وبما أن statements لا تُرجع قيمًا، فلا يمكنك إسناد `let` statement إلى متغير آخر كما يحاول الكود التالي أن يفعل، وإلا فستحصل على error.

  

اسم الملف: `src/main.rs`

  

Rust

```
fn main() {
    let x = (let y = 6);
}
```

عند تشغيل هذا البرنامج، سيكون الـ error الذي ستحصل عليه شبيهًا بما يلي:

  

Plaintext

```
$ cargo run
   Compiling functions v0.1.0 (file:///projects/functions)
error: expected expression, found `let` statement --> src/main.rs:2:14
  |
2 |     let x = (let y = 6);
  |              ^^^
  |
  = note: only supported directly in conditions of `if` and `while` expressions

warning: unnecessary parentheses around assigned value --> src/main.rs:2:13
  |
2 |     let x = (let y = 6);
  |             ^         ^
  |
  = note: `#[warn(unused_parens)]` (part of `#[warn(unused)]`) on by default
help: remove these parentheses
  |
2 -     let x = (let y = 6);
2 +     let x = let y = 6;
  |

warning: `functions` (bin "functions") generated 1 warning
error: could not compile `functions` (bin "functions") due to 1 previous error; 1 warning emitted
```

إن `let y = 6` statement لا يُرجع قيمة، ولذلك لا يوجد شيء يمكن ربط `x` به، ويختلف هذا عما يحدث في لغات أخرى مثل C وRuby حيث يُرجع الإسناد قيمة الإسناد نفسها، ففي تلك اللغات يمكنك كتابة `x = y = 6` وتصبح كل من `x` و`y` بالقيمة `6`، ولكن هذا ليس هو الحال في Rust.

  

أما expressions فتُقيَّم إلى قيمة وتشكل معظم بقية الكود الذي ستكتبه في Rust. فكّر في عملية حسابية مثل `5 + 6`، فهي expression يُقيَّم إلى القيمة `11`. ويمكن أن تكون expressions جزءًا من statements؛ ففي Listing 3-1 يُعدّ الرقم `6` في `let y = 6;` عبارة عن expression يُقيَّم إلى القيمة `6`. كما أن استدعاء function يُعدّ expression، واستدعاء macro يُعدّ expression، والـ scope block الجديد الذي يُنشأ باستخدام curly brackets يُعدّ أيضًا expression، كما في هذا المثال:

  

اسم الملف: `src/main.rs`

  

Rust

```
fn main() {
    let y = {
        let x = 3;
        x + 1
    };

    println!("The value of y is: {y}");
}
```

هذا الـ expression:

  

Rust

```
{
    let x = 3;
    x + 1
}
```

هو block يُقيَّم في هذه الحالة إلى `4`، وتُربط هذه القيمة بـ `y` كجزء من `let` statement. لاحظ السطر `x + 1` من دون semicolon في نهايته، وهو ما يختلف عن معظم الأسطر التي رأيتها حتى الآن؛ لأن expressions لا تتضمن semicolons في نهايتها، وإذا أضفت semicolon إلى نهاية expression فإنك تحوّله إلى statement وعندها لن يُرجع قيمة. ضع هذا الأمر في ذهنك وأنت تستكشف return values الخاصة بـ functions وexpressions في الجزء التالي.

#لغة_rust

---

التالي: [[10 - Functions with Return Values]]
