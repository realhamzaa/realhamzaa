# HAMZA ABUSERRIYA

I build web and mobile applications for Arabic-speaking communities. I’m particularly interested in how software can keep working when internet access is unreliable, from checking a household’s aid allocation to recording a sale.

[Selected projects](#selected-projects) · [Engineering notes](#engineering-notes) · [بالعربية](#بالعربية)

## [OHON · Humanitarian aid distribution](https://github.com/realhamzaa/OHON)

**Laravel · PostgreSQL · Arabic and English**

Several collection centres can share one local server. At the distribution desk, staff can check earlier deliveries, see the remaining quantity and issue a receipt. A manager can review exceptions without losing the original record.

[![OHON demonstration showing a fictional household and the two shelter kits it can collect](https://raw.githubusercontent.com/realhamzaa/OHON/master/docs/screenshots/distribution.png)](https://github.com/realhamzaa/OHON#run-the-demo)

[Run the local demo](https://github.com/realhamzaa/OHON#run-the-demo) · [Inspect the handover logic](https://github.com/realhamzaa/OHON/blob/master/app/Modules/Distribution/Services/DistributionService.php) · [Read the tests](https://github.com/realhamzaa/OHON/blob/master/tests/Feature/DistributionTest.php)

## Selected projects

| Project | What you can explore | Built with |
| --- | --- | --- |
| [QBook Campus](https://github.com/realhamzaa/QBook-Campus) | Find a university course, browse its material and follow a publisher upload. | Next.js, TypeScript, MySQL, R2 |
| [Hyper Market](https://github.com/realhamzaa/Hyper-Market-POS) | Follow a basket through checkout, a stock update and a refund on a local device. | Flutter, Provider, SQLite |
| [QPay Demo](https://github.com/realhamzaa/QPay-Demo) | Trace a fictional wallet registration through validation and administrative review. | PHP, MySQL, JavaScript |
| [Hot Shark](https://github.com/realhamzaa/Hot-Shark) | See how a bilingual Telegram bot schedules notifications and handles unavailable data sources. | Python, FastAPI, SQLAlchemy |

## Engineering notes

**What if a sale stops halfway through?** [Hyper Market](https://github.com/realhamzaa/Hyper-Market-POS/blob/main/lib/providers/invoice_provider.dart) writes the receipt and its items in separate steps. In [Hyper Pro](https://github.com/realhamzaa/hyperPro/blob/main/lib/database/daos/sales_dao.dart), a Drift transaction keeps those writes together.

**How does course search change across stacks?** Compare the [PHP search endpoint](https://github.com/realhamzaa/QBook-Web/blob/main/api/search.php) with the [Next.js route](https://github.com/realhamzaa/QBook-Campus/blob/main/app/api/search/route.ts). Both turn a student's query into a list of approved courses.

## بالعربية

أطوّر تطبيقات ويب وهاتف للمستخدمين الناطقين بالعربية. أهتم خصوصًا باستمرار العمل عند ضعف الاتصال بالإنترنت، من تسليم المساعدات عبر شبكة محلية إلى تسجيل المبيعات على جهاز المتجر.

يمكنك البدء من [دليل نظام توزيع المساعدات](https://github.com/realhamzaa/OHON/blob/master/README.ar.md)، أو استعراض [مكتبة المساقات الجامعية](https://github.com/realhamzaa/QBook-Campus) و[مشروع نقطة البيع](https://github.com/realhamzaa/Hyper-Market-POS).
