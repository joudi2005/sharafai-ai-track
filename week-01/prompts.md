المهمة الأسبوعية 1 — هندسة الأوامر (Prompt Engineering)

الطالبة: جودي المشني
المسار: مسار الذكاء الصنعي — SharafAI
الإطار المعتمد: T-C-R-E-I (Task, Context, References, Evaluate, Iterate)
الأمر 1: إعادة هيكلة كود الرواتب إلى البرمجة كائنية التوجه (Lab — تمرين 1)
1. النسخة الضعيفة (Weak Prompt)
حوّل هالكود لـ OOP

emp_names = ["Ahmad", "Sarah", "Omar"]
emp_types = ["FullTime", "PartTime", "FullTime"]
emp_hours = [160, 80, 150]

def calc_salaries():
    for i in range(len(emp_names)):
        if emp_types[i] == "FullTime":
            print(emp_names[i], emp_hours[i] * 25 + 500)
        else:
            print(emp_names[i], emp_hours[i] * 20)

calc_salaries()

ملخص رد النموذج على النسخة الضعيفة: قام النموذج بوضع الدالة داخل صنف واحد عام Employee مع الإبقاء على جملة شرطية if/else لاختيار المعادلة حسب النوع، مما يجعل إضافة نوع موظف جديد تتطلب تعديل الكود القديم.
2. النسخة المحسّنة بإطار T-C-R-E-I (Engineered Prompt)
[Task & Role]: أنت مهندس جودة أكواد خبير في Python ومبادئ Clean Code. أعد هيكلة كود حساب الرواتب التالي ليصبح مبنياً على البرمجة كائنية التوجه (OOP) بالكامل.
[Context & Constraints]:
- طبّق مبدأ المسؤولية الواحدة (Single Responsibility Principle) ومبدأ الفتح/الإغلاق (Open/Closed Principle).
- استخدم صنفاً أساسياً مجرداً (Abstract Base Class عبر abc) يحتوي على دالة مجردة calculate_salary().
- طبّق الوراثة وتعدد الأشكال (Polymorphism) عبر FullTimeEmployee و PartTimeEmployee بحيث يمكن إضافة نوع موظف جديد مستقبلاً دون تعديل الكود القديم.
- حافظ على نفس النتائج الحسابية تماماً.
[References]: الكود الأصلي المرفق أعلاه.
[Format]: اعرض الكود أولاً، ثم جدول مقارنة مختصر (قبل / بعد).

ملخص الرد الجديد (بعد التحسين):
from abc import ABC, abstractmethod


class Employee(ABC):
    def __init__(self, name: str, hours: float) -> None:
        self.name = name
        self.hours = hours

    @abstractmethod
    def calculate_salary(self) -> float:
        pass


class FullTimeEmployee(Employee):
    def calculate_salary(self) -> float:
        return self.hours * 25 + 500


class PartTimeEmployee(Employee):
    def calculate_salary(self) -> float:
        return self.hours * 20


def print_salaries(employees: list[Employee]) -> None:
    for emp in employees:
        print(emp.name, emp.calculate_salary())


if __name__ == "__main__":
    employees: list[Employee] = [
        FullTimeEmployee("Ahmad", 160),
        PartTimeEmployee("Sarah", 80),
        FullTimeEmployee("Omar", 150),
    ]
    print_salaries(employees)


قبل التحسين
قوائم متوازية مرتبطة بالفهرس
شرط if/else مدمج داخل دالة الحساب
تعديل الكود القديم عند إضافة نوع موظف جديد

بعد التحسين
كائنات Employee وأصناف فرعية (FullTimeEmployee, PartTimeEmployee)
تعدد أشكال (Polymorphism) عبر الدالة المجردة calculate_salary()
توسعة آمنة بإنشاء صنف فرعي جديد فقط دون لمس الكود القديم


3. التقييم والتكرار (Evaluate & Iterate)
•	التقييم: الرد الأول لم يفرض Abstract Class أو قابلية التوسع دون تعديل الكود القديم.
•	التكرار: أضفت abc و @abstractmethod واشتراط عدم تعديل الكود القديم عند إضافة نوع جديد، وتحديد صيغة المخرج (الكود ثم جدول المقارنة).
4. لماذا صار الأمر أفضل؟
لأن تحديد البنية المعمارية والقيود الصريحة منع النموذج من تقديم حل ترقيعي سريع وأنتج كوداً نظيفاً قابلاً للصيانة والتوسع مع تطابق النتائج تماماً (Ahmad 4500.0, Sarah 1600.0, Omar 4250.0).
الأمر 2: تحسين استعلام SQL على جدول كبير (Lab — تمرين 2)
1. النسخة الضعيفة (Weak Prompt)
خلّي هالاستعلام أسرع.
SELECT *
FROM orders
WHERE YEAR(created_at) = 2025
  AND customer_id IN (SELECT id FROM customers WHERE city = 'Damascus')
