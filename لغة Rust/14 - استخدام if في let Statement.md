
نظرًا لأن `if` تُعد `expression`، يمكننا استخدامها على الجانب الأيمن من `let` statement لإسناد النتيجة إلى `variable`، كما هو موضح في Listing 3-2.

اسم الملف: `src/main.rs`
```rust
fn main() {
    let condition = true;
    let number = if condition { 5 } else { 6 };

    println!("The value of number is: {number}");
}
```
*Listing 3-2: إسناد نتيجة `if` expression إلى `variable`*

سيتم ربط الـ `variable` المسمى `number` بقيمة بناءً على نتيجة `if` expression. قم بتشغيل هذا الكود لترى ما سيحدث:

```text
$ cargo run
   Compiling branches v0.1.0 (file:///projects/branches)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.30s
     Running `target/debug/branches`
The value of number is: 5
```

تذكر أن الـ `blocks` الخاصة بالكود يتم تقييمها لتعود بآخر `expression` بداخلها، وأن الأرقام بحد ذاتها تُعد `expressions` أيضًا. في هذه الحالة، تعتمد قيمة `if` expression بالكامل على أي `block` من الكود يتم تنفيذه. وهذا يعني أن القيم التي يُحتمل أن تكون نتائج من كل `arm` في `if` يجب أن تكون من نفس الـ `type`؛ ففي Listing 3-2، كانت نتائج كل من `if` arm و `else` arm عبارة عن `i32` integers. وإذا كانت الـ `types` غير متطابقة، كما في المثال التالي، فسنحصل على خطأ:

اسم الملف: `src/main.rs`

هذا الكود لا ينجح في الـ `compile`!
```rust
fn main() {
    let condition = true;

    let number = if condition { 5 } else { "six" };

    println!("The value of number is: {number}");
}
```

عندما نحاول عمل `compile` لهذا الكود، سنحصل على خطأ. فالـ `if` arm و `else` arm يحتويان على قيم ذات `types` غير متوافقة، وتوضح Rust بالضبط أين تجد المشكلة في البرنامج:

```text
$ cargo run
   Compiling branches v0.1.0 (file:///projects/branches)
error[E0308]: `if` and `else` have incompatible types
 --> src/main.rs:4:44
  |
4 |     let number = if condition { 5 } else { "six" };
  |                                 -          ^^^^^ expected integer, found `&str`
  |                                 |
  |                                 expected because of this

For more information about this error, try `rustc --explain E0308`.
error: could not compile `branches` (bin "branches") due to 1 previous error
```

يتم تقييم الـ `expression` الموجود في `if` block إلى `integer`، بينما يتم تقييم الـ `expression` الموجود في `else` block إلى `string`. هذا لن يعمل، لأن الـ `variables` يجب أن تمتلك `type` واحدًا فقط، وتحتاج Rust إلى معرفة ما هو الـ `type` الخاص بالـ `variable` المسمى `number` بشكل قاطع أثناء الـ `compile time`. إن معرفة الـ `type` الخاص بـ `number` يتيح للـ `compiler` التحقق من أن الـ `type` صالح في كل مكان نستخدم فيه `number`. ولن تكون Rust قادرة على فعل ذلك إذا كان الـ `type` الخاص بـ `number` يُحدَّد فقط أثناء الـ `runtime`؛ حيث سيكون الـ `compiler` أكثر تعقيدًا وسيقدم ضمانات أقل حول الكود إذا كان عليه تتبع عدة `types` افتراضية لأي `variable`.

#لغة_rust

---

التالي: [[15 - التكرار باستخدام الـ Loops]]
