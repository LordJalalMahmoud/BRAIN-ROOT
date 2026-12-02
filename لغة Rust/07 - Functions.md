تُعدّ Functions شائعة جدًا في كود Rust. لقد رأيت بالفعل واحدة من أهم functions في اللغة وهي `main` التي تمثل نقطة الدخول للعديد من البرامج. كما رأيت الكلمة المفتاحية `fn` التي تتيح لك تعريف functions جديدة.

  

يعتمد كود Rust أسلوب snake case كنمط متعارف عليه لتسمية functions وvariables، حيث تكون جميع الأحرف صغيرة ويفصل underscore بين الكلمات. فيما يلي برنامج يحتوي على مثال لتعريف function:

  

اسم الملف: `src/main.rs`

  

Rust

```
fn main() {
    println!("Hello, world!");

    another_function();
}

fn another_function() {
    println!("Another function.");
}
```

نُعرّف function في Rust بكتابة `fn` متبوعة باسم function ومجموعة من parentheses. وتُخبر curly brackets الـ compiler بمكان بداية جسم function ونهايته.

  

يمكننا استدعاء أي function قمنا بتعريفها عبر كتابة اسمها متبوعًا بمجموعة من parentheses. وبما أن `another_function` مُعرّفة في البرنامج، يمكن استدعاؤها من داخل `main`. لاحظ أننا عرّفنا `another_function` بعد `main` في الكود المصدري، وكان بإمكاننا تعريفها قبلها أيضًا. لا تهتم Rust بالمكان الذي تُعرّف فيه functions، بل تهتم فقط بأن تكون مُعرّفة في مكان ما ضمن scope يمكن للمستدعي رؤيته.

  

لنبدأ مشروعًا ثنائيًا جديدًا باسم `functions` لاستكشاف functions بشكل أعمق. ضع مثال `another_function` في `src/main.rs` وشغّله، وستظهر لك المخرجات التالية:

  

Plaintext

```
$ cargo run
   Compiling functions v0.1.0 (file:///projects/functions)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.28s
     Running `target/debug/functions`
Hello, world!
Another function.
```

تُنفَّذ الأسطر بالترتيب الذي تظهر به داخل `main`؛ إذ تُطبع أولًا رسالة `"Hello, world!"`، ثم يتم استدعاء `another_function` وتُطبع رسالتها.

#لغة_rust

---

التالي: [[08 - Parameters]]