ORDER BY total DESC;



ملخص رد النموذج على النسخة الضعيفة: أعطى اقتراحات عامة أو بدّل IN بـ JOIN أحياناً دون معالجة استخدام YEAR(created_at) الذي يمنع استخدام الفهرس أو SELECT * أو تقديم الفهارس اللازمة لجدول يضم نحو 5 ملايين سجل.
2. النسخة المحسّنة بإطار T-C-R-E-I (Engineered Prompt)
[Task & Role]: أنت مهندس قواعد بيانات (MySQL) خبير في تحسين الأداء والفهرسة. حسّن استعلام SQL البطيء التالي ليعمل بكفاءة عالية على جدول orders الذي يحتوي على نحو 5 ملايين سجل.
[Context & Constraints]:
- المشاكل الحالية: YEAR(created_at) يمنع استخدام الفهرس، و SELECT * يجلب أعمدة غير ضرورية، والاستعلام الفرعي IN.
- استبدل YEAR(created_at) = 2025 بمجال تاريخ صريح (>= و <).
- استخدم JOIN أو EXISTS وحدد الأعمدة المطلوبة بوضوح بدلاً من SELECT *.
- اقترح الفهارس المناسبة مع أوامر إنشائها.
[References]: الجداول customers(id, name, city) و orders(id, customer_id, total, created_at) والاستعلام الحالي أعلاه.
[Format]: الاستعلام المحسّن أولاً، ثم أوامر إنشاء الفهارس، ثم 3 نقاط تشرح سبب التحسن.

ملخص الرد الجديد (بعد التحسين):
SELECT
    o.id,
    o.customer_id,
    o.total,
    o.created_at
FROM orders AS o
INNER JOIN customers AS c
    ON c.id = o.customer_id
WHERE c.city = 'Damascus'
  AND o.created_at >= '2025-01-01 00:00:00'
  AND o.created_at <  '2026-01-01 00:00:00'
ORDER BY o.total DESC;

CREATE INDEX idx_customers_city_id ON customers (city, id);
CREATE INDEX idx_orders_customer_created_total ON orders (customer_id, created_at, total);



•	1. قابلية استخدام الفهرس: استخدام نطاق تاريخ صريح (>= و <) يجعل الشرط قابلاً للاستفادة من الفهرس (SARGable) بدلاً من تطبيق دالة YEAR() على كل صف.
•	2. تقليص نطاق البحث: الربط عبر INNER JOIN مع فهرسة (city, id) في جدول customers يقلل عدد السجلات المرشحة مبكراً.
•	3. تقليل البيانات المنقولة: تحديد الأعمدة المطلوبة بدل SELECT * يقلل حجم البيانات المقروءة والمنقولة من القرص والذاكرة.
3. التقييم والتكرار (Evaluate & Iterate)
•	التقييم: الصياغة الأولى لم توضح حجم البيانات أو بنية الجداول أو شكل المخرجات المطلوب.
•	التكرار: حددت حجم orders (~5 ملايين صف)، ومنعت YEAR() و SELECT *، وطلبت أوامر CREATE INDEX مع 3 نقاط تفسيرية.
4. لماذا صار الأمر أفضل؟
لأنه ربط بين مشكلة الأداء الفعلية في قواعد البيانات وبين شروط الفهرسة وبنية الاستعلام والمخرجات المطلوبة، مما جعل الحل عملياً وقابلاً للتطبيق مباشرة.
الأمر 3: تحليل وتلخيص أخطاء سجل الخادم إلى JSON (Lab — تمرين 5)
1. النسخة الضعيفة (Weak Prompt)
شو المشاكل بهاللوغ؟

ملخص رد النموذج على النسخة الضعيفة: سرد الملاحظات نصياً بشكل عام وخلط أحياناً بين WARN و ERROR أو قدّم عدداً غير مضبوط دون صيغة JSON قابلة للمعالجة البرمجية.
2. النسخة المحسّنة بإطار T-C-R-E-I (Engineered Prompt)
[Task & Role]: أنت مهندس موثوقية أنظمة (SRE) ومحلل سجلات (Logs). استخرج وحلّل الأخطاء من ملف السجل التالي لنظام يضم عدة خدمات (auth-service, payment-api, catalog-api, db-pool).
[Context & Constraints]:
- استخرج أسطر ERROR فقط (تجاهل INFO و WARN).
- جمّع الأخطاء حسب الخدمة (service) ونوع الخطأ (error_type) واحسب العدد (count) بدقة مطابقة للملف.
- رتّب المجموعات حسب الخطورة (severity) والتكرار (count)، وأضف فرضية مختصرة للسبب الجذري (root_cause_hypothesis) لكل مجموعة.
[References]: محتوى ملف ex5_server_2.log المرفق أدناه.
[Format]: أعد JSON صالحاً فقط بدون أي نص أو شرح قبله أو بعده.

