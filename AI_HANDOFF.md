# آخر حالة مؤكدة — 2026-12-14

> أُضيف هذا التحديث بعد سحب آخر تغييرات فرع الكود والتحقق من البناء. عند التعارض، هذه الحالة أحدث من الملاحظات التاريخية أدناه.

- مستودع الكود: `Zayra-Platform/zayra-backend`.
- الفرع: `feat/company-complaint-management`.
- تم تنفيذ `git pull --ff-only origin feat/company-complaint-management` بنجاح؛ تقدم الفرع محليًا من `09fcd99` إلى `c0a2268` (Fast-forward)، دون تعارضات.
- أصبح الفرع متزامنًا مع `origin/feat/company-complaint-management` بعد السحب.
- التحديث شمل 60 ملفًا، بما في ذلك تغييرات Booking وComplaint Responses وStorageService وEF migrations؛ راجع commit `c0a2268` للتفاصيل.
- تم الحفاظ على تعديل `Zayra.Api/appsettings.json` المحلي واستعادة قيمة اتصال قاعدة البيانات المحلية من النسخة الاحتياطية؛ الملف JSON صالح، والتغيير ما زال محليًا وغير ملتزم به. لا تعرض أو تسجل أي قيمة سرية، ولا تضف هذا الملف إلى commit أو push.
- تم اعتماد نسخة GitHub من `Zayra.Infrastructure/Repositories/Repository.cs`، وأصبح `BaseRepository<TEntity>` abstract كما في التحديث.
- أكد المستخدم نجاح `dotnet build .\\Zayra.slnx --no-restore` لجميع المشاريع الخمسة: SharedKernal وDomain وApplication وInfrastructure وApi.
- فشل `dotnet ef migrations list --project ... --startup-project ... --verbose` بسبب NU1506: تسجيل مكرر لـ `Microsoft.Bcl.Cryptography` بإصدارَي `11.0.1` و`10.0.16` في `Directory.Packages.props`.
- سجل Git يوضح أن `11.0.1` أضيف في `efa56e0` على main، وأن `10.0.16` أضيف لاحقًا في `fcba83c` لمعالجة NU1010. لم يُحذف أي تسجيل بعد؛ لا تسجل أن المشكلة أُصلحت حتى يطبق تعديل واحد ويُعاد اختبار EF.
- لم يتم تنفيذ `dotnet ef database update`، ولم يتم التحقق من تطبيق migrations على قاعدة البيانات.

### الخطوة التالية الدقيقة
1. عالج تسجيل PackageVersion المكرر في `Directory.Packages.props` بعد تحديد الإصدار المتوافق مع الحزم المستهلكة؛ احتفظ بتعديل واحد فقط.
2. شغّل `dotnet ef migrations list` مجددًا، ثم راجع القائمة قبل التفكير في أي database update.
3. أعد `dotnet build .\\Zayra.slnx --no-restore` بعد التعديل.
4. حافظ على `Zayra.Api/appsettings.json` كتغيير محلي فقط.

---

# الحالة الحالية المؤكدة — 2026-12-13

> هذه اللقطة أحدث من الملاحظات التاريخية أدناه، وهي المرجع الحالي عند التعارض معها.

- مستودع الكود: `Zayra-Platform/zayra-backend`.
- الفرع: `feat/company-complaint-management`.
- آخر commit: `39bebd2` — `feat(complaints): add complaint responses and attachments`.
- تم دفع commit بنجاح إلى `origin/feat/company-complaint-management`؛ وأكد `git status -sb` أن الفرع متزامن مع origin.
- الـ commit يضم 16 ملفًا، مع 621 إضافة و10 عمليات حذف، ويغطي Domain لردود الشكاوى، handlers للراكب والشركة، endpoints، رفع/التحقق من المرفقات، وقراءة ردود شكاوى الشركة مع signed read URLs.
- أكد المستخدم نجاح `dotnet build .\\Zayra.Api\\Zayra.Api.csproj --no-restore` لجميع المشاريع، كما أن `git diff --check` انتهى دون مخرجات.
- بقي تعديل محلي واحد غير ملتزم به في `Zayra.Api/appsettings.json`. لم يُضف إلى staging أو commit أو push؛ لا تلمسه أو تستعده.
- لا يوجد تأكيد حتى الآن لاختبارات API/تكامل فعلية، أو اختبار Supabase `Info` عمليًا، أو migration جديدة لهذه الميزة.

### الخطوة التالية
ابدأ باختبارات فعلية عبر Swagger/Postman: إنشاء رابط رفع مرفق، رفع الملف، الرد من الراكب وصاحب الشكوى، الرد من موظف نشط تابع للشركة، رفض المرفقات غير المملوكة، منع الرد بعد Resolved/Rejected، ثم قراءة الردود والتحقق من signed read URLs وعزل الشركات. راجع كذلك حدود حجم/عدد المرفقات ونوع المحتوى. لا تضع نتائج الاختبارات في التوثيق إلا بعد ظهورها فعليًا.

