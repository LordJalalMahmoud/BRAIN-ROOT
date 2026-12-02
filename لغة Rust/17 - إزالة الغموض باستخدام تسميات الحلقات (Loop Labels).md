### إزالة الغموض باستخدام تسميات الحلقات (Loop Labels)

إذا كانت لديك حلقات (loops) داخل حلقات أخرى، فإن الكلمتين المفتاحيتين (keywords) `break` و `continue` تنطبقان على الحلقة الأعمق (innermost loop) في تلك النقطة. يمكنك اختيارياً تحديد تسمية حلقة (loop label) على حلقة معينة لتتمكن بعد ذلك من استخدامها مع `break` أو `continue` لتحديد أن تلك الكلمات المفتاحية (keywords) تنطبق على الحلقة المُسمّاة (labeled loop) بدلاً من الحلقة الأعمق (innermost loop). يجب أن تبدأ تسميات الحلقات (loop labels) بعلامة اقتباس مفردة (single quote). إليك مثالاً يحتوي على حلقتين متداخلتين (nested loops):

```rust
fn main() {
    let mut count = 0;
    'counting_up: loop {
        println!("count = {count}");
        let mut remaining = 10;

        loop {
            println!("remaining = {remaining}");
            if remaining == 9 {
                break;
            }
            if count == 2 {
                break 'counting_up;
            }
            remaining -= 1;
        }

        count += 1;
    }
    println!("End count = {count}");
}
```

تحمل الحلقة الخارجية (outer loop) التسمية (label) `'counting_up`، وستقوم بالعد تصاعدياً من 0 إلى 2. أما الحلقة الداخلية (inner loop) التي لا تحمل تسمية (label)، فتقوم بالعد تنازلياً من 10 إلى 9. عبارة `break` الأولى التي لا تحدد تسمية (label) ستخرج من الحلقة الداخلية (inner loop) فقط. أما العبارة (statement) `break 'counting_up;` فستخرج من الحلقة الخارجية (outer loop). تطبع هذه الشيفرة البرمجية (code) ما يلي:

```text
$ cargo run
   Compiling loops v0.1.0 (file:///projects/loops)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.58s
     Running `target/debug/loops`
count = 0
remaining = 10
remaining = 9
count = 1
remaining = 10
remaining = 9
count = 2
remaining = 10
End count = 2
```

#لغة_rust

---

التالي: [[18 - تبسيط الحلقات الشرطية (Conditional Loops) باستخدام while]]
