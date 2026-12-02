يمكنك استخدام شروط متعددة عن طريق دمج `if` و `else` في `else if` expression. على سبيل المثال:

اسم الملف: `src/main.rs`

```rust
fn main() {
    let number = 6;

    if number % 4 == 0 {
        println!("number is divisible by 4");
    } else if number % 3 == 0 {
        println!("number is divisible by 3");
    } else if number % 2 == 0 {
        println!("number is divisible by 2");
    } else {
        println!("number is not divisible by 4, 3, or 2");
    }
}
```

يمتلك هذا البرنامج أربعة مسارات محتملة يمكن أن يسلكها. بعد تشغيله، يجب أن ترى الـ `output` التالي:

```text
$ cargo run
   Compiling branches v0.1.0 (file:///projects/branches)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.31s
     Running `target/debug/branches`
number is divisible by 3
```

عند تنفيذ هذا البرنامج، فإنه يتحقق من كل `if` expression بالترتيب، وينفذ أول `body` يُقيّم فيه الشرط إلى `true`. لاحظ أنه على الرغم من أن 6 يقبل القسمة على 2، إلا أننا لا نرى الـ `output` `number is divisible by 2`، ولا نرى النص `number is not divisible by 4, 3, or 2` من الـ `else` block. وذلك لأن Rust ينفذ فقط الـ `block` الخاص بأول شرط `true`، وبمجرد أن يجد واحداً، فإنه لا يتحقق حتى من البقية.

قد يؤدي استخدام الكثير من `else if` expressions إلى إحداث فوضى في الـ `code` الخاص بك، لذا إذا كان لديك أكثر من واحد، فقد ترغب في إجراء `refactor` للـ `code` الخاص بك. يصف الفصل 6 `branching construct` قوي في Rust يُدعى `match` لهذه الحالات.

#لغة_rust

---

التالي: [[14 - استخدام if في let Statement]]