---



## 14. تنفيذ معالجي ردود الراكب والشركة — 2026-12-13

### المنجز المؤكد
- تم تحديث `PassengerReplyToComplaintCommandHandler`: يستخرج الراكب من `IUserContext.UserId`، ويتحقق من ملكية الشكوى، ويرفض الرد على Resolved/Rejected، ويتحقق من كل مرفق عبر `IStorageService.ValidateComplaintAttachmentAsync` قبل الحفظ.
- أكد المستخدم نجاح بناء `Zayra.Application` بعد تعديل معالج الراكب.
- أضيف `CompanyReplyToComplaintCommand` بحقول ComplaintId وMessage وAttachmentUris.
- أضيف `CompanyReplyToComplaintCommandHandler`: يتحقق من عضوية المستخدم الحالية عبر `ICompanyMembershipRepository.GetByIdAsync(UserId)`، وتطابق CompanyId مع TenantContext، وأن العضوية Active وغير محذوفة؛ ويتحقق من أن الشكوى تخص الشركة الحالية وليست مغلقة؛ ويتحقق من جميع المرفقات باستخدام UserId الحالي قبل إضافة الرد كـ SenderType.CompanyUser.
- أكد المستخدم نجاح `dotnet build .\\Zayra.Application\\Zayra.Application.csproj --no-restore` بعد تنفيذ معالج رد الشركة؛ نجحت SharedKernal وDomain وApplication.

### المتبقي
- إضافة endpoints لإرسال رد الراكب ورد موظف الشركة مع التفويض المناسب.
- إضافة/استكمال قراءة الردود وإنتاج signed read URLs للمرفقات.
- بناء API وتشغيل الاختبارات المناسبة، واختبار Supabase Info فعليًا.
- مراجعة قيود عدد المرفقات والحجم ونوع المحتوى.
- لم يتم تأكيد اختبار تكاملي أو migration جديدة لهذه المرحلة.

### نقطة الاستئناف
افحص endpoint conventions وملفات endpoints الحالية الخاصة بإرسال الشكوى والعمليات المشابهة، ثم أضف endpointين منفصلين للردود. حافظ على تعديل `Zayra.Api/appsettings.json` المحلي دون لمس.
# ZAYRA — AI Project Handoff

> هذا المستودع مخصص لتوثيق مشروع ZAYRA ومزامنة سياق العمل بين جلسات ChatGPT. مستودع الكود الأساسي منفصل.

## 1. المشروع

- الاسم: ZAYRA
- النوع: مشروع تخرج جامعي في تقنية المعلومات — جامعة صنعاء.
- المجال: منصة لحجز وتنظيم خدمات النقل بين الركاب وشركات النقل والسائقين.
- المشرف المذكور في سياق المشروع: د. إبراهيم البلتة.
- المساعد المذكور: غدير.

## 2. التقنية والبنية

- Backend: ASP.NET Core على .NET SDK 10.
- المعمارية: Clean Architecture مع Domain-Driven Design.
- قاعدة البيانات: PostgreSQL 17.
- خدمات مساندة: Redis وEvolution API.
- المشاريع الأساسية: `Zayra.Api`, `Zayra.Application`, `Zayra.Domain`, `Zayra.Infrastructure`, و`SharedKernal`.
- تطبيقات الواجهة: Web وFlutter للراكب والسائق.
- GitHub هو مصدر الحقيقة للكود؛ هذا المستودع للتوثيق فقط.

## 3. ملامح المجال

- كيان مستخدم مركزي للمصادقة.
- Passenger وDriver مرتبطان بالمستخدم عبر UserId.
- أدوار إدارية للمنصة والشركات عبر role assignments؛ وأدوار Passenger وDriver ثابتة.
- نطاقات العمل تشمل المركبات والسائقين والمقاعد والحجوزات والشكاوى والتقييمات والشركات والمسارات.

## 4. طريقة العمل مع هذا المستودع

1. قبل بدء أي مهمة، اقرأ هذا الملف و`CURRENT_TASK.md` وآخر إدخال في `CHANGELOG_AI.md`.
2. افحص حالة مستودع الكود الأساسي والفرع الحالي قبل اقتراح أو تنفيذ تغييرات.
3. لا تفترض أن حالة Git أو الملفات ما زالت كما كانت في آخر جلسة؛ تحقق منها.
4. لا تستبدل أو تتراجع عن تعديلات المستخدم غير الملتزم بها.
5. بعد كل مرحلة ذات معنى، حدّث ملفات التوثيق: الإنجاز، الملفات المتأثرة، البناء والاختبارات، المشكلات، والخطوة التالية.
6. لا تسجل نجاح اختبار أو دمج أو نشر إلا إذا تم التحقق منه فعليًا.
7. افصل بوضوح بين ما تم تنفيذه، وما تم اقتراحه، وما لم يتم التحقق منه.

## 5. آخر سياق معروف لمستودع الكود

