# المهمة الحالية — معالجة تعارض إصدار الحزمة والتحقق من EF — 2026-12-14

## الحالة الحية المؤكدة
- مستودع الكود: `Zayra-Platform/zayra-backend`.
- الفرع: `feat/company-complaint-management`.
- آخر commit محلي وعلى origin بعد السحب: `c0a2268`.
- تم السحب بنجاح باستخدام Fast-forward، دون تعارضات.
- تم الحفاظ على تعديل `Zayra.Api/appsettings.json` المحلي؛ JSON صالح، ولا يجب stage/commit/push لهذا الملف أو كشف أي قيمة سرية.
- نجح `dotnet build .\\Zayra.slnx --no-restore` لجميع المشاريع الخمسة.

## المشكلة الحالية
أمر `dotnet ef migrations list` يفشل أثناء build بسبب NU1506:
- `Directory.Packages.props` يحتوي تسجيلين لـ `Microsoft.Bcl.Cryptography`: `11.0.1` و`10.0.16`.
- `11.0.1` جاء من commit `efa56e0` على main لحل مشكلات migrations.
- `10.0.16` جاء من commit `fcba83c` لمعالجة NU1010 سابقًا.
- لم يُنفذ بعد حذف أي من التسجيلين؛ الإصلاح ما زال معلقًا.
- لم يتم تنفيذ database update.

## الخطوة التالية
1. حدد إصدار الحزمة الصحيح من سياق الحزم المستهلكة وسجل Git، ثم أزل التسجيل المكرر فقط من `Directory.Packages.props`.
2. افحص `git diff --check` وdiff الملف.
3. أعد تشغيل `dotnet ef migrations list --project .\\Zayra.Infrastructure\\Zayra.Infrastructure.csproj --startup-project .\\Zayra.Api\\Zayra.Api.csproj --verbose`.
4. إذا نجح، راجع migrations المعروضة قبل أي تحديث لقاعدة البيانات.
5. أعد بناء الحل كاملًا.

## ما لم يتم تأكيده
- لا يوجد تأكيد بعد لإصلاح NU1506.
- لم يتم التحقق من migrations list بنجاح بعد السحب.
- لم يتم تنفيذ database update أو اختبار قاعدة البيانات بعد التحديثات.

## احتياطات ثابتة
- لا تلمس أو ترفع `Zayra.Api/appsettings.json`؛ يحتوي تعديلًا محليًا.
- لا تنفذ reset أو clean أو rebase.
- لا تسجل اختبارات أو migrations مطبقة قبل ظهور النتائج الفعلية.

---

# المهمة الحالية — اختبار ميزة ردود الشكاوى والمرفقات — 2026-12-13

## آخر حالة مؤكدة
- الكود في `Zayra-Platform/zayra-backend`، الفرع `feat/company-complaint-management`.
- تم commit وpush بنجاح: `39bebd2` — `feat(complaints): add complaint responses and attachments`.
- الفرع متزامن مع origin وفق `git status -sb`.
- تعديل محلي وحيد متبقٍ: `Zayra.Api/appsettings.json`؛ يجب الحفاظ عليه وعدم stage/restore/commit له.
- نجح `dotnet build .\\Zayra.Api\\Zayra.Api.csproj --no-restore` لجميع المشاريع الخمسة.
- `git diff --check` نظيف قبل commit.

## ما تم تسليمه
- Domain: إضافة الرد إلى Complaint aggregate ومنع الرد على الشكاوى المغلقة.
- Passenger: command/handler يتحقق من أن المستخدم الحالي هو صاحب الشكوى، ويتحقق من مرفقاته.
- Company: command/handler يتحقق من عضوية الموظف، والشركة الحالية، وحالة العضوية، وملكية الشركة للشكوى، والمرفقات.
- API: endpoint منفصل لإرسال رد الراكب وآخر لموظف الشركة.
- Storage: signed upload URL مخصص لمرفقات الشكاوى، والتحقق من مفاتيح المرفقات وملكية مسار المستخدم.
- Company complaint read: إرجاع الردود ومرفقاتها بروابط قراءة موقعة.
- لم يتم تعديل endpoint الرفع العام القديم.

