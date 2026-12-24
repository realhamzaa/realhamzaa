# HAMZA ABUSERRIYA

I build software for Arabic-speaking communities. My projects explore how field teams can work with limited connectivity, how students find course materials and how people keep track of payments.

[Selected projects](#selected-projects) · [Engineering notes](#engineering-notes) · [بالعربية](#بالعربية)

## [OHON · Humanitarian aid distribution](https://github.com/realhamzaa/OHON)

**Laravel · PostgreSQL · Arabic and English**

Several collection centres can share one local server. At the distribution desk, staff can check earlier deliveries, see the remaining quantity and issue a receipt. A manager can review exceptions without losing the original record.

[![OHON demonstration showing a fictional household and the two shelter kits it can collect](https://raw.githubusercontent.com/realhamzaa/OHON/master/docs/screenshots/distribution.png)](https://github.com/realhamzaa/OHON#run-the-demo)

[Run the local demo](https://github.com/realhamzaa/OHON#run-the-demo) · [Inspect the handover logic](https://github.com/realhamzaa/OHON/blob/master/app/Modules/Distribution/Services/DistributionService.php) · [Read the tests](https://github.com/realhamzaa/OHON/blob/master/tests/Feature/DistributionTest.php)

## Selected projects

| Project | What you can explore | Built with |
| --- | --- | --- |
| [QPay Demo](https://github.com/realhamzaa/QPay-Demo) | Follow a fictional wallet registration from the first form to administrative review. | PHP, MySQL, JavaScript |
| [QBook Campus](https://github.com/realhamzaa/QBook-Campus) | Search university courses and follow a publisher upload from the browser to object storage. | Next.js, TypeScript, MySQL, R2 |

## Engineering notes

**How do centres check earlier deliveries?** OHON uses [assistance history](https://github.com/realhamzaa/OHON/blob/master/app/Modules/Distribution/Services/AssistanceHistory.php) to account for changes in household membership when reviewing previous aid.

**What happens to a search query?** The [QBook search route](https://github.com/realhamzaa/QBook-Campus/blob/main/app/api/search/route.ts) returns up to 20 approved courses in alphabetical order. An empty query returns an empty list.

## بالعربية

أطوّر تطبيقات تخدم المستخدمين الناطقين بالعربية. يتصدّر المعرض [نظام توزيع المساعدات](https://github.com/realhamzaa/OHON/blob/master/README.ar.md) الذي يتيح لفرق التوزيع العمل عبر شبكة محلية عند ضعف الإنترنت.

ومن مشاريعي أيضًا [نموذج المحفظة الإلكترونية](https://github.com/realhamzaa/QPay-Demo) و[مكتبة المساقات الجامعية](https://github.com/realhamzaa/QBook-Campus).
