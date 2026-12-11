# ⚡ خلّي الـ App بتاعك سريع: الـ Toolkit كامل للـ Vibe Coders

<p align="center">
  <a href="#prompt"><img src="https://img.shields.io/badge/%E2%9A%A1%20GET%20THE%20PROMPT-COPY%20%26%20PASTE-F97316?style=for-the-badge" alt="خد الـ Prompt على طول" height="44"></a>
  <a href="#fill"><img src="https://img.shields.io/badge/%F0%9F%93%9D%20FILL%20YOUR%20DETAILS-APP%20%C2%B7%20STACK%20%C2%B7%20DATABASE-2563EB?style=for-the-badge" alt="املا بياناتك" height="44"></a>
</p>

<p align="center"><b>👆 دوس على الزرار البرتقاني وهتروح للـ Prompt على طول — املا الخانات والصقه في Claude.</b></p>

الـ App اللي اتعمل بالـ vibe coding بيشتغل… بس بطيء، والناس بتقفله وتمشي قبل ما تشوف هو بيعمل إيه.
الخبر الحلو إن أغلب البطء ده بييجي من نفس الـ ١٥ غلطة، وClaude يقدر يصلّحهم لو قلتله بالظبط يدوّر على إيه.

هنا هتلاقي **الـ ١٥ Prompt اللي في الريل**، كل واحد معاه شرح بيعمل إيه وامتى تستخدمه، وفي الآخر **الـ Checklist الكاملة (٣١ نقطة)** هدية.

> 💡 انسخ الـ Prompt زي ما هو، وغيّر بس الحاجات اللي بين `[ ]`.

---

## 🔌 الأول: جهّز Claude يشوف الكود بتاعك

1. افتح المشروع في **Claude Code** (من الـ Terminal أو VS Code أو Cursor)، أو ارفع الملفات في مشروع على claude.ai.
2. اعمل **commit** للكود قبل ما تبدأ، عشان لو حاجة باظت ترجع بضغطة.
3. قيس السرعة دلوقتي بـ **Lighthouse** (في Chrome: F12 ← Lighthouse ← Analyze) واكتب الرقم، عشان تقارن بعدين.

شرح Claude Code الرسمي: https://docs.claude.com/en/docs/claude-code/overview

---

<a id="fill"></a>

## 📝 املا بياناتك الأول (مرة واحدة بس)

كل الـ Prompts اللي تحت بتستخدم نفس الخانات دي، فاملاها مرة واحدة وانسخها في كل مكان.

| الخانة | تكتب فيها إيه | مثال |
|---|---|---|
| `[APP NAME]` | اسم الـ App | Serenoil Store |
| `[APP TYPE]` | الـ App بيعمل إيه | متجر أونلاين / CRM / Dashboard |
| `[TECH STACK]` | اتبنى بإيه | Next.js + Tailwind |
| `[DATABASE]` | الداتابيز | Supabase (Postgres) |
| `[HOSTING]` | مرفوع فين | Vercel / Netlify |
| `[SLOW PAGES]` | الصفحات اللي حاسس إنها بطيئة | صفحة المنتجات، الـ Checkout |
| `[USERS DEVICES]` | الناس بتفتحه من إيه | موبايلات Android متوسطة على نت 4G |

<a id="prompt"></a>

### ⚡ Prompt واحد شامل — املا والصق

ده بيعمل الـ ١٥ نقطة مرة واحدة: يفحص الأول، يرتّب حسب الأهمية، وبعدين يصلّح واحدة واحدة.

```
Here are my details:
- App name: [APP NAME]
- App type: [APP TYPE]
- Tech stack: [TECH STACK]
- Database: [DATABASE]
- Hosting: [HOSTING]
- Pages that feel slow: [SLOW PAGES]
- My users mostly use: [USERS DEVICES]

I don't want my vibe-coded app to feel slow and lose users. Audit the whole codebase for performance, then fix it.

Step 1 — Audit only (no edits yet). Check every item below and give me a table: item | found where (file:line) | impact (high/medium/low) | effort | fix plan.
1. Skeleton loading screens instead of blank screens or spinners
2. Images served as WebP/AVIF with correct sizes
3. Duplicate API calls (same request fired more than once)
4. Debounce on search and autocomplete inputs
5. Pagination on API results and long lists
6. Slow tasks (emails, PDFs, image processing, AI calls) moved to a background job queue
7. N+1 database queries
8. Caching for frequently read data (Redis or the platform cache)
9. AI responses streamed token by token
10. Optimistic UI updates (update the UI before the server responds, roll back on error)
11. Lazy-loading for images below the fold
12. Independent requests run in parallel instead of one after another
13. Database indexes for the most common queries
14. Queries selecting only the columns they need (no SELECT *)
15. How the app behaves on slow phones and slow networks

Step 2 — Wait for my OK, then fix the high-impact / low-effort items first, one item per commit.
Rules: do not change features or the design, do not touch the production database or deploy anything, show me the diff for each fix, and tell me how to measure the improvement before and after.
```