2026-11-23 08:01:12 INFO  auth-service   User login success user_id=1042
2026-11-23 08:01:45 ERROR payment-api    Timeout while calling bank gateway (5000ms) order_id=88121
2026-11-23 08:02:03 WARN  auth-service   Password attempt failed user_id=2231
2026-11-23 08:02:10 ERROR payment-api    Timeout while calling bank gateway (5000ms) order_id=88125
2026-11-23 08:03:22 INFO  catalog-api    Cache refreshed items=1240
2026-11-23 08:04:01 ERROR db-pool        Too many connections (max=100)
2026-11-23 08:04:02 ERROR db-pool        Too many connections (max=100)
2026-11-23 08:04:40 WARN  catalog-api    Slow query 2300ms endpoint=/products
2026-11-23 08:05:15 ERROR auth-service   JWT signature invalid user_id=3310
2026-11-23 08:06:30 INFO  payment-api    Payment captured order_id=88130
2026-11-23 08:07:02 ERROR payment-api    Timeout while calling bank gateway (5000ms) order_id=88133
2026-11-23 08:07:45 ERROR db-pool        Too many connections (max=100)
2026-11-23 08:08:10 WARN  auth-service   Password attempt failed user_id=2231
2026-11-23 08:09:00 ERROR catalog-api    NullPointerException in ProductMapper line 88
2026-11-23 08:09:30 INFO  auth-service   User logout user_id=1042


ملخص الرد الجديد (بعد التحسين):
[
  {
    "service": "db-pool",
    "error_type": "Too many connections",
    "count": 3,
    "severity": "high",
    "root_cause_hypothesis": "استنزاف اتصالات قاعدة البيانات أو وصولها إلى الحد الأقصى (max=100) نتيجة عدم تحرير الاتصالات أو ارتفاع الضغط."
  },
  {
    "service": "payment-api",
    "error_type": "Gateway timeout",
    "count": 3,
    "severity": "high",
    "root_cause_hypothesis": "تأخر استجابة بوابة الدفع البنكية عن مهلة 5000ms أو وجود بطء في الشبكة الخارجية."
  },
  {
    "service": "auth-service",
    "error_type": "Invalid JWT signature",
    "count": 1,
    "severity": "medium",
    "root_cause_hypothesis": "إرسال رمز JWT غير صالح أو منتهي الصلاحية أو موقّع بمفتاح غير مطابق."
  },
  {
    "service": "catalog-api",
    "error_type": "NullPointerException",
    "count": 1,
    "severity": "medium",
    "root_cause_hypothesis": "تمرير قيمة null إلى ProductMapper في السطر 88 عند معالجة بيانات غير مكتملة."
  }
]


3. التقييم والتكرار (Evaluate & Iterate)
•	التقييم: الطلب الأول لم يحدد مستوى السجل المطلوب (ERROR فقط) ولا شكل الإخراج ولا ضرورة التحقق من الأعداد.
•	التكرار: فرضت تصفية ERROR فقط، وحسبت الأعداد يدوياً (إجمالي 8 أسطر ERROR: 3 لـ db-pool، 3 لـ payment-api، 1 لـ auth-service، 1 لـ catalog-api)، واشترطت JSON خالصاً.
4. لماذا صار الأمر أفضل؟
لأنه حوّل قراءة السجل من وصف إنشائي عام إلى مخرج JSON منظم يمكن قراءته برمجياً ويعتمد على أرقام دقيقة مدققة.
الأمر 4: كتابة كود قراءة حساس مسافة للمبتدئين في الروبوتيك (من المجال — مع مقارنة بين نموذجين)
1. النسخة الضعيفة (Weak Prompt)
اكتبلي كود حساس مسافة للروبوت.