> هذه لقطة من آخر سياق متاح بتاريخ 2026-12-13، وليست فحصًا حيًا للمستودع الأساسي.

- مستودع الكود: `zayra-backend`.
- الفرع المعروف: `feat/company-complaint-management`.
- آخر حالة Git معروفة: تعديل محلي غير ملتزم به في `Zayra.Api/appsettings.json`. يجب عدم المساس به.
- تم تنفيذ وظائف إدارة شكاوى الشركة: عرض الشكاوى مع pagination وtenant filtering، إسناد الشكوى، بدء المراجعة، الحل مع الملاحظات، والرفض مع الملاحظات.
- تم ذكر نجاح `dotnet build .\Zayra.Api\Zayra.Api.csproj --no-restore`.
- لم يكن ذلك إثباتًا لاختبار تكاملي كامل؛ ما زال التحقق عبر Swagger/Postman وقاعدة PostgreSQL وعزل الشركات والصلاحيات مطلوبًا.

## 6. آخر تقدم في تحليل ردود الشكاوى — 2026-12-13

تمت مراجعة المقتطفات الحالية التالية من مستودع الكود المحلي عبر PowerShell (هذه مراجعة ملفات ومخرجات قدمها المستخدم، وليست فحصًا مباشرًا للمستودع من GitHub):

- `IUserContext` يوفّر `UserId` و`UserRole`.
- `ITenantContext` يوفّر `CompanyId`.
- `SubmitComplaintCommandHandler` يستخرج الراكب عبر `IPassengerRepository.GetByUserIdAsync(_userContext.UserId, cancellationToken)`، ثم يتحقق من ملكية الحجز قبل إنشاء الشكوى.
- `AssignComplaintCommandHandler` يتحقق من عضوية الموظف باستخدام `ICompanyMembershipRepository.GetByIdAsync`، ويتأكد من الشركة الحالية، وأن العضوية Active وغير محذوفة.
- `StartComplaintReviewCommandHandler` و`ResolveComplaintCommandHandler` يجلبان الشكوى من `IComplaintRepository` ويتحققان من تطابق `Complaint.CompanyId` مع `ITenantContext.CompanyId` قبل تعديلها.
- `IComplaintRepository` يوفّر حاليًا `GetByIdAsync` و`Add` فقط.
- `Complaint` يحتوي مجموعة داخلية للردود `_responses` ويعرضها عبر `Responses` للقراءة؛ لم تُراجع بعد طريقة إضافة الرد إلى الـ aggregate بشكل نهائي.
- `ComplaintResponse` يحتوي `ComplaintId`, `SenderType`, `Message`, `AttachmentUris`, `CreatedOnUtc`. المصنع الحالي يستخدم `DateTime nowUtc` بينما بقية تدفق الشكاوى يستخدم `DateTimeOffset`؛ يلزم التحقق والمعالجة قبل التنفيذ.
- تهيئة EF الحالية لـ `ComplaintResponse` تضبط الجدول والمفتاح وتحويل `SenderType` إلى string وعلاقة الشكوى، ولم تُراجع بقية متطلبات الأعمدة/المرفقات بعد.
- Endpoint إرسال الشكوى للمسافر يستخدم `BelongsToPassengers().RequirePassengerPermission()`. Endpoint حل الشكوى للشركة يستخدم `BelongsToCompanies().HasPermmssion(CompnayPermissions.Complaints.ComplaintsUpdate)`.
- خدمة التخزين تدعم رفع الملفات وإنشاء روابط قراءة موقعة؛ لم يُحسم بعد عقد المرفقات في المحادثة.

### ما لم يُحسم بعد

- التحقق الدقيق من هوية وصلاحية الطرفين عند إرسال الرد: الراكب صاحب الشكوى وموظف الشركة التابعة لها الشكوى.
- هل الردود مسموحة من الطرفين في جميع الحالات أم وفق قواعد حالة/إسناد محددة.
- هل تُخزّن المرفقات كمفاتيح تخزين (file keys) أم URLs، وكيف تُعرض بروابط قراءة موقعة.
- مراجعة واجهات المستودعات والـ endpoint conventions والـ validators وEF migration قبل التنفيذ.

### الملفات/المواضع التي تمت مراجعة مقتطفاتها

- `Zayra.Domain/Complaints/Complaint.cs`
- `Zayra.Domain/Complaints/ComplaintErrors.cs`
- `Zayra.Domain/Complaints/IComplaintRepository.cs`
- `Zayra.Domain/ComplaintResponses/ComplaintResponse.cs`
- `Zayra.Infrastructure/Data/Configurations/ComplaintResponseConfiguration.cs`
- `Zayra.Application/Complaints/SubmitComplaint/SubmitComplaintCommandHandler.cs`
- `Zayra.Application/Complaints/AssignComplaint/AssignComplaintCommandHandler.cs`
- `Zayra.Application/TransportCompanies/Complaints/StartComplaintReview/StartComplaintReviewCommandHandler.cs`
- `Zayra.Api/Endpoints/Passengers/SubmitComplaint.cs`
- `Zayra.Api/Endpoints/TransportCompanies/Complaints/ResolveComplaint.cs`
- `Zayra.Application/Abstractions/Authentication/IUserContext.cs`
- `Zayra.Application/Abstractions/Authentication/Tenancy/ITenantContext.cs`
- `Zayra.Application/Abstractions/StorageService/IStorageService.cs`
- `Zayra.Infrastructure/StorageService/StorageService.cs`

