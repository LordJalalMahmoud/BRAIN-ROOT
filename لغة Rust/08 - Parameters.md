## Parameters

يمكننا تعريف functions لتحتوي على parameters، وهي متغيرات خاصة تُعدّ جزءًا من signature الخاص بـ function. عندما تحتوي function على parameters، يمكنك تزويدها بقيم ملموسة لتلك parameters. من الناحية التقنية تُسمّى هذه القيم الملموسة arguments، ولكن في الحديث اليومي يميل الناس إلى استخدام كلمتي parameter وargument بالتبادل للإشارة إما إلى المتغيرات الموجودة في تعريف function أو إلى القيم الملموسة التي تُمرَّر عند استدعاء function.

  

في هذه النسخة من `another_function` نضيف parameter:

  

اسم الملف: `src/main.rs`

  

Rust

```
fn main() {
    another_function(5);
}

fn another_function(x: i32) {
    println!("The value of x is: {x}");
}
```

جرّب تشغيل هذا البرنامج؛ ستظهر لك المخرجات التالية:

  

Plaintext

```
$ cargo run
   Compiling functions v0.1.0 (file:///projects/functions)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 1.21s
     Running `target/debug/functions`
The value of x is: 5
```

يحتوي تعريف `another_function` على parameter واحد باسم `x`. تم تحديد نوع `x` كـ `i32`. وعندما نمرر `5` إلى `another_function`، يضع macro `println!` القيمة `5` في المكان الذي كان يشغله زوج curly brackets المحتوي على `x` داخل format string.

  

في function signatures، يجب عليك التصريح بنوع كل parameter. يُعدّ هذا قرارًا مقصودًا في تصميم Rust؛ فإلزامك بكتابة type annotations في تعريفات functions يعني أن الـ compiler نادرًا ما يحتاج منك استخدامها في مواضع أخرى من الكود لكي يكتشف النوع الذي تقصده. كما يستطيع الـ compiler تقديم error messages أكثر فائدة عندما يعرف الأنواع التي تتوقعها function.

  

عند تعريف عدة parameters، افصل بين تصريحات parameters باستخدام commas، كما في هذا المثال:

  

اسم الملف: `src/main.rs`

  

Rust

```
fn main() {
    print_labeled_measurement(5, 'h');
}

fn print_labeled_measurement(value: i32, unit_label: char) {
    println!("The measurement is: {value}{unit_label}");
}
```

ينشئ هذا المثال function باسم `print_labeled_measurement` لها اثنان من parameters. الأول يُسمّى `value` وهو من نوع `i32`. والثاني يُسمّى `unit_label` وهو من نوع `char`. ثم تطبع function نصًا يحتوي على كل من `value` و`unit_label`.

  

لنُجرّب تشغيل هذا الكود. استبدل البرنامج الموجود حاليًا في ملف `src/main.rs` ضمن مشروع `functions` بالمثال السابق وشغّله باستخدام `cargo run`:

  

Plaintext

```
$ cargo run
   Compiling functions v0.1.0 (file:///projects/functions)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.31s
     Running `target/debug/functions`
The measurement is: 5h
```

ولأننا استدعينا function بالقيمة `5` لتكون قيمة `value` وبالحرف `'h'` ليكون قيمة `unit_label`، فإن مخرجات البرنامج تحتوي على هاتين القيمتين.

#لغة_rust

---

التالي: [[09 - Statements and Expressions]]