ملخص رد النموذج على النسخة الضعيفة: أعطى كوداً عاماً دون توضيح نوع الحساس (مثل HC-SR04 أم حساس أشعة تحت الحمراء)، أو عتبة الأمان، أو شروح تناسب المبتدئين في الروبوتيك.
2. النسخة المحسّنة بإطار T-C-R-E-I (Engineered Prompt)
[Task & Role]: أنت مدرب روبوتيك عملي تشرح لطلاب مبتدئين (أعمار 12–16 سنة) في حصص التجميع والبرمجة الأساسية. اكتب كوداً مبسطاً لقراءة حساس مسافة فوق صوتي HC-SR04 وتنبيه الروبوت عند اقتراب عائق.
[Context & Constraints]:
- الكود مخصص لبيئة تعليمية عملية على لوحة تحكم شبيهة بـ Arduino/MicroPython.
- اجعل الكود واضحاً ومقسماً بخطوات مفهومة للمبتدئين، مع تعليقات عربية مبسطة تشرح ماذا يفعل كل جزء.
- أضف تنبيهاً عملياً لتجنب الأخطاء الشائعة لدى المبتدئين (مثل تبديل أقطاب Trig و Echo أو انخفاض جهد التغذية).
[References]: أقطاب الحساس: TRIG_PIN = 5 و ECHO_PIN = 18، ومسافة التحذير الافتراضية 20 سم.
[Format]: الكود أولاً، يليه 3 نقاط إرشادية للمبتدئين أثناء التركيب والاختبار.

ملخص الرد الجديد (بعد التحسين): قدّم الكود بوضوح مع تعريف TRIG_PIN و ECHO_PIN وحساب المسافة بالسنتيمتر والتحقق من وجود عائق ضمن مسافة أقل من 20 سم، متبوعاً بثلاث نقاط عملية للمبتدئين حول تثبيت الأسلاك وفحص التغذية واختبار المسافة تدريجياً.
3. مقارنة بين نموذجين على هذا الأمر المحسّن

المعيار
ملاءمة الجمهور المبتدئ
الالتزام بالقيود والتنسيق
الوضوح العملي

النموذج الأول (ChatGPT / GPT-4o)
شرح مبسط ومباشر مع تعليقات واضحة داخل الكود.
التزم بالأقطاب والعتبة والترتيب المطلوب بدقة.
سهل التطبيق فوراً في حصة تدريبية عملية
.
النموذج الثاني (Claude 3.5 Sonnet)
شرح تربوي متدرج جداً مع توضيح منطق قياس الزمن وحساب المسافة.
التزم بالأقطاب والعتبة وأضاف ملاحظة مفيدة حول القراءات الخاطئة عند الزوايا الحادة.
ممتاز كشرح إضافي للطلاب لفهم آلية عمل الحساس

4. التقييم والتكرار ولماذا صار الأمر أفضل؟
تحديد الفئة المستهدفة ونوع الحساس والأقطاب والعتبة منع الغموض وحوّل الطلب من فكرة غامضة إلى مادة تعليمية عملية واضحة وسهلة التطبيق للطلاب دون الحاجة لإعادة صياغة السؤال.
الأمر 5: صياغة ملخص تنفيذي لشرح مخرجات نموذج ذكاء صنعي (من المجال)
1. النسخة الضعيفة (Weak Prompt)
لخصلي نتيجة الموديل.

ملخص رد النموذج على النسخة الضعيفة: قدّم تلخيصاً عاماً جداً يفتقر إلى إبراز العوامل الأكثر تأثيراً، أو حدود الثقة، أو التوصيات العملية للخطوة التالية.
2. النسخة المحسّنة بإطار T-C-R-E-I (Engineered Prompt)
[Task & Role]: أنت باحث ومطور أنظمة ذكاء صنعي تعدّ تقريراً فنياً مختصراً لفريق عمل هندسي. لخّص مخرجات تصنيف وتفسير نموذج تعلم آلي بشكل واضح وموضوعي.
[Context & Constraints]:
- ركّز على: (1) أبرز العوامل المؤثرة في القرار، (2) حدود الثقة واحتمالات الخطأ أو التحيز، (3) الخطوة العملية التالية للتحقق.
- لا تبالغ في الثقة بالنتائج ولا تختلق قيماً غير مذكورة في المدخلات.
[References]: نموذج تصنيف ثنائي يحقق دقة جيدة على بيانات التحقق، وتظهر فيه أعلى أهمية للميزات المرتبطة بالبنية الوظيفية وتكرار النمط، مع ضرورة المراجعة البشرية للحالات الحدية.
[Format]: ملخص تنفيذي من 4 أسطر كحد أقصى يليه قائمة من 3 نقاط للتحقق.

ملخص الرد الجديد (بعد التحسين): صاغ ملخصاً تنفيذياً مركزاً يوضح أهمية العوامل المؤثرة في التنبؤ مع التنبيه إلى ضرورة عدم اعتبار التفسير إثباتاً سببياً قاطعاً وحده، وأرفق 3 نقاط واضحة للتحقق والمراجعة قبل الاعتماد.
3. التقييم والتكرار ولماذا صار الأمر أفضل؟
إضافة المرجع وقيود الموضوعية ومنع اختلاق الأرقام وتحديد طول الملخص ونقاط التحقق ضمنت تلخيصاً دقيقاً ومهنياً يبرز القوة والحدود معاً ويوجه الفريق نحو التحقق السليم.
.