## 7. نقاط تقنية معلقة معروفة

- كان العمل التالي متعلقًا بمحادثة الشكوى والردود والمرفقات.
- كيان `ComplaintResponse` كان يحتوي على خلل في استدعاء constructor داخل factory method؛ يجب إعادة فحص الكود الحالي قبل التعديل.
- يلزم حسم كيفية حفظ مفاتيح مرفقات الشكاوى واستخدام روابط القراءة الموقعة من خدمة التخزين، بعد مراجعة التنفيذ الحالي.
- لا تنفذ هذه النقاط اعتمادًا على هذه الملاحظات وحدها؛ افحص ملفات مستودع الكود أولًا.

## 8. قاعدة أساسية

هذا الملف نقطة انطلاق للاستمرارية، وليس بديلًا عن قراءة الكود الفعلي والتحقق من Git. عند التعارض، تكون الأولوية للحالة الحالية في مستودع الكود، ثم توثيق هذا المستودع.


## 9. استكمال تحليل ردود الشكاوى — 2026-12-13

تمت مراجعة مقتطفات إضافية قدمها المستخدم من مستودع الكود المحلي:

- Passenger لديه UserId اختياري، ويُستخرج حساب الراكب الحالي بالنمط المستخدم في SubmitComplaintCommandHandler عبر IPassengerRepository.GetByUserIdAsync(userContext.UserId).
- IPassengerRepository يوفّر GetByIdAsync وGetByUserIdAsync وAdd.
- CompanyMembership يوفّر UserId وCompanyId وStatus وIsDeleted؛ النمط المعتمد في إسناد الشكوى يتحقق من تطابق الشركة، وأن العضوية Active وغير محذوفة.
- ICompanyMembershipRepository يوفّر حاليًا GetByIdAsync وAdd فقط؛ وبما أن المفتاح الأساسي في EF هو UserId، فإن GetByIdAsync(userContext.UserId) هو النمط الموجود للوصول إلى عضوية المستخدم.
- UserRole يتضمن Passenger وCompanyMember إلى جانب الأدوار الأخرى.
- Complaint يحتوي على _responses وقارئ Responses، لكنه لا يحتوي حاليًا على method ظاهرة لإضافة رد.
- ComplaintResponse.Create يستقبل DateTime، بينما constructor والحقول تستخدم DateTimeOffset؛ ينبغي تعديل توقيع factory إلى DateTimeOffset ليتطابق مع IDateTimeProvider.UtcNow بعد مراجعة جميع الاستدعاءات.
- CompanyMembershipConfiguration يضبط UserId كمفتاح أساسي، وعلاقة واحد لواحد مع User، وعلاقة مع الشركة، كما يربط Complaint.AssignedCompanyUserId بعضوية الشركة.
- Endpoint إسناد الشكوى يستخدم BelongsToCompanies() وHasPermmssion(CompnayPermissions.Complaints.ComplaintsUpdate).

### قرارات مبدئية قبل التنفيذ

- لا نضيف PassengerId أو CompanyUserId إلى جسم طلب الرد؛ نستخرج UserId من IUserContext.
- لرد الراكب: نستخرج Passenger بواسطة GetByUserIdAsync ونتحقق أن Passenger.Id == Complaint.PassengerId.
- لرد موظف الشركة: نتحقق من UserRole.CompanyMember، ثم نجلب العضوية بواسطة GetByIdAsync(UserId) ونتحقق من CompanyId وActive و!IsDeleted، مع التحقق من أن Complaint.CompanyId == ITenantContext.CompanyId.
- لا يزال قرار السماح لكل أعضاء الشركة بالرد أو قصره على الموظف المعيّن غير محسوم؛ يجب أن يحدده المستخدم/متطلبات المنتج قبل التنفيذ.
- لا يزال عقد المرفقات غير محسوم؛ يجب تحديد هل ترسل الواجهة storage keys أم URLs، والاستفادة من خدمة التخزين الحالية وروابط القراءة الموقعة بدل تخزين روابط مؤقتة.
- يجب مراجعة endpoint authorization للمسافرين والشركات قبل اختيار مسارين منفصلين أو endpointين منفصلين.

هذه مرحلة تحليل فقط: لا يوجد تنفيذ أو migration أو build/test جديد مؤكد.


## 10. قرارات تصميم ميزة الردود — اعتماد المستخدم 2026-12-13