**بيعمل إيه؟** بيخلّي Claude يعمل كشف كامل للـ App ويديك جدول بالمشاكل مترتبة حسب تأثيرها، ومش بيغيّر حاجة غير لما توافق.

---

## 💬 الـ Prompts خطوة بخطوة

## 🦴 1. Skeleton loading بدل الشاشة الفاضية
استخدمه لما الصفحة تفضل بيضا أو فيها spinner لحد ما الداتا توصل.

```
In [APP NAME] ([TECH STACK]), find every page and component that shows a blank screen or a spinner while data loads, starting with [SLOW PAGES].
Replace them with skeleton loading screens that match the final layout (same sizes, so nothing jumps when the real content appears).
Make one reusable Skeleton component, keep the current design, and list every file you changed.
```
**بيعمل إيه؟** المستخدم يشوف شكل الصفحة على طول بدل الفراغ، فيحس إن الـ App أسرع حتى لو الداتا لسه جاية.

---

## 🖼️ 2. الصور WebP أو AVIF
استخدمه لو عندك صور كتير (منتجات، بانرات، صور بروفايل).

```
Audit all images in [APP NAME] ([TECH STACK], hosted on [HOSTING]).
Serve them as WebP or AVIF with a fallback, at the right size for each screen (responsive srcset), with width and height set so the layout doesn't shift.
Use the framework's built-in image optimisation if it has one. Show me a before/after table of the biggest images and their file sizes.
```
**بيعمل إيه؟** الصور بتصغر غالبًا للنص أو أقل، والصفحة بتفتح أسرع خصوصًا على الموبايل.

---

## 🔁 3. امنع الـ API calls المتكررة
استخدمه لو حاسس إن الداتابيز أو الـ API بيتضرب أكتر من اللازم.

```
Find places in [APP NAME] where the same API request is sent more than once for the same data (for example the same user or settings fetched by several components on one page, or effects that run twice).
Fix it with request de-duplication and shared caching (for example React Query / SWR, or one fetch passed down as props), whichever fits [TECH STACK].
Show me which requests were duplicated and how many calls each page makes before and after.
```
**بيعمل إيه؟** بدل ما الصفحة تطلب نفس الحاجة ٣ مرات، بتطلبها مرة واحدة وكل الأجزاء تستخدمها.

---

## ⌨️ 4. Debounce للبحث والـ autocomplete
استخدمه لو عندك خانة بحث بتبعت طلب مع كل حرف.

```
Find every search box, filter and autocomplete input in [APP NAME].
Add a debounce of about 300 ms so a request is sent only after the user stops typing, cancel outdated requests, and ignore results that arrive out of order.
Keep the input itself instant (typing must never lag).
```
**بيعمل إيه؟** لو حد كتب كلمة من ١٠ حروف، بدل ١٠ طلبات بيتبعت طلب واحد.

---

## 📄 5. قسّم النتايج صفحات (Pagination)
استخدمه لو فيه صفحة بتحمّل كل المنتجات أو كل الطلبات مرة واحدة.

```
Find every API endpoint and query in [APP NAME] that returns a full list without a limit (products, orders, users, messages…).
Add pagination (cursor-based where possible) with a sensible default page size, and update the UI to use "load more" or infinite scroll.
Use [DATABASE] features for this, and make sure sorting stays stable between pages.
```
**بيعمل إيه؟** بدل ما تحمّل ٥٠٠٠ صف، بتحمّل ٢٠ والباقي لما المستخدم يحتاجه.

---

## 🧺 6. المهام التقيلة في الخلفية (Background jobs)
استخدمه لو فيه زرار بيستنى كتير (Export PDF، إرسال إيميلات، معالجة صور، طلب AI طويل).

```
Find any request in [APP NAME] that makes the user wait for slow work: sending emails, generating PDFs or reports, resizing images, calling AI, syncing with other APIs.
Move that work to a background job queue that fits [TECH STACK] and [HOSTING], return to the user right away, and show the job status (queued / running / done / failed).
Add retries for failed jobs. Explain the option you picked and why.
```
**بيعمل إيه؟** المستخدم يدوس الزرار ويكمّل شغله، والشغل التقيل يخلص لوحده ويوصله إشعار.