## الخطوة التالية الدقيقة
1. شغّل API واختبر رفع مرفق شكوى باستخدام مستخدم مصرح.
2. اختبر رد الراكب على شكواه، ورفضه على شكوى لا يملكها.
3. اختبر رد موظف نشط تابع للشركة المالكة، ورفض مستخدم من شركة أخرى أو عضوية غير نشطة/محذوفة.
4. اختبر رفض المرفقات التي لا تقع تحت مسار المستخدم الحالي أو التي لا توجد في Storage.
5. اختبر منع الرد بعد Resolved وRejected.
6. اختبر قراءة الشكاوى والردود، وحالات صفر/عدة ردود، وصحة signed read URLs وعزل الشركات.
7. راجع قيود حجم وعدد المرفقات وMIME/content type.

## غير مؤكد حتى الآن
- لا توجد نتائج اختبار وظيفي أو تكاملي مؤكدة.
- لم يتم التحقق عمليًا من Supabase `Info` أو signed URLs.
- لا توجد migration جديدة مؤكدة لهذه الميزة.

## احتياطات
- لا تلمس `Zayra.Api/appsettings.json`؛ التعديل المحلي ما زال موجودًا وغير ملتزم به.
- مستودع GitHub `saulgoodmann699-eng/zayra` مخصص للتوثيق فقط، وليس مستودع الكود.
- لا تسجل أي اختبار ناجح قبل الحصول على مخرجاته الفعلية.

---

## المهمة الحالية — اختبار قراءة ردود الشكاوى — 2026-12-13

### آخر إنجاز مؤكد
- تم تنفيذ قراءة ردود الشكاوى ضمن `GetCompanyComplaintsQueryHandler`: الاستعلام يجلب الردود للشكاوى الظاهرة في الصفحة الحالية فقط، مع عزل حسب `ITenantContext.CompanyId`.
- أضيف `Responses` إلى `GetCompanyComplaintResponse` وDTO للرد يتضمن `ComplaintId` وبيانات المرسل والرسالة والمرفقات والتاريخ.
- يتم تحويل مرفقات الشكوى والردود من storage keys إلى signed read URLs عبر `IStorageService`.
- أكد المستخدم نجاح بناء Application، ثم نجاح بناء API كاملًا:
  `dotnet build .\\Zayra.Api\\Zayra.Api.csproj --no-restore`.
- المشاريع الخمسة نجحت في البناء: SharedKernal وDomain وApplication وInfrastructure وApi.

### الخطوة التالية الدقيقة
1. شغّل API محليًا واختبر endpoint قائمة شكاوى الشركة بمستخدم شركة موثّق.
2. اختبر حالة شكوى بلا رد، وحالة بها عدة ردود، ومرفقات على الشكوى والردود.
3. تحقق من أن Dapper يقرأ `SenderType` كـ enum و`AttachmentUris` من PostgreSQL `text[]` دون أخطاء.
4. افتح signed read URLs وتحقق من صلاحيتها، ثم اختبر أن شركة أخرى لا تستطيع قراءة هذه الشكاوى.
5. بعد ذلك اختبر endpoints إرسال الرد للراكب وموظف الشركة، بما في ذلك منع الرد بعد Resolved/Rejected والتحقق من ملكية المرفقات.

### ما لم يتم تأكيده
- لا توجد حتى الآن نتيجة اختبار وظيفي أو تكاملي مؤكدة لهذه القراءة أو signed URLs.
- لم يتم تأكيد اختبار Supabase `Info` عمليًا.
- لا تسجل الاختبار ناجحًا إلا بعد ظهور النتيجة الفعلية.

### احتياطات
- مستودع GitHub هذا للتوثيق، وليس مستودع الكود المحلي.
- لا تلمس `Zayra.Api/appsettings.json`؛ يوجد تعديل محلي غير ملتزم به بحسب آخر حالة معروفة.
- تحقق من Git status والفرع قبل أي تغيير محلي.

---



