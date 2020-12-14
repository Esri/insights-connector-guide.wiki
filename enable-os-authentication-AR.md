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
<li dir='rtl' align='right'قم بإنشاء <a href="https://links.esri.com/microsoft-spn">اسم الخدمة الأساسي (SPN)</a> على جهاز ArcGIS Server باستخدام الأمر التالي: </li>

<p dir='ltr' align='right'><code>setspn -s http/ computerName userName</code></p>

<p dir='rtl' align='right'>حيث:</p>
<ul dir='rtl' align='right'>><li><code>computerName</code> هو اسم المجال المؤهل بالكامل (FQDN) من جهاز ArcGIS Server (على سبيل المثال، servername.domain.com)</li>
<li><code>userName</code> هو اسم مستخدم المجال الذي تم إنشاؤه بأذونات التفويض.</li>
</ul>
<p dir='rtl' align='right'>لاحظ SPN للخطوات اللاحقة.</p>
</li>
<li></li>
<li></li>
<li></li>
</ol>

<p dir='rtl' align='right'></p>

<p dir='rtl' align='right'></p>

<p dir='rtl' align='right'></p>

<p dir='rtl' align='right'></p>






