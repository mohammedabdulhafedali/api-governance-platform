# التصميم المستهدف — مقترح G2
- Platform Shell مستقل في النشر؛ واجهات حسب المسارات مع حزم تصميم وترجمة مثبتة الإصدار. بوابة المستهلك الخارجي في نطاق ثقة منفصل. لا تشارك رموز وصول قابلة لإعادة الاستخدام بين واجهات غير موثوقة.
- Gateway للتوجيه فقط، والتحقق الفعلي داخل كل خدمة. الخدمات الخلفية الثماني في SERVICE_CATALOG.csv؛ الملكية المقترحة ليست مخطط ترحيل معتمداً. يحتفظ مجال الحوكمة بتماسك Workflow/Versions/Changes/ACL، وتبقى علاقات RevisionFiles وChangeRequestFiles مملوكة للحوكمة؛ معرّف FileObject خارجي وليس FK عابر للخدمات.
- حافظ على تقنيات .NET وReact وPostgreSQL الحالية أولاً؛ لا تدخل لغة جديدة بلا مبرر. ملفات تصميم محايدة CSS/JSON وحزمة React قابلة للإصدار.
- لكل خدمة build/run/test/deploy/version/rollback مستقل؛ حساب DB مستقل، ولا وصول لجداول الآخر. قد يكون الخادم مشتركاً في التطوير فقط؛ العزل الفيزيائي والشبكي موضوع قرار IT.
- أحداث مقترحة: FileScanCompleted، RevisionApproved، PublicationCreated/Withdrawn، UserPermissionsChanged. هذه أسماء عقود مقترحة لا نقاط فعلية؛ عقد متوافق مع OpenAPI/AsyncAPI قبل الفصل. Outbox في معاملة المصدر + Inbox dedup، retry محدود وDLQ ومصالحة.
- تدفق حساس: الحوكمة تطلب رفعاً مرتبطاً بمسودة وصلاحية → الملفات تخزن في الحجر وتفحص → نتيجة موثقة مع معرف وبصمة → الحوكمة تتحقق من الأهلية والاكتمال → اعتماد داخل معاملة الحوكمة → النشر يتحقق من حالة الاعتماد والأهلية الحالية ويثبت المراجع → تنزيل بإذن المورد والجمهور وحالة الفحص. لا تعتمد على نسخة متأخرة من الصلاحيات في قرار حساس. حدد آلية منع race بين الإبطال والنشر قبل الفصل.
- تعطل البحث/الإشعارات: لا يوقف الاعتماد. تعطل الهوية/فحص/قرار اعتماد لازم: fail closed. التدقيق: أحداث محلية دائمة قبل تأكيد العملية الحساسة، وتجميع مؤجل؛ إذا تعذرت الكتابة المطلوبة فلا تسجل نجاحاً صامتاً.
- نقاط الفشل المشتركة: Gateway، الهوية، مضيف DB، broker، storage؛ لا ادعاء HA دون اختبار. لا تثق بالحاوية أو الشبكة الداخلية وحدها. افصل secrets/service identity/network policies وحسابات التخزين؛ اختبر lateral movement في بيئة معزولة.

```mermaid
flowchart TD
  U[Internal users] --> S[Platform shell]
  E[External consumer] --> P[Consumer portal]
  S --> G[Gateway]
  P --> G
  G --> I[Identity]
  G --> M[Master data]
  G --> A[API governance]
  G --> F[File management]
  G --> B[Publishing]
  G --> Q[Search reporting]
  A --> F
  B --> A
  B --> F
  A --> EV[Event transport]
  F --> EV
  B --> EV
  EV --> N[Notifications]
  EV --> AU[Audit]
  EV --> Q
```