اعتمد المستخدم التوجه المقترح لتصميم الردود، والقرارات التالية أصبحت معتمدة مبدئيًا للتنفيذ:

1. يسمح لأي موظف نشط ومصرّح له في الشركة صاحبة الشكوى بالرد، وليس الموظف المعيّن فقط.
2. يجب التحقق من أن عضوية الموظف مرتبطة بالشركة نفسها، وحالتها Active، وليست محذوفة. ويظل التحقق من صلاحية endpoint مطلوبًا.
3. هوية المرسل تؤخذ من IUserContext، ولا يقبل PassengerId أو CompanyUserId من جسم الطلب.
4. يتحقق رد المسافر من أن Passenger المستخرج بواسطة UserId هو صاحب Complaint.PassengerId.
5. يمنع إرسال رد جديد إذا كانت حالة الشكوى Resolved أو Rejected.
6. تخزن المرفقات على هيئة storage keys/file keys، لا signed URLs مؤقتة؛ وتُولّد روابط القراءة عند الحاجة من خدمة التخزين.
7. يفصل التفويض بين مسار رد المسافر ومسار رد موظف الشركة، مع الاحتفاظ بالردود ضمن Complaint aggregate.

هذه قرارات تصميم معتمدة، وليست تنفيذًا. قبل تعديل الكود، يجب إكمال فحص عقد تخزين المرفقات، وصلاحيات/endpoint conventions، وEF relationship/migration الحالية. لا تسجل build/test أو implementation حتى يتم التحقق فعليًا.


## 11. فحص آلية رفع المرفقات والصلاحيات — 2026-12-13

مراجعة إضافية من مخرجات PowerShell التي قدمها المستخدم:

- `GenerateUploadUrlCommandHandler` يمرر اسم الملف إلى `IStorageService.GenerateSignedUrl`.
- `SignedUrlResponse` يحتوي `FilePath` و`SignedUrl` و`Token`. هذا يدعم تخزين `FilePath` كمفتاح، ثم توليد signed read URL عند العرض.
- `GetMyDriverProfileQueryHandler` يوضح نمط قراءة الملف: يستدعي `GenerateSignedReadUrlAsync(fileKey, cancellationToken)` ثم يستبدل قيمة المفتاح في response برابط القراءة عند نجاح العملية.
- `ComplaintResponseConfiguration` يضبط جدول `complaint_responses` والمفتاح الأساسي وتحويل `SenderType` إلى string وعلاقة many-to-one مع Complaint.
- `SubmitComplaint` يستخدم `BelongsToPassengers().RequirePassengerPermission()`.
- `RequirePassengerPermission` يمرر `nameof(UserRole.Passenger)` إلى `HasPermmssion`.
- `CompnayPermissions.Complaints` يحتوي `complaints.read` و`complaints.update`؛ يمكن استخدام `complaints.update` لمسار ردود الشركة بدل إضافة permission جديدة، مع تحقق عضوية الشركة داخل handler.
- Endpoint `api/generate-upload-url` الحالي لا يطبق `RequireAuthorization` (السطر موجود معلقًا)، ما يعني أن إنشاء روابط الرفع يبدو غير محمي على مستوى endpoint. لا نفترض أن هذا يثبت ملكية الملف أو هوية رافعه. يجب فحص authentication/authorization conventions قبل اعتماد آلية قبول مفاتيح المرفقات.
- توقيع `IStorageService.UploadAsync` الظاهر في المخرجات يختلف عن توقيع تنفيذ `StorageService.UploadAsync`; لا نعتمد عليه في الميزة ولا نصلحه خارج النطاق قبل تتبع الاستدعاءات.

### حالة Git التي أكدها المستخدم في 2026-12-13

مخرجات `git status --short --branch`:
- الفرع: `feat/company-complaint-management` ويتتبع `origin/feat/company-complaint-management`.
- التعديل المحلي الوحيد الظاهر: `M Zayra.Api/appsettings.json`.
- يجب الحفاظ على هذا التعديل وعدم stage/restore/commit له.

### الخطوة التالية

فحص `EndpointExtensions.cs` وآلية `HasPermmssion`/المصادقة، ثم اتخاذ قرار آمن حول حماية `GenerateUploadUrl` والتحقق من مفاتيح المرفقات. لم يبدأ تنفيذ ميزة الردود، ولم تُجرَ migrations أو build/tests لهذه المرحلة.


## 12. تنفيذ أساس رفع مرفقات الشكاوى وإضافة الرد إلى Domain — 2026-12-13

تم تأكيد التنفيذ من مخرجات PowerShell التي قدمها المستخدم:

### رفع مرفقات الشكاوى
- أضيف إلى `IStorageService` عقد `GenerateComplaintAttachmentSignedUrl(Guid userId, string fileName, CancellationToken cancellationToken)`.
- أضيف التنفيذ في `StorageService`: يتحقق من UserId واسم الملف، ويسمح بالامتدادات JPG/JPEG/PNG/WEBP/PDF، وينشئ مسار تخزين تحت `Complaints/{userId}/` باسم فريد، ثم يعيد `SignedUrlResponse`.
- أضيف command/handler في `Zayra.Application/Common/GenerateUploadUrl/` باسم `GenerateComplaintAttachmentUploadUrlCommand`، ويستخرج UserId من `IUserContext`.
- أضيف endpoint في `Zayra.Api/Endpoints/Common/GenerateUploadUrl/GenerateComplaintAttachmentUploadUrl.cs` بمسارين منفصلين:
  - `passengers/complaints/attachments/upload-url` مع `BelongsToPassengers().RequirePassengerPermission()`.
  - `transport-companies/complaints/attachments/upload-url` مع `BelongsToCompanies().HasPermmssion(CompnayPermissions.Complaints.ComplaintsUpdate)`.
- لم يتم تغيير endpoint القديم `api/generate-upload-url`.
- تحقق المستخدم من نجاح بناء Infrastructure وApplication وAPI بعد هذه الإضافات.

### Domain للردود
- تم توحيد توقيع `ComplaintResponse.Create` ليستخدم `DateTimeOffset`.
- أضيفت method `Complaint.AddResponse(SenderType, string, List<string>, DateTimeOffset)` للتحقق من عدم إغلاق الشكوى (Resolved/Rejected)، والتحقق من نص الرد، وإنشاء الرد وإضافته إلى المجموعة الداخلية.
- أكد المستخدم نجاح:
  `dotnet build .\\Zayra.Domain\\Zayra.Domain.csproj --no-restore`
  مع نجاح SharedKernal وDomain.

### آخر فحص EF
- `ComplaintResponseConfiguration` يضبط الجدول والمفتاح وتحويل SenderType إلى string والعلاقة مع Complaint.
- لم يظهر في المقتطف المرسل إعداد صريح لكيفية حفظ `AttachmentUris` (قائمة strings). يجب فحص إعدادات القوائم المشابهة في المشروع قبل اعتماد mapping أو migration.

### الخطوة التالية
1. فحص EF configurations التي تحفظ خصائص `List<string>` أو JSON في المشروع.
2. تنفيذ passenger/company response commands وhandlers مع التحقق من هوية المرسل وملكية الشكوى وعضوية الشركة.
3. إضافة endpoints للردود.
4. تحديد تحقق مفاتيح المرفقات وربطها بمسار المستخدم، ثم إرجاع signed read URLs عند عرض الردود.
5. بناء API وتشغيل الاختبارات، ثم تحديث هذا التوثيق.

هذه النقاط تسجل التنفيذ الذي أكده المستخدم فقط؛ لم يتم تأكيد handlers أو endpoints الخاصة بإرسال الردود أو migration بعد.


## 13. تنفيذ أول مسار لإرسال ردود الشكاوى — 2026-12-13

تم تأكيد النقاط التالية من ملفات محلية ومخرجات PowerShell قدمها المستخدم:

### Domain وEF
- تم تعديل `ComplaintResponse.Create` ليستخدم `DateTimeOffset` بدلًا من `DateTime`.
- أضيفت `Complaint.AddResponse(SenderType, string, List<string>, DateTimeOffset)`. تتحقق من أن الشكوى ليست Resolved أو Rejected، ومن وجود نص للرد، ثم تنشئ `ComplaintResponse` وتضيفها إلى المجموعة الداخلية.
- أكد المستخدم نجاح:
  `dotnet build .\\Zayra.Domain\\Zayra.Domain.csproj --no-restore`.
- فحص `ComplaintConfiguration` لم يظهر mapping صريحًا لـ `Complaint.AttachmentUris`.
- فحص migrations أظهر `PrimitiveCollection<List<string>>("AttachmentUris")` وأعمدة PostgreSQL من النوع `text[]`. لذلك لا توجد حاجة ظاهرة حاليًا إلى ValueConverter أو jsonb لقائمة `AttachmentUris` في `ComplaintResponse`؛ يجب التحقق من migration الناتجة عند الحاجة.
- `ComplaintResponseConfiguration` الحالي يضبط الجدول والمفتاح وتحويل `SenderType` إلى string والعلاقة مع Complaint.

### Passenger reply command/handler
- أُنشئ `PassengerReplyToComplaintCommand` بالحقول `ComplaintId`, `Message`, و`List<string>? AttachmentUris` ويطبق `ICommand<Guid>`.
- أُنشئ `PassengerReplyToComplaintCommandHandler` ويستخرج Passenger من `IUserContext.UserId`، ويتحقق من ملكية الشكوى، ويرفض الشكوى المغلقة، ثم يستدعي `Complaint.AddResponse` بنوع `SenderType.Passenger` ويحفظ عبر `IUnitOfWork`.
- ظهر أولًا build error لأن ملف command المحلي كان يحتوي class فارغًا لا يطبق ICommand؛ تم تصحيحه إلى record مطابق لنمط المشروع.
- أكد المستخدم نجاح:
  `dotnet build .\\Zayra.Application\\Zayra.Application.csproj --no-restore`.

