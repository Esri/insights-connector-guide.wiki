<h1 dir='rtl' align='right'>تمكين مصادقة نظام التشغيل</h1>

> <p dir='rtl' align='right'>ملاحظة:‏<br>مصادقة نظام التشغيل متاحة حاليًا على أنظمة التشغيل Windows. مصادقة نظام التشغيل غير متاحة في Insights desktop لـ macOS.</p>

<p dir='rtl' align='right'><a href="https://doc.arcgis.com/ar/insights/latest/get-started/create-a-database-connection.htm">اتصالات قاعدة البيانات</a> بقواعد البيانات Microsoft SQL Server بها طريقتين للمصادقة المحتملة: مصادقة SQL Server ومصادقة Windows . SQL Server تستخدم المصادقة اسم مستخدم وكلمة مرور SQL Server للمصادقة. Windows مصادقة تستخدم حساب مستخدم محلي Windows أو حساب مجال موثوق.</p>

<p dir='rtl' align='right'>SQL Server يعتمد على Windows لمصادقة حسابات مستخدم Windows.</p>

<p dir='rtl' align='right'>المتطلبات الأساسية التالية مطلوبة قبل أن يمكن استخدام مصادقة نظام التشغيل لإنشاء اتصال قاعدة بيانات:</p>

<ul dir='rtl' align='right'>
<li>يجب تحديث عملية نشر Insights إلى Insights 2020.2 أو أحدث. بالنسبة لـ Insights in ArcGIS Enterprise، يجب أن تتضمن الرقية <a href="https://doc.arcgis.com/ar/insights/latest/get-started/install-insights.htm#ESRI_SECTION2_3872EDDC891E4414953E71B9B7C1E4FA">خطوات إضافية</a> للسماح بمصادقة نظام التشغيل لاتصالات قاعدة البيانات إذا كنت تحدّث من Insights 2020.1 أو أقدم.</li>
<li>يجب أن يتم <a href="#grant-delegation-to-the-Windows-domain-user">منح تفويض</a> لمستخدم المجال من قبل مسؤول المجال.</li>
<li>ArcGIS Enterprise يجب تكوينه لاستخدام <a href="https://enterprise.arcgis.com/ar/portal/latest/administer/windows/use-integrated-windows-authentication-with-your-portal.htm">مصادقة Windows المتكاملة</a> (مطلوبة لـ Insights in ArcGIS Enterprise فقط).</li>
</ul>

<h2 dir='rtl' align='right'><a name="grant-delegation-to-the-Windows-domain-user">منح تفويض لمستخدم المجال Windows</a></h2>

<p dir='rtl' align='right'>يجب أن يمنح مسؤول المجال التفويض لمستخدم المجال. يتم استخدام حساب مستخدم المجال لتفويض الثقة لمستخدمي المجال الآخرين.</p>

<p dir='rtl' align='right'>استخدم الخطوات التالية لمنح التفويض لمستخدم المجال:</p>

<ol>
<li dir='rtl' align='right'><p>اختر حساب مجال لمنح التفويض له.</p>
<p>من أفضل الممارسات استخدام حساب مجال بكلمة مرور لا تنتهي صلاحيتها.</p>
</li>
<li dir='rtl' align='right'><p>قم بإنشاء <a href="https://links.esri.com/microsoft-spn">اسم الخدمة الأساسي (SPN)</a> على جهاز ArcGIS Server باستخدام الأمر التالي:</p>
<p dir='ltr' align='right'><code>setspn -s http/ computerName userName</code></p>
<p dir='rtl' align='right'>حيث:</p>
<ul dir='rtl' align='right'>
<li><code>computerName</code> هو اسم المجال المؤهل بالكامل (FQDN) من جهاز ArcGIS Server (على سبيل المثال، servername.domain.com)</li>
<li><code>userName</code> هو اسم مستخدم المجال الذي تم إنشاؤه بأذونات التفويض.</li>
</ul>
<p dir='rtl' align='right'>لاحظ SPN للخطوات اللاحقة.</p>
</li>

<li dir='rtl' align='right'><p>في الدليل النشط على الجهاز ArcGIS Server، قم بتحرير الخصائص لتثق في قيام المستخدم بتفويض خدمات (MSSQLSvc) SQL Server في المجال الذي تريد أن يصل المستخدمون إليه.</p>
<p>يجب استخدام الخصائص التالية:</p>
<ul>
<li><b>ثق في المستخدم للتفويض لخدمات محددة فقط</b></li>
<li><b>استخدم أي بروتوكول مصادقة</b></li>
</ul>
</li>
<li dir='rtl' align='right'><p dir='rtl' align='right'>إنشاء علامة تبويب رئيسية لمجال المستخدم المحدد.</p>
<p dir='rtl' align='right'>لإنشاء علامة تبويب رئيسية، يجب على مسؤول المجال تشغيل أوامر<a href="https://links.esri.com/microsoft-ktpass">ktpass التالية</a>:</p>
<p dir='ltr' align='right'><code>ktpass /out <krb5.keytab file location> /princ <SPN> /mapuser <delegationUsername> /pass <delegationPassword> /crypto all /ptype KRB5_NT_PRINCIPAL /mapop set</code></p>
<p dir='rtl' align='right'>حيث:</p>
<ul>
<li><code>SPN</code> هو SPN الذي تم إنشاؤه في الخطوة السابقة.</li>
<li><code>delegationUsername</code> هو اسم المستخدم لحساب التفويض المختار.</li>
<li><code>delegationPassword</code> هي كلمة المرو لحساب التفويض المختار.</li>
</ul>
<p dir='rtl' align='right'>استخدم كتلة التعليمات البرمجية التالية كمثال:</p>
<p dir='ltr' align='right'><code>ktpass /out C:\Windows\krb5.keytab /princ http/computer.example.com@EXAMPLE.COM /mapuser delegationUserName /pass pa$$word /crypto all /ptype KRB5_NT_PRINCIPAL /mapop set</code></p>
</li>
<li dir='rtl' align='right'><p>تأكد من تحديد موقع علامة التبويب الرئيسية في ملف تكوين Kerberos. يجب وجود ملف تكوين Kerberos في أحد المسارات التالية:</p>
<ul>
<li>Windows: C:\Windows\krb5.ini</li>
<li>Linux: /etc/krb5.conf</li>
</ul>
<p>قم بإدراج موقع ملف علامة التبويب الرئيسية في الملف krb5.ini أو krb5.conf في سطر باستخدام التنسيق التالي:</p>
<ul>
<li>Windows: default_keytab_name = file: C:\Windows\krb5.keytab</li>
<li>Linux: default_keytab_name=file:/etc/krb5.keytab</li>
</ul>
</li>
</ol>

> <p dir='rtl' align='right'>ملاحظة:‏<br>في حالة عدم وجود تكوين Kerberos، يمكن إنشاء واحد بواسطة مسؤول المجال. للمزيد من المعلومات, راجع <a href="https://links.esri.com/create-kerberos-config-file">إنشاء ملف التكوين Kerberos</a>.</p>