## آخر تقدم مؤكد — تنفيذ Company Reply — 2026-12-13

### المنجز
- تم إصلاح PassengerReply handler ليمنع الرد على الشكاوى المغلقة ويتحقق من كل attachment key عبر StorageService قبل الحفظ؛ يستخرج هوية الراكب من IUserContext ويتحقق من ملكية الشكوى.
- نجح بناء Application بعد تعديل PassengerReply handler.
- أضيف CompanyReplyToComplaintCommand بحقول ComplaintId وMessage وAttachmentUris.
- أضيف CompanyReplyToComplaintCommandHandler للتحقق من عضوية المستخدم الحالية (نفس الشركة، Active، وغير محذوف)، وملكية الشركة للشكوى، وعدم إغلاقها، والتحقق من كل مرفق باستخدام UserId الحالي قبل حفظ الرد كـ CompanyUser.
- نجح بناء Application بعد إضافة CompanyReply handler:
  `dotnet build .\\Zayra.Application\\Zayra.Application.csproj --no-restore`.

### التالي
1. مراجعة endpoints الحالية الخاصة بـ SubmitComplaint وعمليات الشركة، ثم إضافة endpoint منفصل لرد الراكب وآخر لرد الشركة مع authorization المناسب.
2. بناء API والتحقق من تسجيل handlers والـ routing والـ authorization.
3. تجهيز قراءة الردود وتحويل attachment keys إلى signed read URLs عند العرض.
4. اختبار Supabase Info فعليًا للملفات الموجودة والمفقودة، واختبار ملكية الشكوى وعضوية الشركة والحالات المغلقة والمرفقات غير الصالحة.
5. مراجعة قيود حجم وعدد المرفقات ونوع المحتوى.

### حدود التحقق
- لم يتم حتى الآن بناء API بعد إضافة معالجي الردود.
- لم يتم تأكيد اختبارات تكامل أو migration جديدة لهذه المرحلة.
- حافظ على التعديل المحلي في `Zayra.Api/appsettings.json` ولا تلمسه أو تضفه إلى commit.
# المهمة الحالية — ZAYRA Backend

## نقطة الاستئناف

متابعة تصميم وتنفيذ ردود الشكوى والمحادثة والمرفقات. تم جمع معلومات إضافية عن هوية المستخدم وعزل الشركة؛ لم يبدأ تنفيذ ميزة الردود بعد.

## مستودع الكود

- الاسم المعروف: `zayra-backend`.
- الفرع المعروف آخر مرة: `feat/company-complaint-management`.
- يجب التحقق من الفرع وحالة العمل قبل أي تعديل.

## احتياطات قبل البدء

- افحص `git status --short --branch`.
- لا تعدّل `Zayra.Api/appsettings.json`؛ كان يحتوي على تغيير محلي غير ملتزم به في آخر فحص معروف.
- اقرأ ملفات التنفيذ الحالية قبل اعتماد أي ملاحظة قديمة.
- لا تستخدم أوامر reset أو checkout أو clean على نحو قد يفقد تعديلات المستخدم.
- لا تنفّذ تغييرات كود عبر مستودع GitHub الخاص بالتوثيق؛ مستودع الكود المحلي هو مكان التنفيذ.

## المنجز المعروف

- وظائف إدارة شكاوى الشركة: القائمة مع pagination وعزل الشركة، الإسناد، بدء المراجعة، الحل، والرفض.
- أضيفت صلاحيات `complaints.read` و`complaints.update`.
- ذُكر نجاح بناء API باستخدام:
  `dotnet build .\Zayra.Api\Zayra.Api.csproj --no-restore`
- البناء لا يغني عن اختبارات API والتكامل.

## نتائج المراجعة الأخيرة لردود الشكاوى (2026-12-13)

