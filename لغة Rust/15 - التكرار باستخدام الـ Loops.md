غالباً ما يكون من المفيد تنفيذ block of code أكثر من مرة. ولهذه المهمة، توفر Rust عدة loops، والتي تقوم بتشغيل الـ code الموجود داخل الـ loop body حتى النهاية ثم تبدأ فوراً من البداية مجدداً. ولتجربة الـ loops، لنقم بإنشاء مشروع جديد باسم `loops`.

تحتوي Rust على ثلاثة أنواع من الـ loops: وهي `loop` و `while` و `for`. لنجرب كل واحد منها.

#### تكرار الـ Code باستخدام `loop`

تُخبر الـ keyword `loop` لغة Rust بأن تنفذ block of code مراراً وتكراراً، إما إلى الأبد أو حتى تطلب منها التوقف بشكل صريح.

كمثال على ذلك، قم بتعديل ملف `src/main.rs` في الـ directory الخاص بـ `loops` ليبدو على النحو التالي:

اسم الملف: `src/main.rs`

```rust
fn main() {
    loop {
        println!("again!");
    }
}
```

عندما نقوم بتشغيل هذا البرنامج، سنرى `again!` تُطبع مراراً وتكراراً بشكل مستمر حتى نقوم بإيقاف البرنامج يدوياً. تدعم معظم الـ terminals اختصار لوحة المفاتيح `ctrl-C` لمقاطعة برنامج عالق في loop مستمرة. جرب ذلك:

```text
$ cargo run
   Compiling loops v0.1.0 (file:///projects/loops)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.08s
     Running `target/debug/loops`
again!
again!
again!
again!
^Cagain!
```

يمثل الرمز `^C` الموضع الذي ضغطت فيه على `ctrl-C`.

قد ترى أو لا ترى كلمة `again!` مطبوعة بعد `^C`، اعتماداً على موضع الـ code داخل الـ loop عندما استقبل الـ interrupt signal.

لحسن الحظ، توفر Rust أيضاً طريقة للخروج من الـ loop باستخدام الـ code. يمكنك وضع الـ keyword `break` داخل الـ loop لإخبار البرنامج متى يتوقف عن تنفيذ الـ loop. تذكر أننا فعلنا ذلك في لعبة التخمين في قسم «Quitting After a Correct Guess» من الفصل 2 للخروج من البرنامج عندما فاز المستخدم باللعبة عن طريق تخمين الرقم الصحيح.

كما استخدمنا أيضاً `continue` في لعبة التخمين، والتي تُخبر البرنامج داخل الـ loop بتخطي أي code متبقٍ في هذه الـ iteration من الـ loop والانتقال إلى الـ iteration التالية.

#لغة_rust

---

التالي: [[16 - إرجاع القيم من الـ Loops]]