### القيود والثغرات المتبقية قبل اعتماد المسار
- لم يتم بعد التحقق من أن كل attachment key يقع تحت المسار المخصص للمستخدم الحالي `Complaints/{UserId}/`.
- التحقق من prefix وحده لا يثبت وجود الملف في التخزين؛ يلزم تقرير ما إذا كان المطلوب فحص وجود الملف فعليًا عبر Storage API.
- يجب مراجعة أخطاء domain exceptions مقابل نمط Result بالمشروع، وإضافة validation للطلب/المرفقات عند الحاجة.
- لم يُنفذ بعد command/handler لرد موظف الشركة أو endpoints الخاصة بإرسال الردود.
- لم يتم بناء API بعد هذه الإضافات، ولم يتم تشغيل اختبارات أو إنشاء migration جديدة أو اختبار التكامل.

### الخطوة التالية الدقيقة
راجع توقيع وواجهة `IStorageService` ودوال التحقق/قراءة الملفات المتاحة، ثم أضف تحققًا آمنًا من attachment keys في handler أو abstraction مناسبة. بعد ذلك أكمل مسار رد موظف الشركة، ثم endpoints والاختبارات. لا تسجل الميزة مكتملة حتى يتم اختبار ملكية الشكوى، عضوية الشركة، إغلاق الشكوى، والمرفقات.


## 13. التحقق من ملكية ووجود مرفقات الشكاوى — 2026-12-13

تم تأكيد تنفيذ المستخدم وإتمام البناء بنجاح:

- أضيف إلى `IStorageService` العقد `ValidateComplaintAttachmentAsync(Guid userId, string fileKey, CancellationToken cancellationToken)`.
- أضيف إلى `StorageService` التحقق من أن مفتاح الملف يقع تحت `Complaints/{userId:D}/`، ورفض الروابط والمسارات غير الصالحة والامتدادات غير المسموحة.
- يستخدم التنفيذ `Supabase.Storage.Info(normalizedKey)` للتحقق من وجود الملف، ويتحقق من تطابق `FileObjectV2.Name` مع اسم الملف المتوقع.
- أرسل المستخدم تعريف `FileObjectV2` من Supabase.Storage 8.11.0؛ يحتوي النوع على `Name` وبيانات الملف الأخرى.
- أكد المستخدم نجاح:
  `dotnet build .\\Zayra.Infrastructure\\Zayra.Infrastructure.csproj --no-restore`
  مع نجاح SharedKernal وDomain وApplication وInfrastructure.

### حدود التحقق الحالي والخطوة التالية

- نجاح البناء لا يثبت سلوك `Info` عمليًا مع الملفات الموجودة/المفقودة أو شكل `Name` الفعلي؛ يلزم اختبار ذلك.
- الدالة لم تُربط بعد بـ `PassengerReplyToComplaintCommandHandler`، ولا يزال handler لا يتحقق من المرفقات قبل حفظ الرد.
- الخطوة التالية: استخدام `IStorageService.ValidateComplaintAttachmentAsync` في handler الراكب، ثم تنفيذ التحقق المناظر في handler رد الشركة. بعد ذلك endpoints واختبارات التكامل.
- لم يتم بناء API أو تشغيل اختبارات تكامل في هذه المرحلة.


## 13. ربط التحقق من المرفقات بمعالج رد الراكب — 2026-12-13

### المنجز المؤكد
- تم تحديث `PassengerReplyToComplaintCommandHandler` لإرجاع `ComplaintErrors.AlreadyClosed` عندما تكون الشكوى Resolved أو Rejected؛ كان شرط الحالة فارغًا في النسخة التي أرسلها المستخدم قبل التعديل.
- تم حقن `IStorageService` والتحقق من كل مفتاح مرفق عبر `ValidateComplaintAttachmentAsync(userContext.UserId, fileKey, cancellationToken)` قبل إضافة الرد.
- عند فشل التحقق، يعيد handler الخطأ الأصلي باستخدام `Result.Failure<Guid>(validationResult.Error)`، وفق النمط الموجود في المشروع.
- لا تتم إضافة الرد أو حفظه إلا بعد اجتياز جميع المرفقات التحقق.
- أكد المستخدم نجاح:
  `dotnet build .\\Zayra.Application\\Zayra.Application.csproj --no-restore`
  مع نجاح SharedKernal وDomain وApplication.

### المتبقي
- اختبار فعلي لـ Supabase `Info` مع ملف موجود ومفتاح غير موجود، والتأكد من شكل `FileObjectV2.Name`.
- إضافة CompanyReply command/handler مع التحقق من عضوية الموظف (الشركة المطابقة، Active، وغير محذوف) والتحقق من مفاتيح المرفقات.
- إضافة endpoints لإرسال رد الراكب ورد موظف الشركة.
- إضافة/استكمال قراءة الردود وإنتاج signed read URLs للمرفقات.
- بناء API وتشغيل الاختبارات المناسبة؛ لا توجد اختبارات تكامل مؤكدة حتى الآن.
- فحص/تحديد قيود عدد المرفقات وحجمها ومحتواها إن لم تكن مغطاة في طبقة الرفع.