- `IUserContext`: يوفّر `UserId` و`UserRole`.
- `ITenantContext`: يوفّر `CompanyId`.
- إنشاء الشكوى يستخرج الراكب بواسطة `IPassengerRepository.GetByUserIdAsync(UserId)` ويتحقق من ملكية الحجز.
- إسناد الشكوى يتحقق من عضوية الشركة عبر `ICompanyMembershipRepository.GetByIdAsync` ويتأكد من تطابق الشركة وأن العضوية نشطة وغير محذوفة.
- عمليات الشركة الحالية تتحقق من أن `Complaint.CompanyId == ITenantContext.CompanyId`.
- `IComplaintRepository` حاليًا يوفّر `GetByIdAsync` و`Add`.
- `Complaint` لديه مجموعة ردود داخلية وواجهة قراءة `Responses`.
- `ComplaintResponse.Create` يستقبل `DateTime`، بينما وقت النظام في تدفق الشكاوى هو `DateTimeOffset`؛ يلزم توحيد النوع بعد مراجعة الاستخدامات.
- لا يوجد حتى الآن تأكيد نهائي لتصميم صلاحيات الردود أو عقد تخزين المرفقات.
- لم يتم تعديل أي ملف كود في هذه المرحلة، ولم يُجرَ build أو test جديد.

## الخطوة التالية

1. التحقق من Git والفرع والحالة الحالية محليًا، مع حماية تعديل `appsettings.json`.
2. فحص واجهات `IPassengerRepository` و`ICompanyMembershipRepository` والـ entities المرتبطة، ومقارنة handlers مشابهة للتحقق من هوية المستخدم.
3. فحص صلاحيات endpoints الخاصة بالمسافرين والشركات، وتحديد سياسة الرد لكل طرف.
4. مراجعة رفع المرفقات وتخزين file keys وروابط القراءة الموقعة، ثم اعتماد عقد request/response.
5. تنفيذ domain method لإضافة الرد وcommand/handler/endpoints والـ EF configuration أو migration حسب الحاجة.
6. البناء والاختبار والتحقق من ملكية الشكوى وعزل الشركات والصلاحيات وحالات الإغلاق.
7. تحديث ملفات التوثيق بعد كل مرحلة ذات معنى.

## الحالة

- آخر تحديث: 2026-12-13.
- التنفيذ: لم يبدأ؛ ما زلنا في مرحلة تثبيت التصميم وفحص الواجهات والسياسات.


## استكمال نتائج فحص الهوية والـ Domain — 2026-12-13

- Passenger مرتبط بـ UserId اختياري، ويُستخرج الراكب الحالي عبر IPassengerRepository.GetByUserIdAsync(UserId) كما في handler إنشاء الشكوى.
- CompanyMembership يعرّف العضوية بواسطة UserId كمفتاح أساسي في EF، ويحتوي CompanyId وStatus وIsDeleted.
- ICompanyMembershipRepository.GetByIdAsync(UserId) هو نمط جلب عضوية المستخدم الحالي المستخدم في هذا التصميم، مع فحص الشركة والحالة والحذف.
- UserRole يحتوي Passenger وCompanyMember.
- Complaint يحتوي مجموعة الردود، لكن لا توجد method إضافة رد ضمن المقتطف الذي تمت مراجعته.
- ComplaintResponse.Create لديه عدم تطابق DateTime مقابل DateTimeOffset ويجب توحيده قبل البناء.
- CompanyMembershipConfiguration يربط Complaint.AssignedCompanyUserId بـ CompanyMembership؛ لا تستنتج من ذلك وحده أن الرد محصور بالموظف المعيّن.

### قرارات يجب حسمها قبل التنفيذ

1. هل يستطيع أي موظف نشط في الشركة الرد، أم الموظف المعيّن فقط؟
2. هل يسمح بالرد بعد Resolved أو Rejected؟ المقترح منع الرد بعد إغلاق الشكوى.
3. هل تقبل المرفقات storage keys فقط أم URLs؟ المقترح تخزين keys وإنشاء signed read URLs عند العرض.
4. ما هي سياسة endpoint والصلاحيات لكل طرف؟ لا تفترض أن ComplaintsUpdate هو الإذن النهائي للرد دون مراجعة permissions.

لم يبدأ تنفيذ الميزة بعد. لا يوجد build أو test جديد في هذه المرحلة.


## تحديث التنفيذ — 2026-12-13