---

## 🐢 7. صلّح الـ N+1 queries
دي أشهر سبب للبطء في الـ Apps اللي اتعملت بالـ AI.

```
Find N+1 query problems in [APP NAME] (a list is loaded, then one more query runs for each item, for example posts and then the author of each post).
Rewrite them as a single query with joins / includes, or one batched query, using [DATABASE].
For each one show me: the file, how many queries it ran before for 50 items, and how many it runs now.
```
**بيعمل إيه؟** بدل ٥١ query لـ ٥٠ بوست، بتبقى query واحدة.

---

## 🧠 8. Cache للداتا اللي بتتطلب كتير
استخدمه للحاجات اللي بتتقري كتير ونادرًا ما بتتغير (الأقسام، الإعدادات، المنتجات الأكثر مبيعًا).

```
Find data in [APP NAME] that is read often but changes rarely.
Cache it with Redis or the caching that [HOSTING] already gives me (pick the simplest one that works), with a clear expiry time and cache invalidation when the data changes.
Never cache private per-user data in a shared cache. List what you cached, the expiry, and when it gets cleared.
```
**بيعمل إيه؟** الطلبات المتكررة بتترد من الذاكرة في ملي ثواني بدل ما تروح للداتابيز كل مرة.

---

## 💬 9. ردود الـ AI تظهر كلمة كلمة (Streaming)
استخدمه لو الـ App فيه شات أو أي ميزة AI بتستنى الرد كله.

```
Find every place in [APP NAME] that calls an AI model and waits for the full response before showing anything.
Switch it to streaming so the answer appears token by token, with a stop button, and handle errors and network drops in the middle of a stream.
Keep the API key on the server only.
```
**بيعمل إيه؟** أول كلمة بتظهر في أقل من ثانية بدل ما المستخدم يستنى ١٠ ثواني قدام شاشة فاضية.

---

## ❤️ 10. حدّث الـ UI قبل ما السيرفر يرد (Optimistic UI)
استخدمه للحاجات السريعة: Like، Save، إضافة للسلة، تعديل خانة.

```
In [APP NAME], find small user actions (like, save, add to cart, toggle, rename) that wait for the server before updating the screen.
Make them optimistic: update the UI immediately, send the request in the background, and roll back with a clear message if it fails.
Prevent double-clicks from sending the action twice.
```
**بيعمل إيه؟** الـ Like بيتسجل على الشاشة فورًا، فالـ App يحسسك إنه سريع جدًا.

---

## 🖼️ 11. Lazy load للصور اللي تحت
استخدمه في الصفحات الطويلة اللي فيها صور كتير.

```
In [APP NAME], lazy-load every image and heavy embed (videos, maps, iframes) that is below the first screen, and keep the first visible image loading with high priority.
Reserve their space so the page doesn't jump while scrolling. Check [SLOW PAGES] first.
```
**بيعمل إيه؟** الصفحة بتحمّل اللي ظاهر بس، والباقي بيتحمّل وانت نازل.

---

## 🛣️ 12. الطلبات المستقلة تشتغل مع بعض
استخدمه لو صفحة بتجيب كذا حاجة ورا بعض.

```
Find code in [APP NAME] where independent requests or queries run one after another (await, then await, then await) even though none needs the result of the other.
Run them in parallel (for example Promise.all or Promise.allSettled), keep proper error handling, and show me the time saved on [SLOW PAGES].
```
**بيعمل إيه؟** لو عندك ٣ طلبات كل واحد ثانية، بدل ٣ ثواني بتاخد ثانية واحدة.

---

## 🗂️ 13. Indexes للداتابيز
استخدمه لو البحث أو الفلترة بقت بطيئة لما الداتا كترت.

```
Look at the queries [APP NAME] runs most often on [DATABASE] (filters, WHERE, ORDER BY, JOIN columns, foreign keys).
Suggest the indexes they need, as a migration file. Explain each index in one line, and do not add indexes that won't be used.
Do not run the migration on production. Tell me how to check the query plan (EXPLAIN ANALYZE) before and after.
```
**بيعمل إيه؟** الداتابيز بتقفز على الصف المطلوب بدل ما تقرا الجدول كله.

---

## ✂️ 14. هات الـ columns اللي محتاجها بس
استخدمه لو الـ API بيرجّع داتا أكتر بكتير من اللي بتتعرض.