### نقطة الاستئناف
الخطوة التالية هي تنفيذ CompanyReplyToComplaint command/handler مع تطبيق قواعد التفويض والعضوية والتحقق من المرفقات نفسها. لا تلمس `Zayra.Api/appsettings.json`؛ كان يحتوي على تعديل محلي غير ملتزم به في آخر حالة Git معروفة.


## 2026-12-13 — إضافة endpoints لإرسال ردود الشكاوى ونجاح بناء API

### المنجز المؤكد
- أُضيف endpoint مستقل لرد الراكب: `POST passengers/complaints/{complaintId}/responses`، ويستخدم `BelongsToPassengers().RequirePassengerPermission()`.
- أُضيف endpoint مستقل لرد موظف الشركة: `POST transport-companies/complaints/{complaintId}/responses`، ويستخدم `BelongsToCompanies()` وصلاحية `CompnayPermissions.Complaints.ComplaintsUpdate`.
- كلا المسارين يرسلان الأمر المناسب عبر Mediator ويعيدان HTTP 201 عند النجاح.
- أكد المستخدم نجاح الأمر: `dotnet build .\Zayra.Api\Zayra.Api.csproj --no-restore`.
- نتيجة البناء: SharedKernal وDomain وApplication وInfrastructure وApi نجحت؛ Build succeeded in 11.3s.

### المتبقي
- تنفيذ/مراجعة قراءة الردود مع إنشاء signed read URLs لكل مرفق عند العرض.
- بناء واختبار endpoints عبر Swagger/Postman، والتحقق من الصلاحيات وعزل الشركات وملكية المرفقات.
- اختبار Supabase Info عمليًا ومراجعة حدود حجم الملفات وعددها ونوع المحتوى.
- لم يتم تأكيد اختبارات تكامل أو إنشاء migration جديدة.

### نقطة الاستئناف
ابدأ بفحص query/response الحالي لعرض تفاصيل الشكوى والردود، وDTOs الخاصة بها، وطريقة توليد signed read URLs في handlers أخرى (مثل ملف السائق). ثم صمم قراءة الردود دون تخزين signed URLs في قاعدة البيانات. حافظ على تعديل `Zayra.Api/appsettings.json` المحلي دون لمس.


## آخر تقدم مؤكد — قراءة ردود شكاوى الشركة ونجاح بناء API — 2026-12-13

### المنجز
- تم تحديث `GetCompanyComplaintResponse` لإضافة قائمة `Responses` من النوع `List<ComplaintResponseDto>`.
- تم إنشاء/تحديث `ComplaintResponseDto` ليشمل Id وComplaintId وSenderType وMessage وAttachmentUris وCreatedOnUtc.
- تم تحديث `GetCompanyComplaintsQueryHandler` لجلب شكاوى الشركة وفق CompanyId من TenantContext، ثم جلب الردود للشكاوى الموجودة في الصفحة الحالية فقط.
- يحوّل handler مفاتيح مرفقات الشكوى والردود إلى signed read URLs عبر `IStorageService.GenerateSignedReadUrlAsync`.
- أكد المستخدم نجاح بناء Application بعد معالجة تفضيلات IDE0007/IDE0008 في مواضع `var` والأنواع الصريحة.
- أكد المستخدم نجاح `dotnet build .\\Zayra.Api\\Zayra.Api.csproj --no-restore`؛ نجحت المشاريع الخمسة: SharedKernal وDomain وApplication وInfrastructure وApi.

### ما لم يتم التحقق منه
- نجاح البناء لا يثبت عمل استعلام Dapper مع PostgreSQL فعليًا أو تحويل enum `SenderType` وحقول `text[]` بشكل صحيح في وقت التشغيل.
- لم يتم تأكيد اختبار signed read URLs أو صلاحيات endpoint أو عزل الشركات عبر Swagger/Postman أو اختبارات تكامل.
- لم يتم تأكيد اختبار Supabase `Info` عمليًا.
- لم يتم تأكيد إنشاء migration جديدة، ولا يبدو أن هذه التعديلات تتطلب واحدة بناءً على mapping `text[]` الموجود، لكن يجب التحقق من model snapshot عند الحاجة.

### الخطوة التالية
اختبر قائمة شكاوى الشركة مع بيانات فعلية تتضمن شكوى بلا رد، وشكوى بعدة ردود، ومرفقات للشكوى والردود. تحقق من أن الروابط الموقعة قابلة للفتح وأن مستخدم شركة لا يرى إلا شكاوى شركته. حافظ على تعديل `Zayra.Api/appsettings.json` المحلي دون لمس أو staging.