### المنجز والمؤكد
- تمت إضافة `IStorageService.GenerateComplaintAttachmentSignedUrl` وتنفيذها في StorageService، مع السماح بالامتدادات JPG/JPEG/PNG/WEBP/PDF وإنشاء مفاتيح تخزين تحت `Complaints/{userId}/`.
- تمت إضافة command/handler لإنشاء رابط رفع مخصص لمرفقات الشكاوى، مع أخذ UserId من IUserContext.
- تمت إضافة endpoint منفصل للراكب وآخر لموظف الشركة لإنشاء رابط رفع مرفق الشكوى، مع صلاحيات كل مسار.
- لم يتم تعديل endpoint الرفع العام القديم.
- نجح بناء Infrastructure وApplication وAPI بعد إضافة مسارات رفع مرفقات الشكاوى.
- تم توحيد ComplaintResponse.Create لاستخدام DateTimeOffset.
- تمت إضافة Complaint.AddResponse للتحقق من حالة الشكوى ونص الرد ثم إضافة الرد إلى aggregate.
- نجح `dotnet build .\\Zayra.Domain\\Zayra.Domain.csproj --no-restore`.

### ما لم يُنفذ/يُتحقق منه بعد
- إعداد EF لحفظ `AttachmentUris : List<string>` غير واضح من ComplaintResponseConfiguration؛ افحص mapping للقوائم المشابهة.
- لم تنفذ بعد commands/handlers لإرسال رد الراكب وموظف الشركة.
- لم تنفذ بعد endpoints لإرسال الردود.
- لم يتم تأكيد migration أو اختبارات التكامل.
- لم يتم التحقق بعد من أن مفاتيح المرفقات المقدمة في الرد تخص المستخدم الحالي أو من وجود الملفات فعليًا في storage.

### الخطوة التالية الدقيقة
افحص إعدادات EF في المشروع التي تستخدم `List<string>` أو JSON conversion، وأرسل النتائج لتحديد mapping الصحيح لـ AttachmentUris قبل بناء handlers.


## آخر تقدم مؤكد — 2026-12-13

### ما تم تنفيذه وبناؤه
- Domain: `ComplaintResponse.Create` يستخدم `DateTimeOffset`، و`Complaint.AddResponse` يضيف الرد إلى aggregate ويرفض الرد على الشكوى المغلقة.
- Passenger: أُنشئ `PassengerReplyToComplaintCommand` بحقول ComplaintId وMessage وAttachmentUris، ويطبق `ICommand<Guid>`.
- Passenger: أُنشئ `PassengerReplyToComplaintCommandHandler`؛ يستخرج الراكب من IUserContext.UserId، ويتحقق من ملكية الشكوى، ويضيف الرد كـ SenderType.Passenger، ويحفظ عبر UnitOfWork.
- EF: فحص المخرجات أظهر أن القوائم الحالية AttachmentUris تُخزّن في PostgreSQL كـ text[] / PrimitiveCollection، ولا يوجد mapping صريح في ComplaintConfiguration أو ComplaintResponseConfiguration.

### نتائج البناء المؤكدة
- نجح `dotnet build .\\Zayra.Domain\\Zayra.Domain.csproj --no-restore`.
- نجح `dotnet build .\\Zayra.Application\\Zayra.Application.csproj --no-restore` بعد إصلاح Command كان ملفه المحلي class فارغًا.

### ما لم يكتمل
- التحقق من attachment keys وربطها بمسار UserId الحالي غير منفذ بعد.
- لم يُنفذ رد موظف الشركة.
- لم تُنفذ endpoints لإرسال الردود.
- لم يتم بناء API بعد هذه التغييرات، ولم تُشغّل اختبارات، ولم تُنشأ migration جديدة.

### الخطوة التالية
افحص `IStorageService` وآليات فحص/قراءة الملفات المتاحة، ثم صمم تحقق attachment keys بأمان قبل قبولها. بعدها نفّذ CompanyReplyToComplaint، ثم endpoints واختبارات المسارين.