```
Find queries in [APP NAME] that use SELECT * or return whole rows when the screen only needs a few fields.
Change them to select only the needed columns, and make sure no private fields (password hashes, tokens, internal notes) are sent to the browser.
Show me the response size before and after for the biggest endpoints.
```
**بيعمل إيه؟** الرد بيبقى أخف وأسرع، وكمان أأمن لأن الداتا الحساسة مبتطلعش برّه.

---

## 📱 15. جرّب على موبايلات ونت بطيء
اعمله في الآخر عشان تتأكد إن كل اللي فات اشتغل.

```
Help me test [APP NAME] the way my real users use it: [USERS DEVICES].
Give me a step-by-step test plan using Chrome DevTools (CPU throttling 4x, Slow 4G) and Lighthouse mobile for [SLOW PAGES], with the numbers to record (LCP, INP, CLS, total page weight).
Then read my results and tell me the next 3 fixes with the biggest impact.
```
**بيعمل إيه؟** بتشوف الـ App زي ما الناس شايفاه فعلًا، مش زي ما بيبان على اللابتوب بتاعك والنت السريع.

---

## 🇪🇬 تقدر تكتبله بالمصري كمان

```
يا Claude، الـ App بتاعي اسمه [اسم الـ App] ومعمول بـ [التكنولوجيا].
مش عايزه يبقى بطيء والناس تقفله وتمشي.
افحص الكود كله وقولّي إيه اللي مبطّأه، في جدول فيه: المشكلة، مكانها في أنهي ملف، تأثيرها كبير ولا صغير، وهتصلحها إزاي.
ما تغيّرش حاجة غير لما أوافق، وابدأ بالحاجات اللي تأثيرها كبير وسهلة.
```

---

## 🎁 هدية: الـ Checklist الكاملة (٣١ نقطة)

الـ ١٥ اللي فوق هما الأهم. دي القايمة كاملة لو عايز تروح أبعد. ابعتها لـ Claude وقوله: «افحص الـ App على القايمة دي وقولّي إيه الناقص».

```
Audit [APP NAME] against this performance checklist. For each item answer: done / missing / not relevant, with the file and a one-line fix.

1. Skeleton loading screens
2. Images in WebP or AVIF
3. No duplicate API calls
4. Debounced search and autocomplete
5. Paginated API results
6. Static files served through a CDN
7. Slow tasks in a background job queue
8. No N+1 queries
9. Brotli or Gzip compression
10. Frequently read data cached (e.g. Redis)
11. Unused dependencies removed
12. Timeouts on external API calls
13. AI responses streamed token by token
14. Optimistic UI updates
15. Lazy-loaded images below the fold
16. Independent requests run in parallel
17. Database indexes for common queries
18. Slow backend requests traced (e.g. OpenTelemetry)
19. Servers placed close to the database
20. Pages rendered on the server or at build time
21. Third-party scripts loaded after the page
22. JavaScript split by page
23. Long lists virtualized
24. Only needed columns selected
25. Database connection pooling
26. No unnecessary re-renders
27. Browser caching for static files
28. Load balancing across app instances (if traffic needs it)
29. Self-hosted fonts with few font weights
30. Real-user speed tracked with a monitoring tool
31. Tested on slow phones and slow networks
```

---

## ⚠️ نصايح مهمة

- **اعمل commit قبل كل تعديل**، وخلّي Claude يصلّح نقطة واحدة في كل مرة عشان لو حاجة باظت تعرف السبب.
- **ما تخليهوش يلمس الـ production**: لا migration على الداتابيز الحقيقية ولا deploy غير لما تراجع بنفسك.
- **قيس قبل وبعد** بـ Lighthouse، ومن غير أرقام إنت مش عارف إذا كان التعديل فادك ولا لأ.
- **مش كل نقطة لازمة**: الـ Load balancing والـ Redis مثلًا محتاجهم لما يبقى عندك ناس كتير، مش في أول يوم.
- **لو هتصوّر الشاشة**، اخفي الـ API keys وأي داتا حقيقية للعملاء.

## 🚀 الخلاصة

| قبل | بعد |
|---|---|
| شاشة بيضا لحد ما الداتا توصل | Skeleton بيظهر فورًا |
| الصفحة بتعمل عشرات الـ queries | query واحدة سريعة بـ index |
| زرار Export بيعلّق الـ App | الشغل التقيل بيخلص في الخلفية |
| الـ App حلو على اللابتوب بس | سريع على موبايل عادي ونت 4G |

---
لو استفدت، تابعني عشان فيه Prompts وأتمتة أكتر جاية 🔥

**Steven Ayman — Vida AI**
