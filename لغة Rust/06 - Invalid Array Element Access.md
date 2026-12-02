

دعنا نرى ماذا يحدث إذا حاولت الوصول إلى element من array يقع بعد نهاية الـ array. افترض أنك شغّلت هذا code، المشابه للعبة التخمين في Chapter 2، للحصول على index خاص بـ array من المستخدم:

  

Filename: src/main.rs

  

This code panics!

  

Rust

```
use std::io;

fn main() {
    let a = [1, 2, 3, 4, 5];

    println!("Please enter an array index.");

    let mut index = String::new();

    io::stdin()
        .read_line(&mut index)
        .expect("Failed to read line");

    let index: usize = index
        .trim()
        .parse()
        .expect("Index entered was not a number");

    let element = a[index];

    println!("The value of the element at index {index} is: {element}");
}
```

هذا الـ code يتم تجميعه (compiles) بنجاح. إذا شغّلت هذا الـ code باستخدام `cargo run` وأدخلت 0 أو 1 أو 2 أو 3 أو 4، فسيطبع البرنامج القيمة المقابلة لذلك الـ index داخل الـ array. أما إذا أدخلت رقماً يقع بعد نهاية الـ array، مثل 10، فسترى مخرجات مشابهة لهذه:

  

Plaintext

```
thread 'main' panicked at src/main.rs:19:19:
index out of bounds: the len is 5 but the index is 10
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
```

أدى البرنامج إلى حدوث runtime error عند نقطة استخدام قيمة غير صالحة في عملية الـ indexing. خرج البرنامج مع رسالة خطأ ولم ينفّذ تعليمة `println!` الأخيرة. عندما تحاول الوصول إلى element باستخدام الـ indexing، سيتحقق Rust من أن الـ index الذي حددته أقل من طول الـ array. إذا كان الـ index أكبر من أو يساوي الطول، فسيحدث panic في Rust. يجب أن يحدث هذا الفحص أثناء الـ runtime، خاصة في هذه الحالة، لأن الـ compiler لا يستطيع بأي حال معرفة القيمة التي سيدخلها المستخدم عندما يشغّل الـ code لاحقاً.

  

يُعد هذا مثالاً على مبادئ memory safety في Rust أثناء العمل. في العديد من low-level languages، لا يتم إجراء هذا النوع من الفحص، وعندما تزوّد البرنامج بـ index غير صحيح، يمكن الوصول إلى memory غير صالحة. يحميك Rust من هذا النوع من الأخطاء عبر الخروج الفوري بدلاً من السماح بالوصول إلى الـ memory والاستمرار. يناقش Chapter 9 المزيد حول error handling في Rust وكيف يمكنك كتابة code قابل للقراءة وآمن لا يسبب panic ولا يسمح بالوصول غير الصالح إلى الـ memory.

#لغة_rust

---

التالي: [[07 - Functions]]