ملاحظة: حافظ على التعديل المحلي السابق في `Zayra.Api/appsettings.json` ولا تلمسه. تحقق من Git status والفرع قبل أي عمل محلي لاحق.


## آخر تقدم مؤكد — تحقق مرفقات الشكاوى — 2026-12-13

### المنجز
- أضيف إلى `IStorageService` عقد `ValidateComplaintAttachmentAsync`.
- نفذ `StorageService` التحقق من ملكية المسار تحت `Complaints/{UserId}/`، وامتداد الملف، ووجوده عبر Supabase `Info`، ومطابقة `FileObjectV2.Name`.
- أكد المستخدم نجاح بناء Infrastructure باستخدام `dotnet build .\\Zayra.Infrastructure\\Zayra.Infrastructure.csproj --no-restore`؛ ونجحت المشاريع التابعة في نفس البناء.

### ما لم يكتمل
- لم يتم ربط التحقق بمسار رد الراكب أو رد الشركة بعد.
- لم يتم التحقق عمليًا من سلوك `Info` واسم الملف المعاد.
- لم ينفذ رد موظف الشركة أو endpoints إرسال الردود.
- لم يتم بناء API أو تشغيل اختبارات تكامل.

### الخطوة التالية
اربط `ValidateComplaintAttachmentAsync` داخل `PassengerReplyToComplaintCommandHandler` قبل استدعاء `Complaint.AddResponse`، وأعد نتيجة الفشل بنفس نمط Result المعتمد في المشروع. افحص نمط تمرير الأخطاء في handlers الحالية بدل افتراض أسماء خصائص Result. حافظ على تعديل `Zayra.Api/appsettings.json` المحلي دون لمس.


## آخر تقدم مؤكد — ربط التحقق من مرفقات رد الراكب — 2026-12-13

- تم إصلاح شرط الشكوى المغلقة في `PassengerReplyToComplaintCommandHandler`؛ يعيد الآن `ComplaintErrors.AlreadyClosed` عند Resolved أو Rejected.
- تم حقن `IStorageService` والتحقق من كل AttachmentUri باستخدام UserId المستخرج من `IUserContext` قبل إضافة الرد.
- عند فشل التحقق يعيد handler الخطأ الأصلي عبر `Result.Failure<Guid>(validationResult.Error)`.
- لا يحفظ الرد إلا بعد اجتياز جميع المرفقات التحقق.
- أكد المستخدم نجاح `dotnet build .\\Zayra.Application\\Zayra.Application.csproj --no-restore`؛ نجحت SharedKernal وDomain وApplication.
- التالي: تنفيذ CompanyReply handler، ثم endpoints، ثم قراءة الردود بروابط signed read URL، واختبارات API/التكامل. لم يتم تأكيد بناء API أو اختبار Supabase الفعلي حتى الآن.
- حافظ على التعديل المحلي في `Zayra.Api/appsettings.json` دون لمس.


## آخر حالة مؤكدة — endpoints إرسال ردود الشكاوى — 2026-12-13

- أضيف endpoint للراكب: `POST passengers/complaints/{complaintId}/responses`.
- أضيف endpoint لموظف الشركة: `POST transport-companies/complaints/{complaintId}/responses`.
- endpoint الراكب محمي بـ `BelongsToPassengers().RequirePassengerPermission()`، وendpoint الشركة بـ `BelongsToCompanies()` و`CompnayPermissions.Complaints.ComplaintsUpdate`.
- أكد المستخدم نجاح `dotnet build .\Zayra.Api\Zayra.Api.csproj --no-restore`؛ نجحت SharedKernal وDomain وApplication وInfrastructure وApi، بزمن 11.3 ثانية.
- لا يعني نجاح البناء أن endpoints اختُبرت وظيفيًا؛ لم يُؤكد Swagger/Postman أو اختبارات تكامل.
- الخطوة التالية: فحص query/DTO الحالي لتفاصيل الشكوى والردود، ثم توليد signed read URLs للمرفقات عند القراءة. بعد ذلك اختبار مساري الرد وقراءة الردود.
- حافظ على التعديل المحلي في `Zayra.Api/appsettings.json` دون لمس.
