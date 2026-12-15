# مرجع Cloudflare Agents SDK، Think، مهارت‌ها (Agent Skills) و Harnessها

> **وضعیت سند:** تصویر لحظه‌ای (snapshot) از مستندات رسمی در تاریخ **2026-12-15 (UTC)**.
> نسخه‌های منتشرشده روی npm در همان تاریخ: `agents@0.36.2` (2026-12-14)، `@cloudflare/think@0.25.2` (2026-12-10)، `@earendil-works/pi-durable@1.10.0` (2026-12-11)، `@opencode/sdk@2.5.1` (2026-12-09)، `@cloudflare/computer@0.11.5`، `@cloudflare/codemode@0.5.9`.
> این پلتفرم به‌سرعت تغییر می‌کند؛ بخش مهمی از Harnessها و قابلیت‌های تازهٔ پوشش‌داده‌شده در این سند برچسب **Experimental / Pre-1.0** دارند. قبل از تصمیم نهایی، [نمایه `llms.txt`](https://developers.cloudflare.com/agents/llms.txt) و [Changelog](https://developers.cloudflare.com/changelog/) را دوباره بررسی کنید.
> **توجه به اصطلاحات:** در ادامه «مهارت» = **Agent Skills** (فایل `SKILL.md`) و «Harness» = حلقهٔ عامل (agent loop) که مدل، ابزارها، حافظه و بازیابی را اداره می‌کند. **Think** یک محصول/هارنس رسمی Cloudflare با پکیج `@cloudflare/think` است، نه «قابلیت تفکر مدل».

---

## 0. خلاصه اجرایی (TL;DR)

| اگر می‌خواهید… | بهترین انتخاب | چرا (یک‌خطی) |
| --- | --- | --- |
| عامل جدید با تمرکز بر دوام (production-minded) بسازید | **Pi / `PiHarness`** | تنها گزینه‌ای که رسماً «از اینجا شروع کنید» نامیده شده؛ بازیابی خودکار 🟢 + پشتیبانی کامل Cloudflare Computer 🟢 |
| ساخت سریع چت‌بات با حافظه، جستجو، زیرعامل و پیام‌رسان | **Think** (`@cloudflare/think`) | یک subclass ساده، چرخهٔ چت، جلسات، compaction، FTS5 و Skills را آماده می‌کند |
| همان موتور Think ولی به‌شکل Lifecycle capability | **`ThinkHarness`** (`agents/harness/think`) | همان موتور durable chat + رابط هارنس مشترک + Code Mode (Experimental، جایگزین `AiSdkHarness`) |
| Claude Code / Codex را با پلاگین‌های بومی اجرا کنید | **`ContainerHarness`** + `claudeCode()` / `codex()` | CLI در Container، نشست و کلیدها در Durable Object؛ ولی از دست رفتن Container یعنی شکست/تکرار turn |
| TypeScript Hooks API، استقرار روی چند پلتفرم | **Flue** (غیررسمی، بهترین گزینهٔ شخص‌ثالثِ مستندشده) | ساخته‌شده روی Pi، هدف رسمی Cloudflare، بازیابی 🟢 و Computer 🟢 |
| اکوسیستم پلاگین OpenCode | **OpenCode 2** + `OpenCodeHarness` | آداپتور داخل SDK است، ولی دوام و Workspace زرد/نمونه‌پلاگین |
| حداکثر کنترل بر فرمت پیام/مدل/پروتکل | **Build your own harness** | Sessions + Streams + Tasks / `HarnessStore`؛ تمام بار دوام بر عهده شماست |

**نکته کلیدی:** «رسمی / غیررسمی» در اسناد Cloudflare یک برچسب رسمی نیست؛ در این سند منظور از **رسمی** = کد/مستندات نگهداری‌شده توسط Cloudflare در `cloudflare/agents` و `developers.cloudflare.com` است، و **غیررسمی** = هارنس‌های متنباز/تجاری شخص ثالث که Cloudflare برای آنها آداپتور یا صفحه مقایسه ارائه کرده است.

---

## 1. نقشه مستندات رسمی

### 1.1 منابع مستنداتی و مزایا/معایب هرکدام

| منبع | لینک | پوشش | مزایا | معایب / هشدار |
| --- | --- | --- | --- | --- |
| **نمایه ماشینخوان `llms.txt`** | [agents/llms.txt](https://developers.cloudflare.com/agents/llms.txt) | فهرست کامل همه صفحات Agents با توضیح یک‌خطی | کامل‌ترین نقطه ورود برای عامل‌ها؛ همیشه به‌روز؛ لینک نسخه `index.md` هر صفحه | فقط فهرست و توضیح است، کد/جزئیات ندارد؛ 5 chunk دارد و باید تا انتها خوانده شود |
| **صفحات Markdown (`index.md` / هدر `Accept: text/markdown`)** | مثلاً [Harnesses](https://developers.cloudflare.com/agents/harnesses/index.md) | متن کامل + مثال‌های JS/TS + تنظیمات Wrangler | دقیق، قابل‌جستجو، مناسب RAG و خواندن توسط مدل | گاهی از نسخه پکیج عقب‌ترند (مثلاً صفحه [Build your own](https://developers.cloudflare.com/agents/harnesses/build-your-own/) هنوز به `AiSdkHarness` اشاره می‌کند که در `agents@0.35.0` حذف شد) |
| **سایت HTML مستندات** | [developers.cloudflare.com/agents/](https://developers.cloudflare.com/agents/) | همان محتوا + ناوبری، تب‌های npm/yarn/pnpm/bun، OG diagrams | خوانایی بالا برای انسان، نسخه‌های JS/TS کنار هم | برای عامل‌ها پر از نویز UI؛ «Copy as Markdown» ترجیح دارد |
| **مخزن `cloudflare/agents`** | [GitHub](https://github.com/cloudflare/agents) | README، پکیج‌ها، `docs/think/index.md`، `docs/agents/*`، 30+ مثال | منبع حقیقت برای APIهای تازه/آزمایشی؛ مثال‌های کامل (`computer-skills`, `r2-skills`, `harnesses/*`) | مستندات داخل ریپو الزاماً با سایت همزمان نیست؛ برخی لینک‌ها به شاخه `main` و در حال تغییرند |
| **مخزن `cloudflare/skills`** | [GitHub](https://github.com/cloudflare/skills) | کاتالوگ Agent Skills مخصوص پلتفرم Cloudflare + MCP server | قابل نصب مستقیم در Claude Code / Codex / Cursor / Copilot / Pi / OpenCode | برخی لینک‌های درون `agents-sdk/SKILL.md` به ساختار قدیمی URLها اشاره دارند؛ خودش توصیه می‌کند «retrieval over pre-training» |
| **Changelog + Release Notes** | [Changelog](https://developers.cloudflare.com/changelog/), [agents@0.35.0](https://github.com/cloudflare/agents/releases/tag/agents%400.35.0) | تغییرات شکننده، نسخه‌ها، مهاجرت‌ها | تنها جای قابل‌اعتماد برای تشخیص API حذفشده و مهاجرت‌های یک‌طرفه | پراکنده؛ خبری از آموزش گام‌به‌گام نیست |
| **مقاله وبلاگ Project Think** | [blog.cloudflare.com/project-think](https://blog.cloudflare.com/project-think/) | فلسفه معماری، «execution ladder»، fibers، sub-agents | بهترین توضیح «چرا» پشت Think | مربوط به معرفی اولیه (آوریل 2026)؛ جزئیات API ممکن است تغییر کرده باشد |
| **Issueهای مهاجرت و ارتقا** | [#3556 Think on ThinkHarness](https://github.com/cloudflare/agents/issues/3556) | تاریخچهٔ انتقال Think به ThinkHarness و مهاجرت داده‌ها | وضعیت گزارش‌شدهٔ کارهای باقی‌مانده و ارتقا | سند طراحی داخلی است، نه مستند رسمی پایدار |

### 1.2 نقشه موضوعی صفحات کلیدی

| دسته | صفحات مهم | برای چه کاری |
| --- | --- | --- |
| شروع | [Getting started](https://developers.cloudflare.com/agents/getting-started/), [Quick start](https://developers.cloudflare.com/agents/getting-started/quick-start/), [Add to existing project](https://developers.cloudflare.com/agents/getting-started/add-to-existing-project/) | ساخت نخستین Durable Agent و افزودن SDK به پروژه موجود |
| مفاهیم | [What are agents](https://developers.cloudflare.com/agents/concepts/what-are-agents/), [Harness](https://developers.cloudflare.com/agents/concepts/harness/), [Agent Skills](https://developers.cloudflare.com/agents/concepts/agent-skills/), [Tools](https://developers.cloudflare.com/agents/concepts/tools/), [Agentic patterns](https://developers.cloudflare.com/agents/concepts/agentic-patterns/) | درک حلقه عامل، مهارت‌ها، حافظه و الگوهای عامل‌محور |
| Runtime و API عامل | [Runtime](https://developers.cloudflare.com/agents/runtime/), [Lifecycle](https://developers.cloudflare.com/agents/runtime/lifecycle/), [Capabilities](https://developers.cloudflare.com/agents/runtime/capabilities/), [Agent APIs](https://developers.cloudflare.com/agents/runtime/agents-api/), [State](https://developers.cloudflare.com/agents/runtime/lifecycle/state/), [Routing](https://developers.cloudflare.com/agents/runtime/communication/routing/), [Callable methods](https://developers.cloudflare.com/agents/runtime/lifecycle/callable-methods/), [WebSockets](https://developers.cloudflare.com/agents/runtime/communication/websockets/), [Observability](https://developers.cloudflare.com/agents/runtime/operations/observability/) | ساخت Agent بدون Harness یا افزودن قابلیت‌های اجرایی |
| دوام و اجرا | [Schedule tasks](https://developers.cloudflare.com/agents/runtime/execution/schedule-tasks/), [Workflows](https://developers.cloudflare.com/agents/runtime/execution/run-workflows/), [Durable execution](https://developers.cloudflare.com/agents/runtime/execution/durable-execution/), [Queue](https://developers.cloudflare.com/agents/runtime/execution/queue-tasks/), [Retries](https://developers.cloudflare.com/agents/runtime/execution/retries/) | اجرای زمان‌بندی‌شده، چندمرحله‌ای، صف و تلاش مجدد |
| کانال‌ها | [Chat agents](https://developers.cloudflare.com/agents/communication-channels/chat/chat-agents/), [Client SDK](https://developers.cloudflare.com/agents/communication-channels/chat/client-sdk/), [Email](https://developers.cloudflare.com/agents/communication-channels/email/), [Voice](https://developers.cloudflare.com/agents/communication-channels/voice/), [Webhooks](https://developers.cloudflare.com/agents/communication-channels/webhooks/) | اتصال به UI، ایمیل، صوت و webhook |
| ابزارها | [Tools](https://developers.cloudflare.com/agents/tools/), [File system/Computer](https://developers.cloudflare.com/agents/tools/filesystem/), [Sandbox](https://developers.cloudflare.com/agents/tools/sandbox/), [Browser](https://developers.cloudflare.com/agents/tools/browser/), [Web search](https://developers.cloudflare.com/agents/tools/web-search/), [Web fetch](https://developers.cloudflare.com/agents/tools/web-fetch/), [AI Search](https://developers.cloudflare.com/agents/tools/ai-search/), [Code Mode](https://developers.cloudflare.com/agents/tools/codemode/), [Skills tools](https://developers.cloudflare.com/agents/tools/skills/), [Payments](https://developers.cloudflare.com/agents/tools/payments/) | فراهم‌کردن ابزارهای فایل، وب، کد، مرورگر و پرداخت |
| مدل‌ها و MCP | [Models](https://developers.cloudflare.com/agents/models/), [AI SDK](https://developers.cloudflare.com/agents/models/ai-sdk/), [Pi AI](https://developers.cloudflare.com/agents/models/pi-ai/), [MCP client](https://developers.cloudflare.com/agents/model-context-protocol/apis/client-api/), [MCP server](https://developers.cloudflare.com/agents/model-context-protocol/apis/handler-api/), [MCP transport](https://developers.cloudflare.com/agents/model-context-protocol/protocol/transport/) | اتصال مدل‌ها و ساخت/مصرف سرورهای MCP |
| مثال‌ها و محدودیت‌ها | [مخزن مثال‌ها](https://github.com/cloudflare/agents/tree/main/examples), [Platform limits](https://developers.cloudflare.com/agents/platform/limits/) | الگوهای آماده و سقف‌های همزمانی، ذخیره‌سازی و زمان اجرا |

برای وضعیت پایدار/آزمایشی هر capability، همیشه صفحه [Runtime](https://developers.cloudflare.com/agents/runtime/) و Changelog را نیز بررسی کنید؛ وضعیت APIهای experimental ممکن است بین انتشارها تغییر کند.

### 1.3 مستندات Think (زیرمجموعه Harnesses)

فهرست کامل در `llms.txt`؛ مهم‌ترین موارد:

[Think](https://developers.cloudflare.com/agents/harnesses/think/) · [Getting started](https://developers.cloudflare.com/agents/harnesses/think/getting-started/) · [Configuration](https://developers.cloudflare.com/agents/harnesses/think/configuration/) · [Context](https://developers.cloudflare.com/agents/harnesses/think/context/) · [Tools](https://developers.cloudflare.com/agents/harnesses/think/tools/) · [Lifecycle hooks](https://developers.cloudflare.com/agents/harnesses/think/lifecycle-hooks/) · [Sessions](https://developers.cloudflare.com/agents/harnesses/think/sessions/) · [Durable recovery](https://developers.cloudflare.com/agents/harnesses/think/recovery/) · [Programmatic submissions](https://developers.cloudflare.com/agents/harnesses/think/programmatic-submissions/) · [Sub-agent RPC](https://developers.cloudflare.com/agents/harnesses/think/sub-agents/) · [Client tools](https://developers.cloudflare.com/agents/harnesses/think/client-tools/) · [Actions](https://developers.cloudflare.com/agents/harnesses/think/actions/) · [Channels](https://developers.cloudflare.com/agents/harnesses/think/channels/) · [Messengers](https://developers.cloudflare.com/agents/harnesses/think/messengers/) · [Scheduled tasks](https://developers.cloudflare.com/agents/harnesses/think/scheduled-tasks/) · [Workflows](https://developers.cloudflare.com/agents/harnesses/think/workflows/) · [مستندات داخل ریپو](https://github.com/cloudflare/agents/blob/main/docs/think/index.md)

**مزایا:** پوشش بسیار کامل (۱۶ صفحه)، مثال سرور/کلاینت/Tracing، جدول مقایسه با `AIChatAgent`.
**معایب:** برچسب Experimental؛ صفحه فعلی Quick Start نمونه نصب `ai@^7` / `@ai-sdk/react@^4` را نشان می‌دهد در حالی که [Changelog مورخ 2026-07-23](https://developers.cloudflare.com/changelog/post/2026-07-23-ai-sdk-v6-v7-support/) از پشتیبانی `ai@^6 || ^7` می‌گوید ⇒ حتماً نسخه پکیج نصبشده را ملاک بگیرید.

### 1.4 تغییرات شکننده‌ای که مستندات را تحت تأثیر قرار می‌دهد

| تاریخ | تغییر | اثر عملی |
| --- | --- | --- |
| 2026-10-29 | [Agent Skills تبدیل به فایل شدند](https://developers.cloudflare.com/changelog/post/2026-10-29-agent-skills-from-files/) | حذف `agents:skills` Vite import، `agents/skills/compile`، `SkillRegistry`، `skillWorkspace`؛ `runner()` به `agents/skills/runner` رفت؛ نیاز به `agents@0.32.0` و `@cloudflare/think@0.23.0+` |
| 2026-12-04 | [`agents@0.35.0`](https://github.com/cloudflare/agents/releases/tag/agents%400.35.0) | `AiSdkHarness` حذف و `ThinkHarness` جایگزین شد؛ کلاس Think هم به موتور مشترک منتقل شد؛ وضعیت‌های `agents/tasks` تغییر نام دادند؛ مهاجرت ذخیره یک‌طرفه است و rollback پشتیبانی نمی‌شود؛ `agents`، `@cloudflare/ai-chat` و `@cloudflare/think` را هماهنگ ارتقا دهید |
| 2026-12-10 | `agents@0.36.0` | Peer rangeـهای Pi به `~1.9.0`، پشتیبانی OpenCode 2.5.0، بیدارشدن تسکها هر 10 ثانیه |
| 2026-12-02 تا 2026-12-04 | [Issue #3556](https://github.com/cloudflare/agents/issues/3556) | طبق آخرین به‌روزرسانی ثبت‌شده در Issue (4 دسامبر)، انتقال Think به ThinkHarness در 2 دسامبر ادغام و موتور قبلی تا 3 دسامبر حذف شد؛ مهاجرت داده‌های ذخیره‌شده از نسخهٔ قبلی و بررسی‌های deploy هنوز در فهرست کارها بود |

---

## 2. مهارت‌ها (Agent Skills)

### 2.1 فرمت و بارگذاری تدریجی

[Agent Skills](https://agentskills.io/) یک استاندارد باز است: پوشهای با `SKILL.md` (YAML frontmatter + دستورالعمل Markdown) به‌همراه `scripts/`، `references/`، `assets/`. مشخصات فقط محتوای پوشه را تعیین می‌کند، **نه** محل ذخیره یا نحوه بارگذاری را — این بخش را Agents SDK اضافه می‌کند. ([مفاهیم](https://developers.cloudflare.com/agents/concepts/agent-skills/))

| مرحله | چه چیزی لود می‌شود | چه موقع | هزینه تقریبی |
| --- | --- | --- | --- |
| 1. Catalog | `name` + `description` | شروع نشست | 50–100 توکن به‌ازای هر مهارت |
| 2. Instructions | متن کامل `SKILL.md` | وقتی مدل تشخیص دهد درخواست با این مهارت تناسب دارد | کمتر از 5,000 توکن توصیه‌شده (<500 خط) |
| 3. Resources | اسکریپت‌ها/مستندات/داراییها | وقتی دستورالعمل ارجاع دهد | متغیر (فایل‌های باینری base64) |

قوانین frontmatter: `name` (الزامی، 1–64 کاراکتر، حروف کوچک/عدد/`-`، منطبق با نام پوشه)، `description` (الزامی، ≤1024)، `compatibility` (≤500)، `license`، `metadata` (map<string,string>)، `allowed-tools` (رشته Space-separated، آزمایشی). فیلد ناشناخته در `skill.extraFields` نگه داشته می‌شود؛ `disable-model-invocation: true` مهارت را از مدل پنهان می‌کند. مدل فقط از روی `description` تصمیم می‌گیرد ⇒ کیفیت توضیح، مهم‌ترین عامل است.

### 2.2 منابع (Sources) + مزایا و معایب

| منبع | API | مزایا | معایب |
| --- | --- | --- | --- |
| **Computer Workspace** ([مستند](https://developers.cloudflare.com/agents/skills/sources/computer/)) | `skills.workspace(this.workspace)` (Think) / `workspace(ws)` (SDK) | فایل‌ها در همان SQLiteی Durable Object؛ عامل/کاربر می‌تواند مهارت بنویسد و **بدون استقرار مجدد (deploy)** در turn بعد اعمال شود؛ قرارداد `.agents/skills/`؛ اجرای اسکریپت با `exec` (روش توصیه‌شده) | نیاز به بایندینگ `@cloudflare/computer`؛ محدود به همان عامل؛ امنیت: عاملی که مینویسد می‌تواند prompt injection کند |
| **R2** ([مستند](https://developers.cloudflare.com/agents/skills/sources/r2/)) | `skills.r2(bucket, { prefix: "skills/" })` | یک مجموعه مهارت مشترک برای هزاران عامل، مدیریت خارج از Worker | برای اسکریپت‌ها نیاز به script runner آزمایشی؛ تأخیر شبکه/دسترسی به bucket؛ Pi فقط یکبار (زمان ساخت factory) می‌خواند |
| **Code / manifest** ([مستند](https://developers.cloudflare.com/agents/skills/sources/code/)) | `skills.manifest()` | تستها و مجموعه کوچک ثابت همراه باندل؛ بدون وابستگی خارجی | تغییر رفتار = deploy جدید؛ برای کتابخانه بزرگ مناسب نیست |

ترتیب منابع مهم است: **اولین منبع برنده می‌شود** و تداخل نام به‌صورت `DuplicateSkill` هشدار داده می‌شود. خطاها عامل را متوقف نمی‌کنند: `SkillWarning` / `InvalidSkill` / `SourceFailed` / `DuplicateSkill` در `catalog.diagnostics` گزارش می‌شوند و مهارت‌های سالم باقی می‌مانند. Think منابع را **قبل از هر turn** دوباره لیست می‌کند و کاتالوگ تغییریافته را به‌صورت reminder می‌فرستد تا کش prompt سرد نشود.

### 2.3 ابزارهای مهارت و آداپتورها + مزایا و معایب

| ابزار | کار | مزایا | معایب |
| --- | --- | --- | --- |
| `activate_skill` | دستورالعمل کامل + مسیر پوشه + فهرست منابع | هسته progressive disclosure | فقط نامهای داخل کاتالوگ مجازند؛ خطا به‌صورت tool error به مدل برگردانده می‌شود |
| `read_skill_resource` | خواندن یک فایل با `{name, path}` یا مسیر `name/path` | منابع سنگین فقط هنگام نیاز | باینری‌ها base64 می‌شوند (توکن زیاد) |
| `run_skill_script` | اجرای اسکریپت باندلشده | تبدیل رویه شکننده به یک فرمان قابل‌اعتماد | فقط با script runner آزمایشی؛ سطح حمله بزرگتر |

| آداپتور هارنس | نحوه اتصال | مزایا | معایب |
| --- | --- | --- | --- |
| **Think** | `getSkills()` در کلاس | کم‌ترین کد؛ لیست مجدد قبل از هر turn؛ کاتالوگ به‌عنوان context block زیر `getSystemPrompt()`؛ حفظ prompt cache | وابسته به `@cloudflare/think` |
| **Pi Durable** | `registry.install(await skills([...]))` از `agents/harness/pi` | extension بومی Pi به نام `agents.skills`؛ ابزارها `replay: "safe"` علامت خوردهاند؛ sections پویا | منابع **فقط یکبار** هنگام ساخت factory خوانده می‌شوند (تغییر مهارت نیاز به rebuild دارد) |
| **AI SDK** | `loadSkillCatalog()` + `createSkillTools()` از `agents/skills/tools/ai-sdk` | مستقل از Think؛ قابل استفاده در `streamText` / `generateText` | باید خودتان کاتالوگ را دوباره بسازید؛ `catalog.fingerprint` را برای باطلکردن system prompt کششده مقایسه کنید؛ خطاها `throw` می‌شوند |
| **هارنس دلخواه** | `catalog.activate()` + `catalog.readResource()` + `renderSkillResource()` | حداکثر انعطاف، همان متن خروجی آداپتورها | پیاده‌سازی tool schema، محدودکردن `name` و تبدیل خطا به tool error بر عهده شماست |

صفحه مرجع: [Skills tools](https://developers.cloudflare.com/agents/tools/skills/) · [Agent Skills در SDK](https://developers.cloudflare.com/agents/skills/)

### 2.4 اجرای اسکریپت‌ها ([Execution](https://developers.cloudflare.com/agents/skills/execution/))

| روش | مزایا | معایب |
| --- | --- | --- |
| **Workspace `exec`** (توصیه‌شده) | اسکریپت صرفاً یک فایل است؛ `activate_skill` مسیر `/workspace/.agents/skills/...` را برمی‌گرداند؛ JavaScript backend در Dynamic Worker اجرا می‌شود و به بایندینگ‌های عامل دسترسی ندارد | فقط برای منبع Workspace؛ محدود به زبان/محیط بکاند Workspace |
| **`skills.runner()` / `runner()`** (Experimental) | JS / Python / Bash در Dynamic Worker؛ گزینهٔ `workspace` با یکی از مقادیر `"none"`، `"read"` یا `"read-write"`، به‌همراه `tools`، `network` (پیش‌فرض `false`)، `timeout` (30s)؛ فایل‌های `/output` به مدل برگردانده می‌شوند | نیاز به بایندینگ `worker_loaders`؛ **هیچ باندلری در زمان اجرا نیست** (JS باید تکماجول self-contained باشد؛ TS/چندفایلی را از قبل با esbuild کامپایل کنید)؛ Bash به پکیج اختیاری `just-bash` نیاز دارد؛ API ممکن است تغییر کند |

### 2.5 کاتالوگ رسمی `cloudflare/skills`

مخزن [cloudflare/skills](https://github.com/cloudflare/skills) حدود ۲۵ مهارت را به‌صورت زمینه‌ای (auto-load بر اساس trigger) ارائه می‌کند:

| گروه | مهارت‌ها |
| --- | --- |
| مسیریاب و عامل‌ها | `cloudflare` (تشخیص محصول/مهارت/داکیومنت مناسب)، `agents-sdk`، `durable-objects` |
| محیط اجرا و ابزار | `sandbox-next` (توصیه‌شده برای پروژه جدید)، `sandbox-stable`، `sandbox-migrate-to-next`، `artifacts`، `flagship` |
| CLI و استقرار | `cf-cli` (پیش‌فرض جدید)، `wrangler` (پروژه‌های مهاجرت‌نکرده)، `cloudflare-app-bootstrap` |
| Workers | `workers-best-practices`، `workers-development`، `workers-profiling` |
| فریمورک‌ها | `frameworks-on-cloudflare` (Astro, SvelteKit, React Router, TanStack Start, Nuxt, Hono, SPA)، `nextjs-on-cloudflare` (vinext) |
| داده | `basin`، `k2` |
| ایمیل/امنیت/کارایی | `cloudflare-email-service`، `turnstile-spin`، `web-perf` |
| شبکه سازمانی | `cloudflare-one`، `cloudflare-one-migrations`، `gateway-workers`، `programmable-flow-protection` |

همراه پلاگین، سرور MCP مرکزی `cloudflare` (دسترسی به API و مستندات روز از طریق Code Mode MCP) نصب می‌شود.

**نصب بر اساس هارنس/عامل کدنویسی** (نمونه‌ای از اینکه «کدام هارنس‌ها مهارت می‌پذیرند»):

| عامل | روش نصب | مسیر مهارت‌ها در حالت دستی |
| --- | --- | --- |
| Claude Code | `/plugin marketplace add cloudflare/skills` → `/plugin install cloudflare@cloudflare` | `~/.claude/skills/` |
| OpenAI Codex | `codex plugin marketplace add cloudflare/skills` → `codex plugin add cloudflare@cloudflare` | `~/.codex/skills/` |
| VS Code / GitHub Copilot | `chat.plugins.enabled` → **Chat: Install Plugin From Source** | — |
| Cursor | Marketplace یا Remote Rule (Github) با `cloudflare/skills` | `~/.cursor/skills/` |
| OpenCode | کپی پوشه‌ها | `~/.config/opencode/skills/` |
| Pi | کپی پوشه‌ها | `~/.pi/agent/skills/` |
| مستقل | `npx skills add https://github.com/cloudflare/skills` یا `gh skill install cloudflare/skills` | — |

### 2.6 امنیت مهارت‌ها (حتماً بخوانید)

- مهارت یعنی **تزریق دستورالعمل به context**؛ فقط از منابع مورد اعتماد لود کنید.
- اسکریپت‌ها را محدود کنید (عدم دسترسی شبکه/ابزار به‌طور پیش‌فرض در runner) و تغییرات مهارت‌های قابل ویرایش توسط عامل را بازبینی کنید.
- اسکریپت‌ها باید idempotent، غیرتعاملی، کمخروجی و دارای `--help` باشند؛ چون عامل‌ها retry می‌کنند.
- اعتبارسنجی **سهل‌گیر** است: نقض قاعده ⇒ هشدار و همچنان لود می‌شود؛ فقط مواردی مثل نبود `description` یا YAML خراب ⇒ اسکیپ. برای پیش از انتشار از `parseSkill(markdown, { directory })` و خالی‌بودن `warnings` استفاده کنید.

---

## 3. Think چیست و چه جایگاهی دارد؟

[Think](https://developers.cloudflare.com/agents/harnesses/think/) = هارنس **رسمی و opinionated** به‌صورت یک کلاس (`@cloudflare/think`) که `Agent` را extend می‌کند؛ یعنی علاوه بر حلقه عامل، APIهای کلاس Agent (زمان‌بندی، `@callable`، sub-agents) را هم به ارث می‌برد. از زمان انتقال موتور در انتشارهای پس از `agents@0.35.0`، Think نیز روی موتور مشترک `ThinkHarness` اجرا می‌شود؛ معمولاً آن را به‌عنوان کلاس Think استفاده می‌کنید. Pi و بعضی هارنس‌های دیگر همچنان به‌شکل «capability» روی یک Durable Object ساده نصب می‌شوند.

**حداقل کد:**

```ts
import { Think } from "@cloudflare/think";
import { createAI } from "agents/models/ai-sdk";
export class MyAgent extends Think<Env> {
  getModel() { return createAI({ binding: this.env.AI })("@cf/deepseek-ai/deepseek-v4.1-flash-1017"); }
}
```

**سطح قابل شخصیسازی:** `getModel()`, `getSystemPrompt()`, `getTools()`, `getSkills()`, `getSkillScriptRunner()`, `getScheduledTasks()`, `maxSteps`, `configureContext()`, `configureSession()` + هوکها (`beforeTurn`, `beforeStep`, `beforeToolCall`, `afterToolCall`, `onStepEnd`, `onChunk`, `onChatResponse`, `onChatError`, `classifyChatError`). ورودی واحد `runTurn({ mode: "wait" | "submit" | "stream" })` و میانبرها: `saveMessages()`, `submitMessages()`, `continueLastTurn()`, `chat()`, `addMessages()`, `abort`.

**وضعیت موتور:** در نسخه‌های فعلی، کلاس `Think` روی موتور مشترک `ThinkHarness` اجرا می‌شود؛ انتقال اصلی در دسامبر 2026 ادغام شد. هشدار باقی‌مانده برای ارتقا، تغییر یک‌طرفهٔ ذخیره و پشتیبانی‌نشدن rollback از انتشار قبلی است.

**قابلیت‌های شاخص:** حلقه agentic کامل، ذخیرهٔ پیام‌ها در SQLiteی DO، استریم قابل‌ازسرگیری، client tools، جلسات درختی با انشعاب (fork) و compaction غیرمخرب، جستجوی متن کامل FTS5 درون/بین جلسات (`search_context`)، context blocks و حافظهٔ قابل‌نوشتن توسط مدل، گرم نگه‌داشتن prompt cache، ابزارهای Workspace/Code Mode/browser/sandbox، MCP، تأیید انسانی، messengers (Telegram)، وظایف زمان‌بندی‌شده و Workflows، sub-agent RPC، `useAgentChat` از `@cloudflare/think/react` و Tracing داخلی (`wrapAISDK`).

| مزایا | معایب / ریسکها |
| --- | --- |
| سریع‌ترین مسیر تا چت عاملدار (subclass سه‌خطی) و امکانات کامل | **Experimental**؛ API ممکن است پیش از پایدارشدن تغییر کند |
| حافظه پایدار، compaction غیرمخرب، FTS5، انشعاب مکالمه | Opinionated: `onChatMessage` وجود ندارد؛ نمی‌توان کل پایپلاین را عوض کرد، فقط تکهها/هوکها |
| `getSkills()` بومی، لیست مجدد منابع قبل از هر turn، حفظ prompt cache | جدول مقایسهٔ Harnessها (آخرین ویرایش ثبت‌شده: 2026-11-10) برای Think امتیاز 🟡 می‌دهد، اما این ارزیابی پیش از انتقال موتور به ThinkHarness منتشر شده؛ رفتار نسخهٔ فعلی را با Release Notes و صفحهٔ Recovery بسنجید |
| پشتیبانی کامل Cloudflare Computer 🟢، Tracing، پیام‌رسانها، زیرعامل‌ها | وابستگی نسخهای شدید: `agents` + `@cloudflare/think` + `@cloudflare/ai-chat` باید هماهنگ ارتقا یابند؛ مهاجرت ذخیره یک‌طرفه است |
| ورودی یکسان `runTurn` با `submit` پایدار و idempotent (مناسب webhook/RPC) | حالتهای `wait`/`stream` داخل یک turn فعال قابل تودرتو نیستند (deadlock صف) ⇒ فقط `submit` یا `addMessages` |
| مستندات ۱۶ صفحهای + مقایسه صریح با `AIChatAgent` | `useAgentChat` مالک transcript سرور است؛ `setMessages` فقط نمایش کلاینت را عوض می‌کند و ذخیره نمی‌شود |
| — | ارتقای ذخیره از نسخه‌های پیش از تغییر موتور یک‌طرفه است و rollback پشتیبانی نمی‌شود؛ جزئیات در [Issue #3556](https://github.com/cloudflare/agents/issues/3556) آمده است |

**مقایسه خلاصه با `AIChatAgent` (از مستندات رسمی):** `AIChatAgent` جدول SQL تخت، بازتولید مخرب، مدیریت context دستی، بدون جستجو/زیرعامل؛ Think درخت پیام‌ها، انشعاب غیرمخرب، context blocks، FTS5 و `chat()` RPC. `AIChatAgent` هنوز برای کنترل کامل روی فراخوانی LLM (RAG، چندمدلی)، نیاز به `Response` برای middleware/تست، یا چت ساده بدون حافظه مناسب است. ([منبع](https://developers.cloudflare.com/agents/harnesses/think/index.md))

---

## 4. Harnessها: تعریف، معیارها و مقایسه

[هارنس](https://developers.cloudflare.com/agents/concepts/harness/) = «مدل در یک حلقه»: ساخت prompt، فراخوانی مدل، اجرای ابزار، برگرداندن نتیجه، ذخیره transcript، استریم، و تصمیم ادامه/توقف. مسئولیتها: loop، memory، tools، skills، extensions، durable work، ورودی/خروجی. در معماری Cloudflare «مغز» (loop + SQLite) داخل Durable Object و «دست‌ها» (فایل/شل/مرورگر/MCP) بیرون یا در Container اجرا می‌شوند. **ورودی بین هارنس‌ها یکسان نگه داشته شده، ولی فرمت رویدادها و transcript مختص هر هارنس است.** ([Harnesses](https://developers.cloudflare.com/agents/harnesses/))

### 4.1 جدول مقایسه رسمی Cloudflare (عیناً از مستندات)

| Harness | محل اجرا | دوام (Durability) | Cloudflare Computer | وضعیت |
| --- | --- | --- | --- | --- |
| [Pi](https://developers.cloudflare.com/agents/harnesses/pi/) | DO از طریق Agents SDK | 🟢 ادامه خودکار کار نیمهتمام | 🟢 پشتیبانی‌شده | پیشنهاد پیش‌فرض |
| [Flue](https://flueframework.com/) | DO از طریق Agents SDK | 🟢 ادامه خودکار | 🟢 پشتیبانی‌شده | شخص ثالث |
| [OpenCode](https://developers.cloudflare.com/agents/harnesses/opencode/) | DO از طریق Agents SDK | 🟡 ادامه کار نیمهتمام | 🟡 پلاگین نمونه | شخص ثالث |
| [Claude Code](https://developers.cloudflare.com/agents/harnesses/claude-code/) | Container لینوکسی + DO | 🟡 وصل مجدد پس از restart؛ از دست رفتن Container ⇒ شکست/تکرار turn | 🔴 بدون ادغام داخلی | Experimental |
| [Codex](https://developers.cloudflare.com/agents/harnesses/codex/) | Container لینوکسی + DO | 🟡 مانند بالا | 🔴 بدون ادغام داخلی | Experimental |
| [Think](https://developers.cloudflare.com/agents/harnesses/think/) | DO از طریق Agents SDK | 🟡 ادامه از خروجی ذخیرهشده | 🟢 پشتیبانی‌شده | Experimental |
| [Nanocode](https://developers.cloudflare.com/agents/harnesses/nanocode/) | Wasm در هاست DO خودش | 🟡 برخی ابزارها قابل بازیابی نیستند | 🟡 آداپتور سفارشی لازم | Pre-1.0 |
| [Exo](https://developers.cloudflare.com/agents/harnesses/exo/) | Wasm در DO + Sandbox لینوکسی | 🟡 ابزار قطعشده ممکن است fail کند | 🔴 بدون ادغام | Pre-1.0 |
| [Self-modifying](https://developers.cloudflare.com/agents/harnesses/self-modifying/) | DO + Dynamic Workers | 🟡 ابزارهای سفارشی ممکن است دوباره اجرا شوند | 🟡 Workspace در مثال | Experimental |
| [CLI بدون هارنس](https://developers.cloudflare.com/agents/harnesses/) | Linux Sandbox | 🔴 بدون بازیابی خودکار | 🔴 | مثال‌ها |

**ملاحظهٔ تازگی:** جدول بالا عین مقایسهٔ منتشرشده در صفحهٔ Harnesses است؛ آن صفحه آخرین‌بار 2026-11-10 به‌روزرسانی شده و پیش از انتقال کلاس Think به `ThinkHarness` نوشته شده بود. بنابراین ردیف Think را وضعیت تاریخیِ منتشرشده بدانید، نه ارزیابی قطعیِ بازیابی در نسخهٔ فعلی؛ برای رفتار روز از [مستندات Think](https://developers.cloudflare.com/agents/harnesses/think/) و [Release Notes](https://github.com/cloudflare/agents/releases/tag/agents%400.35.0) استفاده کنید.

### 4.2 هارنس‌ها و آداپتورهای رسمی Cloudflare

> منظور از رسمی در این بخش، آداپتور/کد Agents SDK نگهداری‌شده توسط Cloudflare است؛ موتور پشت آن (برای نمونه Pi Durable) ممکن است متعلق به پروژه‌ای شخص ثالث باشد.

#### 1) Pi / `PiHarness` — بهترین انتخاب پیش‌فرض ✅
`agents/harness/pi`، روی Pi Durable (ساخته Earendil) با [پشتیبانی درجه یک Cloudflare](https://developers.cloudflare.com/changelog/post/2026-10-02-pi-harness/). transcript و inbox و تسکها در جداول `pi_*` همان SQLite؛ یک Lifecycle job با heartbeat کار نیمهتمام را پس از eviction بیدار می‌کند. [Extensions](https://developers.cloudflare.com/agents/harnesses/pi/extensions/) ابزارها و بخشهای system prompt و مهارت‌ها را اضافه می‌کنند؛ `replay: "safe"|"unsafe"` تعیین می‌کند پس از eviction ابزار دوباره اجرا شود یا مدل نتیجه interrupted بگیرد. مدل‌ها از `agents/models/pi-ai`.

| مزایا | معایب |
| --- | --- |
| یکی از دو هارنس سبز/سبز (بازیابی خودکار + Computer)؛ هارنس Pi خودِ Cloudflare رسماً «Start with Pi» را پیشنهاد می‌کند | Pi Durable خودش شخص ثالث و Experimental است (هر نسخه `agents` فقط یک minor از Pi را پشتیبانی می‌کند) |
| Extensions بومی: ابزار typed با `pi-schema`، prompt sections پویا، `agents.skills`، اجرای موازی، `api.memo()` | مهاجرت فرمت نشست یک‌طرفه: بعد از Pi 1.8/1.9 نمی‌توان به نسخه قبل rollback کرد ⇒ «roll forward» |
| `piTracing()` (OTel GenAI spans)، providers Workers AI/AI Gateway، مثال کامل Next.js + deploy button | 4 پکیج peer اختیاری (`pi-durable`, `pi-ai`, `pi-schema`, `chord`) + هماهنگسازی نسخه‌ها |
| رابط یکسان `prompt/submit/wait/abort/messages/sessions` | `PiHarness` تصمیم نمی‌گیرد کلاینت چگونه وصل شود (WebSocket/HTTP/RPC را شما پیاده می‌کنید)؛ فرمت transcript مخصوص Pi |

#### 2) `Think` — بهترین برای چت/محصول (توضیح کامل در §3)
رتبهبندی عملی: **دومین انتخاب رسمی**، مخصوصاً وقتی حافظه، جستجوی مکالمه، پیام‌رسان یا زیرعامل می‌خواهید.

#### 3) `ThinkHarness` (`agents/harness/think`) — پل بین Think و معماری هارنس
در `agents@0.35.0` جایگزین `AiSdkHarness` (حذفشده) شد و همان موتور durable chat Think را به‌صورت Lifecycle capability با رابط مشترک هارنس‌ها ارائه می‌کند؛ `ThinkChat` پروتکل WebSocket `useAgentChat` را سرو می‌دهد؛ sessions دارای `branches()/search()/compact()` هستند و استریم نیمه‌کاره از `Streams` بازسازی می‌شود. ورودی `agents/harness/think/extensions` شامل `codemode()`, `CodemodeSandbox`, `sandboxExecutor()` و گزینه `tracing`.

| مزایا | معایب |
| --- | --- |
| همان موتور Think + قابلیت ترکیب با Lifecycle/capabilityها؛ Code Mode به‌صورت یک ابزار `code` | Experimental؛ حذف `AiSdkHarness` یک تغییر شکننده است (کد قدیمی باید اصلاح شود) |
| رابط مشترک با Pi/Container/OpenCode ⇒ تعویض هارنس بدون تغییر اپ | صفحه مستندات مستقلی در `llms.txt` ندارد؛ بیشتر در Release Notes / ریپو مستند شده |
| Tracing و بازیابی سطح turn/tool (ابزار می‌تواند `recovery: "rerun"` بگیرد) | خود کلاس Think در انتشارهای فعلی روی موتور مشترک اجرا می‌شود؛ ارتقای داده‌های قدیمی یک‌طرفه است و rollback پشتیبانی نمی‌شود ([Issue #3556](https://github.com/cloudflare/agents/issues/3556)) |

#### 4) `ContainerHarness` (+ `claudeCode()`, `codex()`, `containerAgent()`) — برای CLIهای بومی
`agents/harness/container`، Experimental. CLI در Container با ایمیج `cloudflare/debian-trixie` (بدون Dockerfile)، نشست/فایل‌های نشست/رونوشت در SQLiteی DO، و کلیدهای واقعی فقط در `ContainerEgress` (ورودی Worker) اضافه می‌شوند. پشتیبانی AI Gateway، گزینه‌های `setup`, `model`, `allowedTools`, `appendSystemPrompt`, `config`, `version`.

| مزایا | معایب |
| --- | --- |
| تمام ابزارها، پلاگین‌ها، `CLAUDE.md`/`AGENTS.md` و تنظیمات همانند لپتاپ | از دست رفتن Container ⇒ turn شکست میخورد یا با `onContainerLost: "retry"` دوباره اجرا می‌شود |
| کلید API هرگز وارد Container نمی‌شود؛ DO مالک نشست و اعتبارات است | ویرایشهای فایل بعد از آخرین snapshot ممکن است از بین برود؛ 🔴 بدون ادغام Cloudflare Computer |
| بدون ساخت ایمیج؛ snapshot فایل سیستم؛ reconnect با Lifecycle jobs | نیاز به Node 24+، Docker محلی، کلید فروشنده، Containers و `durable-object` scheduling policy؛ API آزمایشی |

#### 5) Build your own harness (Lifecycle capabilities) — حداکثر کنترل
[مستندات](https://developers.cloudflare.com/agents/harnesses/build-your-own/): داخل DO ترکیب `Sessions` (transcript درختی) + `Streams` (دلتاهای قابل ریپلی، `sseResponse`) + `Tasks` (`step.do()` journal شده)؛ بیرون DO، `HarnessStore` از `agents/harness/store`.

| مزایا | معایب |
| --- | --- |
| کنترل کامل روی فراخوانی مدل، فرمت پیام، حلقه ابزار و پروتکل کلاینت | Sessions/Streams/Tasks/HarnessStore همگی **Experimental**؛ مستندات صریحاً Pi را برای API پایدار توصیه می‌کند |
| الگوی یکسانی برای هارنس‌های داخلی Cloudflare (Codex Wasm harness، `ThinkHarness`) | فراخوانی مدل نیمه‌کاره از اول اجرا می‌شود (نمی‌توان وسط استریم resume کرد)؛ باید `step.interrupted`، idempotency و replay را خودتان طراحی کنید |
| قابلیت نصب چند نمونه نامدار `Tasks`/`Sessions`/`Streams` در یک DO (0.35+) | بیشترین هزینه نگهداری و تست |

#### 6) Self-modifying harness (مثال رسمی، نه export)
عامل کد TypeScript حلقه/ابزارهای خودش را در Workspace ویرایش می‌کند، `@cloudflare/worker-bundler` آن را چک می‌کند و `WorkerLoader` هر turn یک Dynamic Worker تازه می‌سازد؛ revisionها و journal در SQLite.

| مزایا | معایب |
| --- | --- |
| نمایش قدرت Dynamic Workers + Computer + Tasks + Streams؛ قابلیت بازگشت به revision قبلی | `SelfModifyingHarness` از SDK **export نشده** و از APIهای داخلی استفاده می‌کند |
| ابزارهای System از ابزارهای سفارشی جدا و محافظت شدهاند | مثال بدون Authentication است (همه کلاینت‌ها می‌توانند کد را تغییر دهند)؛ ابزار سفارشی باید replay-safe باشد؛ شل لینوکسی/Container ندارد |

#### 7) گزینه‌های قدیمی/حاشیه‌ای رسمی
- **`AIChatAgent`** (`@cloudflare/ai-chat`): کنترل کامل LLM، مناسب سرویس‌های ساده و تست؛ ولی حافظه/جستجو/زیرعامل ندارد و Cloudflare پروژه‌های چت جدید را به Think هدایت می‌کند.
- **`AiSdkHarness`**: آزمایشی، در `agents@0.35.0` **حذف** شد → فقط در پروژه‌های قدیمی دیده می‌شود؛ مهاجرت به `ThinkHarness`.

### 4.3 موتورهای شخص ثالث با Integration مستندشده (نه لزوماً پشتیبانی first-party)

#### 1) Flue — بهترین هارنس شخص ثالثِ مستندشده ⭐
[flueframework.com](https://flueframework.com/) · [Cloudflare target](https://flueframework.com/docs/guide/cloudflare-target/). فریمورک TypeScript مبتنی بر **Pi** با API شبیه React Hooks (`useModel`, `usePersistentState`, `'use agent'` directive) و استقرار روی Cloudflare/Node/Docker/AWS.

| مزایا | معایب |
| --- | --- |
| 🟢 بازیابی خودکار + 🟢 Cloudflare Computer — تنها گزینه غیررسمی با دو ستون سبز در جدول رسمی | وابستگی به یک فریمورک ثالث (و به Pi) و چرخه انتشار آن؛ پشتیبانی مستقیم Cloudflare محدود به صفحه مقایسه است |
| اجرای durable: صف per-conversation، پذیرش قبل از پاسخ، ریپلی رویدادها با Durable Streams؛ قطع کلاینت کار را متوقف نمی‌کند | Vite + `@cloudflare/vite-plugin` الزامی؛ `wrangler.jsonc` و migrationهای کلاس‌های تولیدشده `FLUE_*` را دستی نگه می‌دارید |
| هدف Cloudflare از Agents SDK، Workers AI، Sandbox و DO استفاده می‌کند؛ قابلیت حمل به پلتفرم‌های دیگر | `nodejs_compat` لازم است؛ `db.ts` رد می‌شود؛ تغییر نام تابع عامل = تغییر هویت ذخیره و نیاز به `renamed_classes` |
| اکوسیستم کانالها (Slack/Telegram/…)، Sandboxها، Braintrust/Sentry/OTel | منحنی یادگیری مدل Hooks و فایل‌های تولیدی `.flue-vite*` |

#### 2) OpenCode 2 (+ `OpenCodeHarness` آداپتور رسمی)
[مستندات](https://developers.cloudflare.com/agents/harnesses/opencode/) · [SDK ابری OpenCode](https://opencode.ai/v2/docs/build/sdk/cloudflare/). `OpenCodeWorkerd` داخل DO ساده اجرا می‌شود، جداول `opencode_*`، یک Lifecycle job به‌ازای هر نشست، بستن هاست پس از 30 ثانیه بیکاری، پلاگین `agents/models/opencode` برای Workers AI/AI Gateway.

| مزایا | معایب |
| --- | --- |
| آداپتور داخل خود SDK (`agents/harness/opencode`) + پلاگین‌ها، ابزارها، عامل‌ها و Skills بومی OpenCode | 🟡 دوام و 🟡 Computer (فقط پلاگین نمونه‌ای)؛ ابزارهای محلی `read/write/edit/shell/...` باید توسط پلاگین حذف شوند |
| MCP سرورهای ریموت، رویدادهای زنده + ریپلی durable (`session.events()`, `session.log()`) | کوپلینگ نسخه: `@opencode/sdk` و `@opencode/plugin` (`^2.2.3`؛ در مستندات 0.35.1 با 2.4.3 تست شده؛ [انتشار 0.36.0](https://github.com/cloudflare/agents/releases/tag/agents%400.36.0) پشتیبانی از 2.5.0 را اضافه کرد) و مهاجرت جدولها بدون امکان rollback |
| قالب «همان رابط PiHarness» و دکمه Deploy to Cloudflare | پیچیدگی پلاگیننویسی و پیکربندی `AI` binding با `remote: true` |

#### 3) Claude Code / Codex CLI (هارنس فروشندگان، آداپتور رسمی Cloudflare)
جزئیات در §4.2/4: هارنس متعلق به Anthropic/OpenAI است؛ `ContainerHarness` پوسته رسمی Cloudflare است.

| مزایا | معایب |
| --- | --- |
| بهترین تجربه کدنویسی عاملدار با پلاگین‌ها، `CLAUDE.md`، `AGENTS.md`، MCP و تنظیمات بومی | وابستگی به Vendor/API key و مدل‌های آنها (هرچند AI Gateway قابل اتصال است) |
| بدون نیاز به پورت کردن ابزارها به workerd | 🟡 دوام، 🔴 Computer، هزینه و تأخیر استارت Container، Experimental بودن `agents/harness/container` |
| جداسازی امن credentialها در `ContainerEgress` | تفاوت رفتار snapshot/idle-stop؛ امکان از دست رفتن تغییرات اخیر فایل‌ها |

#### 4) Nanocode (Pre-1.0، هاست مستقل)
[مستندات](https://developers.cloudflare.com/agents/harnesses/nanocode/) · [ریپو](https://github.com/gakonst/nanocode). موتور Rust/Wasm داخل DO خودش؛ یک SDK برای تعبیه هارنس‌های Codex و Claude؛ Code Mode و «remote hands».

| مزایا | معایب |
| --- | --- |
| کنترل کامل روی UI/ابزارها/محیط اجرا؛ ترکیب دو هارنس پشت یک رانتایم | **هیچ export ای در Agents SDK ندارد** (`agents/harness/nanocode` وجود ندارد)؛ هاست را upstream نگهداری می‌کند |
| ژورنال turnها و tool receipts؛ `202 Accepted` + SSE + resume cursor؛ `request_id` پایدار و `409` برای ورودی متفاوت | 🟡 برخی ابزارها قابل بازیابی نیستند؛ اثرات خارجی نیاز به idempotency/ reconciliation دارند |
| مدل‌ها از طریق AI binding/Gateway؛ قابلیت اتصال قابلیت‌های Agents SDK از طریق یک SDK Agent جداگانه | 🔴/🟡 بدون ادغام Computer: آداپتور سفارشی لازم است؛ فایل/پروسس Sandbox خارجی با بازیابی نشست برنمی‌گردد |
| — | Pre-1.0؛ باید نسخه `nanocode-ts` پینشده توسط reference Worker را استفاده کرد |

#### 5) Exo (Pre-1.0، آداپتور مستقل)
[مستندات](https://developers.cloudflare.com/agents/harnesses/exo/) · [آداپتور](https://github.com/exoharness/exo/tree/main/exoharness/cloudflare). عامل‌ها در فایل Markdown تعریف می‌شوند؛ هارنس و مدل قابل انتخاب؛ ارکستراسیون Rust/Wasm در Worker + DO per-thread + DO حساب (agents/events/vaults) + R2 + Linux Sandbox برای Codex.

| مزایا | معایب |
| --- | --- |
| API میزبانی عامل با زیرساخت دلخواه؛ انتخاب هارنس (basic/Codex)؛ vault رمزنگاریشده؛ منابع Git URL و MCP ریموت | 🔴 بدون `@cloudflare/computer` (آداپتور جدید لازم است)؛ آداپتور را upstream و مستقل از Cloudflare نگهداری می‌کند |
| پذیرش turn به‌صورت اتمیک همراه صف + recovery alarm؛ checkpoint فایل‌ها و Git checkoutها | تضمین exactly-once **ندارد**: فراخوانی مدل ممکن است تکرار شود، ابزار با نتیجه مبهم fail می‌کند |
| Codex process گرم و history بومی در `/home/exo/.codex` | 🟡 دوام؛ crash ممکن است ویرایشهای بعد از آخرین checkpoint را از بین ببرد؛ فرایندها در snapshot ذخیره نمی‌شوند |
| — | Pre-1.0؛ نیاز به بیلد Rust/Wasm، R2، ایمیج Sandbox، vault و تنظیمات احراز هویت |

#### 6) CLIهای کدنویسی داخل Sandbox، بدون هارنس
[مستندات](https://developers.cloudflare.com/agents/harnesses/): ساده‌ترین راه برای اجرای Claude Code/Codex/OpenCode روی Cloudflare Sandbox، بدون Lifecycle/HarnessStore.

| مزایا | معایب |
| --- | --- |
| کم‌ترین کد، سریع‌ترین PoC، دسترسی کامل به فایل سیستم لینوکسی | 🔴 **هیچ بازیابی خودکاری نیست**؛ 🔴 بدون Computer؛ نشست و اجرا با از دست رفتن Container گم می‌شود |
| مناسب جابهای کوتاه و یکباره | مناسب production طولانیمدت/چندنشستی نیست |

#### 7) سایر اکوسیستمها (خارج از جدول «پشتیبانی رسمی»)
| گزینه | وضعیت واقعی |
| --- | --- |
| **AI SDK (Vercel) / `streamText`** | به‌طور رسمی «هارنس» نیست، ولی آداپتورهای رسمی دارد: `createSkillTools()`, ابزارهای web fetch/search، `agents/models/ai-sdk` و `ThinkHarness`. بهترین مسیر وقتی خودتان حلقه را مینویسید |
| **TanStack AI** | برای برخی ابزارها آداپتور رسمی (web fetch / web search / Code Mode) دارد، ولی در جدول هارنس‌ها نیامده است |
| **OpenAI Agents SDK** | روی Workers «پشتیبانی محدود»: نیاز به `nodejs_compat`، flush دستی traceها، محدودیت `AsyncLocalStorage`، و WebSocket خروجی مبتنی بر fetch ([منبع](https://openai.github.io/openai-agents-js/guides/troubleshooting/))؛ ادغام Lifecycle/DO ندارد |
| **Mastra / LangGraph / …** | اجرا در Workers ممکن است، ولی **هیچ هارنس/آداپتور رسمی Cloudflare** برایشان وجود ندارد؛ باید خودتان Sessions/Streams/Tasks و بازیابی را پیاده کنید. آنها را «پشتیبانی‌شده» حساب نکنید |

---

## 5. ماتریس تصمیم (کدام را کی انتخاب کنیم)

| نیاز | اول | دوم | پرهیز از |
| --- | --- | --- | --- |
| عامل عمومی طولانیمدت با بازیابی تضمینی | **Pi** | **Flue** | ContainerHarness (بهخاطر از دست رفتن turn) |
| چت محصولگرا (حافظه، جستجو، پیام‌رسان، زیرعامل) | **Think** | `ThinkHarness` + اپ سفارشی | `AIChatAgent` برای پروژه جدید |
| تجربه کدنویسی بومی Claude/Codex | **ContainerHarness** | CLI در Sandbox (PoC) | Pi (ابزارهای CLI را ندارد) |
| تیم TypeScript که Hooks/استقرار چندابر می‌خواهد | **Flue** | Pi خالص | Nanocode/Exo (هاست جداگانه) |
| استفاده از پلاگین‌های OpenCode | **OpenCode** | Pi + پلاگین معادل | ContainerHarness (دوبارهکاری) |
| نیاز به فرمت پیام/پروتکل اختصاصی | **Build your own** | `ThinkHarness` + extensions | Think (opinionated) |
| مهارت‌های قابل ویرایش در لحظه، بدون استقرار مجدد (deploy) | **Think + Workspace skills** | **Pi + `agents.skills`** | `skills.manifest()` (نیاز به استقرار مجدد (deploy)) |
| تحقیق/آزمایش معماریهای جدید | Nanocode / Exo / Self-modifying | — | Production بحرانی (Pre-1.0 / Experimental) |

**اولویت پیشنهادی (کیفی و غیررسمی؛ انتخاب نهایی به نوع محصول بستگی دارد):**

- **پیش‌فرض برای عامل durable:** Pi؛ توصیهٔ رسمی Cloudflare، ریکاوری خودکار و Computer.
- **بهترین گزینهٔ شخص ثالثِ مستندشده:** Flue؛ اگر TypeScript Hooks و استقرار چندپلتفرمی می‌خواهید.
- **بهترین تجربهٔ چتِ محصولی:** Think؛ حافظه، FTS5، جلسات شاخه‌ای و زیرعامل‌ها؛ با پذیرش ریسک Experimental و مهاجرت ذخیره.
- **بهترین برای پلاگین‌های OpenCode:** OpenCodeHarness.
- **بهترین برای CLIهای کدنویسی بومی:** ContainerHarness برای Claude Code یا Codex؛ با trade-off دوام و Container.
- **بیشترین کنترل:** Build your own یا ThinkHarness همراه extensions.
- **برای تحقیق/نمونهٔ اولیه، نه مسیر پیش‌فرض Production:** Nanocode، Exo، Self-modifying و CLI بدون Harness.
---

## 6. چکلیست قبل از Production

1. **نسخه‌ها را پین و هماهنگ کنید:** `agents` + `@cloudflare/ai-chat` + `@cloudflare/think` + پکیج‌های peer Pi (`~1.9.0`) یا OpenCode (`^2.2.3`)؛ به‌روزرسانی `agents@0.35.0+` ذخیره را **یک‌طرفه** مایگرت می‌کند ⇒ استراتژی «roll forward» داشته باشید، نه rollback.
2. **برچسب Experimental را جدی بگیرید:** `agents/harness/container`, `agents/harness/think`, `agents/sessions`, `agents/streams`, `agents/tasks`, `agents/harness/store`, Agent Skills، script runner، Pi Durable، OpenCode integration — همگی ممکن است در minor بعدی تغییر کنند.
3. **مهارت‌ها را مثل کد در نظر بگیرید:** منبع مورد اعتماد، حداقل دسترسی، `parseSkill()` در CI، اسکریپت idempotent، `network: false` مگر نیاز، بازبینی تغییرات عاملنویس.
4. **Side effectها Idempotent باشند:** حتی در بهترین هارنس، ابزار قطعشده ممکن است دوباره اجرا شود یا نتیجهای مبهم بدهد؛ `replay: "safe"` در Pi، `recovery: "rerun"` در ThinkHarness، `submissionId`/`idempotencyKey` در Think، `request_id` در Nanocode.
5. **Credentialها:** در ContainerHarness حتماً از `ContainerEgress` استفاده کنید و placeholder key بدهید؛ کلیدها وارد Container/Workspace نشوند.
6. **Observability:** Workers Traces را فعال کنید (Think خودش `invoke_agent`/`chat`/`execute_tool` span می‌فرستد)؛ برای Pi از `piTracing()` و `diagnostics_channel` استفاده کنید.
7. **مستندات را به‌روز و با روش retrieval بازیابی کنید:** skill رسمی `agents-sdk` صریحاً می‌گوید دانش پیش‌فرض مدل درباره Agents SDK قدیمی است؛ ابتدا `llms.txt` و صفحات `index.md` و changelog را بخوانید، سپس کد بزنید.

---

## 7. فهرست منابع (همه لینک‌های اصلی)

| # | منبع |
| --- | --- |
| 1 | [Agents docs index (`llms.txt`)](https://developers.cloudflare.com/agents/llms.txt) |
| 2 | [Harness (Concepts)](https://developers.cloudflare.com/agents/concepts/harness/) · [Harnesses (مقایسه)](https://developers.cloudflare.com/agents/harnesses/) |
| 3 | [Pi](https://developers.cloudflare.com/agents/harnesses/pi/) · [Pi Extensions](https://developers.cloudflare.com/agents/harnesses/pi/extensions/) · [Pi changelog](https://developers.cloudflare.com/changelog/post/2026-10-02-pi-harness/) |
| 4 | [Think](https://developers.cloudflare.com/agents/harnesses/think/) · [docs/think/index.md](https://github.com/cloudflare/agents/blob/main/docs/think/index.md) · [Project Think blog](https://blog.cloudflare.com/project-think/) |
| 5 | [Claude Code](https://developers.cloudflare.com/agents/harnesses/claude-code/) · [Codex](https://developers.cloudflare.com/agents/harnesses/codex/) · [OpenCode](https://developers.cloudflare.com/agents/harnesses/opencode/) |
| 6 | [Flue](https://flueframework.com/) · [Cloudflare target](https://flueframework.com/docs/guide/cloudflare-target/) |
| 7 | [Nanocode](https://developers.cloudflare.com/agents/harnesses/nanocode/) · [Exo](https://developers.cloudflare.com/agents/harnesses/exo/) · [Self-modifying](https://developers.cloudflare.com/agents/harnesses/self-modifying/) · [Build your own](https://developers.cloudflare.com/agents/harnesses/build-your-own/) |
| 8 | [Agent Skills concepts](https://developers.cloudflare.com/agents/concepts/agent-skills/) · [Skills](https://developers.cloudflare.com/agents/skills/) · [Skills tools](https://developers.cloudflare.com/agents/tools/skills/) · [Execution](https://developers.cloudflare.com/agents/skills/execution/) |
| 9 | [cloudflare/skills](https://github.com/cloudflare/skills) · [agents-sdk SKILL.md](https://github.com/cloudflare/skills/blob/main/skills/agents-sdk/SKILL.md) · [Agent Skills spec](https://agentskills.io/specification) |
| 10 | [cloudflare/agents repo](https://github.com/cloudflare/agents) · [agents@0.35.0 release](https://github.com/cloudflare/agents/releases/tag/agents%400.35.0) · [Issue #3556](https://github.com/cloudflare/agents/issues/3556) |
| 11 | [Changelog: Skills as files (2026-10-29)](https://developers.cloudflare.com/changelog/post/2026-10-29-agent-skills-from-files/) · [AI SDK v6/v7 support](https://developers.cloudflare.com/changelog/post/2026-07-23-ai-sdk-v6-v7-support/) · [Agents SDK v0.14.0](https://developers.cloudflare.com/changelog/post/2026-06-02-agents-sdk-v0.14.0/) |
| 12 | [Runtime & Capabilities](https://developers.cloudflare.com/agents/runtime/) · [Tools](https://developers.cloudflare.com/agents/tools/) · [Models](https://developers.cloudflare.com/agents/models/) · [Limits](https://developers.cloudflare.com/agents/platform/limits/) |

---

## 8. اجرا روی Workers Free: چه چیزی می‌شود و چه چیزی نه؟

> **دامنهٔ این بخش:** این بخش فقط قابلیت‌ها و سقف‌های **Workers Free** را بررسی می‌کند. برنامهٔ پیشنهادی Free-only است: هیچ اشتراک پولی، ارتقای Workers یا fallback مبتنی بر پرداخت به‌عنوان فاز پیشنهاد نمی‌شود. قابلیت‌های خارج از Free فقط برای روشن‌کردن مرز دامنه ذکر شده‌اند.

### 8.1 جمع‌بندی کوتاه

- **بله، Agents SDK و هستهٔ عامل را می‌توان در Free اجرا کرد.** Durable Objects (DO) روی Free در دسترس‌اند، مشروط به اینکه کلاس‌ها از backend نوع SQLite استفاده کنند. بنابراین عامل ساده با `Agent`، `AIChatAgent`، Think یا Pi که از DO + SQLite استفاده کند از نظر قابلیت پایه شدنی است؛ البته هارنس‌ها API/پایداری و نیازمندی‌های اختیاری متفاوت دارند.
- **نه، Free به معنی «همهٔ قابلیت‌های Agents SDK رایگان و نامحدود» نیست.** Containers، Sandbox و Dynamic Workers (Worker Loader) در Workers Free در دسترس نیستند. اجرای پویای کد و CLIهای کانتینری در Cloudflare خارج از دامنهٔ این برنامه است؛ قابلیت‌های Think/Pi/Skills/Browser فقط در محدوده‌ای استفاده می‌شوند که به سرویس‌های Free متکی باشند.
- سقف‌های Free عمدتاً **روزانه و account-wide** هستند. در بسیاری از خدمات، پس از رسیدن به سقف، درخواست‌های بعدی خطا می‌دهند تا quota ریست شود؛ این با «مصرف بیشتر و پرداخت خودکار» یکی نیست.

### 8.2 قابلیت‌ها و محدودیت‌های مرتبط با Agents

| قابلیت | روی Workers Free؟ | حد/شرط مهم | اثر روی انتخاب Harness |
| --- | --- | --- | --- |
| Agents SDK و Durable Objects | **بله** | Free فقط DOهای SQLite-backed می‌سازد؛ تا 100 کلاس DO، 100,000 درخواست DO در روز، 13,000 GB-s مدت اجرا در روز، 5 میلیون ردیف خوانده‌شده و 100,000 ردیف نوشته‌شده در روز، مجموعاً 5 GB ذخیره‌سازی Free؛ سقف SQLite هر DO در Free برابر 1 GB است. | `Agent`، `Think`، `AIChatAgent`، `PiHarness` و هارنس‌های DO-محور مثل OpenCode از نظر زیرساخت پایه ممکن‌اند؛ بار مصرفی با DOهای دیگر حساب مشترک است. |
| Workers معمولی و مسیر API | **بله، با محدودیت** | 100,000 درخواست در روز برای حساب، 10 ms CPU برای هر Worker invocation، 50 subrequest خارجی برای هر invocation (تا 1,000 subrequest داخلی به سرویس‌های Cloudflare). | برای PoC، چت سبک و APIهای کم‌ترافیک مناسب است؛ scraping سنگین، پردازش CPUمحور یا turnهای دارای تعداد زیادی درخواست خارجی زود به سقف می‌رسند. CPU/درخواست DO جداست و پیش‌فرض DO آن 30 ثانیه است؛ این دو سقف را با هم اشتباه نگیرید. |
| Workspace فایل‌ها در `@cloudflare/computer` | **بله** (filesystem) | Workspace خودش در SQLiteی DO نگهداری می‌شود. | Think/Pi می‌توانند فایل‌ها را `read/write/edit/grep` کنند و مهارت‌ها/منابع را بخوانند؛ برای صرفاً داشتن فایل‌ها Container لازم نیست. |
| اجرای کد با Worker Loader / Dynamic Workers | **خیر** | روی Workers Free در دسترس نیست. | `WorkerJavaScriptBackend`، `exec` در Computer، اجرای script با `skills.runner()`, بخش code execution در Code Mode و Harness خودتغییردهنده داخل این استقرار اجرا نمی‌شوند. فایل‌ها و دستورالعمل Skills قابل استفاده‌اند؛ اجرای TypeScript تغییریافته در گزینهٔ D فقط به‌عنوان PoC ناهم‌زمان بررسی می‌شود، نه اجرای کد داخل Worker. |
| Containers و Cloudflare Sandbox | **خیر** | روی Workers Free در دسترس نیستند؛ مصرف Container نیز سهمیه و محاسبهٔ جداگانه دارد. | `ContainerHarness` برای Claude Code/Codex و CLIهای لینوکسی در برنامهٔ استقرار Cloudflare Free نیست. اجرای محلی برای توسعه با اجرای مستقرشده در Cloudflare فرق دارد. |
| Workers AI | **بله، با quota** | 10,000 Neurons در روز در Free؛ پس از رسیدن به quota، استفادهٔ رایگان ادامه پیدا نمی‌کند. بعضی مدل‌ها بیرون از سهمیهٔ Free هستند. | فقط مدلی را انتخاب کنید که در سهمیهٔ Free قابل‌استفاده باشد؛ مصرف neuron، context و output را پایش کنید. |
| AI Gateway | **بله** | قابلیت‌های اصلی Gateway مثل analytics، caching و rate limiting رایگان‌اند؛ Gateway هزینهٔ inference مدل‌های ثالث را پوشش نمی‌دهد. | مدل بیرونی فقط وقتی وارد برنامه شود که سهمیهٔ رایگان آن جداگانه تأیید شده باشد؛ رایگان‌بودن Gateway را با رایگان‌بودن مدل یکی نگیرید. |
| Agent Skills | **بله، فایل/متن** | `manifest`, Workspace و R2 قابل استفاده‌اند؛ R2 سهمیهٔ مستقل رایگان دارد. اجرای script با Worker Loader روی Free در دسترس نیست. | برای Free، مهارت‌های دستورالعملی/منابعی انتخاب کنید؛ Skills را از `manifest` یا Workspace/R2 بخوانید و `run_skill_script` را در Worker فعال نکنید. |
| R2 برای Skills/فایل‌های مشترک | **بله، با سهمیهٔ مستقل** | هر ماه 10 GB-month، یک میلیون Class A، 10 میلیون Class B؛ egress اینترنت رایگان. | برای کاتالوگ کوچک مهارت مناسب است؛ مصرف را داخل سهمیه سقف‌بندی کنید و به ادامهٔ کار پس از quota متکی نباشید. |
| Browser Run | **بله، محدود** | Free شامل 10 دقیقهٔ مرورگر در روز، 3 مرورگر هم‌زمان، ایجاد حداکثر یک Browser Session جدید هر 20 ثانیه؛ Quick Actions هم محدودند. | Quick Actions سبک برای screenshot/scrape قابل استفاده‌اند. Browser/CDP adapter عاملی که کد مدل را در Dynamic Worker اجرا می‌کند در Workers Free در دسترس نیست؛ برای خواندن صفحات معمولی، `fetch`/`web_fetch` ساده‌تر و کم‌مصرف‌تر است. |
| Workflows و `ThinkWorkflow` | **بله، با quota** | 3,000 step در روز و 1 GB-month ذخیره‌سازی در Free؛ درخواست‌ها با سهمیهٔ Workers مشترک‌اند و retention پیش‌فرض Free کوتاه‌تر است. | orchestration سبک و کارهای پس‌زمینهٔ محدود به quota قابل استفاده‌اند. Long tasks باید سقف زمان/تعداد داشته باشند؛ پردازش پرتعداد یا طولانی‌تر از ظرفیت Free در برنامه نیست و fallback پرداختی ندارد. |
| Workers Observability / traces | **بله، محدود** | Free حدود 0.5 GB ingestion در روز و retention هفت‌روزه دارد؛ با رسیدن به سقف، ingestion دادهٔ تازه متوقف می‌شود تا reset. | Tracing را روشن کنید ولی sampling و حجم payload را کنترل کنید؛ خروجی بزرگ model/tool لاگ نکنید. |
| KV backend برای Durable Objects | **خیر** | Free فقط SQLite-backed DO را پشتیبانی می‌کند. | برای Agents SDK مشکلی نیست، چون الگوی جدید DOهای SQLite است؛ namespaceهای KV عادی هنوز Free هستند ولی سهمیهٔ خودشان را دارند. |

> اعداد بالا براساس صفحات قیمت/محدودیت رسمی Cloudflare بررسی‌شده در **2026-12-15** هستند؛ حساب، محصول و سیاست مصرف هر سرویس جداگانه‌اند. در این برنامه، برای هر quota سقف/هشدار می‌گذاریم و پس از رسیدن به آن کار را متوقف یا محدود می‌کنیم.

### 8.3 بهترین پیکربندی‌های پیشنهادی برای Free

#### گزینه A — چت‌بات/دستیار سبک (پیشنهاد برای شروع)

- **Think** (اگر حافظهٔ بهتر، FTS5، جلسات شاخه‌ای و زیرعامل می‌خواهید) یا **`AIChatAgent`** (اگر مسیر ساده‌تری می‌خواهید) روی SQLite DO.
- مدل از **Workers AI با quota رایگان روزانه**؛ از مدل‌های قابل‌استفاده در Free شروع کنید و مصرف neuron را در Dashboard ببینید.
- `@cloudflare/computer` فقط برای فایل‌های Workspace و ابزارهای `read/write/edit/grep`؛ **backend اجرایی نصب نکنید**.
- ابزارهای سفارشی کوچک و مشخص در خود Worker/Agent، نه اجرای کد تولیدشده توسط مدل.
- Skills از `skills.manifest()`، Workspace یا R2؛ دستورالعمل و reference فایل مجاز، ولی script runner خاموش.

**چرا؟** این مسیر بیشتر قابلیت محصولی Think (جلسه، پیام پایدار، چت و context) را می‌دهد، بی‌آنکه به Container یا Dynamic Worker وابسته شود. اگر سادگی از امکانات اضافهٔ Think مهم‌تر است، `AIChatAgent` گزینهٔ ساده‌تر و کم‌امکانات‌تری است؛ Think و Skills همچنان Experimental هستند.

#### گزینه B — عامل بادوام‌تر با quota رایگان

- **Pi / `PiHarness` + Durable Object SQLite**؛ Pi در مستندات رسمی Cloudflare نقطهٔ شروع پیشنهادی است و turn نیمه‌تمام را بازیابی می‌کند.
- **Workers AI مدل Free**؛ مدل ثالث فقط اگر سهمیهٔ رایگانش جداگانه تأیید شده باشد.
- فایل‌ها و مهارت‌ها در Workspace، R2 یا manifest؛ ابزارهای معمولی read/search/fetch؛ بدون `exec`, shell, Code Mode یا اجرای کد مدل.
- استفاده از `WebSocket Hibernation API` و مهارت‌های idempotent کمک می‌کند مصرف DO و خطر تکرار اثر جانبی کم شود.

**چرا؟** Pi برای دوام turn مناسب‌تر است؛ در عوض peer dependencyهای Pi و Experimental بودن `Pi Durable` را باید پذیرفت. اگر نیاز به `@cloudflare/computer` برای فایل دارید، خود filesystem روی DO بماند؛ backend کد جاوااسکریپت را حذف کنید تا Worker Loader لازم نشود.

#### گزینه C — مرور/منابع وب سبک

برای دریافت متن عادی از صفحه، از `fetch`/`web_fetch` با محدودیت تعداد URL و timeout استفاده کنید. اگر واقعاً مرورگر headless لازم است، Browser Run Quick Actions را فقط برای نمونه‌گیری‌های کوتاه (10 دقیقه/روز) در نظر بگیرید؛ از sessionهای بلند یا CDP automation حجیم روی Free پرهیز کنید. Browser agent کامل در SDK ممکن است Worker Loader بخواهد.

#### گزینه D — اجرای ناهم‌زمان TypeScript با GitHub Actions (نامزد PoC، نه مسیر مصوب)

- Agent یک revision را در branch یا repository جداگانه قرار می‌دهد و `workflow_dispatch` را برای همان ref فراخوانی می‌کند؛ workflow کد را در runner جداگانهٔ GitHub اجرا می‌کند، تست/محدودیت‌های لازم را اعمال می‌کند و نتیجه را با artifact یا callback برمی‌گرداند.
- این گزینه برای اجرای پس‌زمینه‌ای که می‌تواند منتظر بماند مناسب‌تر از اجرای فوری در هر turn است؛ GitHub Actions جایگزین مستقیم Runtime یا Dynamic Workers نیست.
- پیش از واردکردن آن به برنامه، visibility مخزن و سهمیهٔ runner را بررسی و یک PoC انتها‌به‌انتها اجرا کنید. اگر استفاده در سهمیهٔ موجود جا نشود، اجرای TypeScript خارج از دامنه می‌ماند؛ در این برنامه خرید/ارتقای پلن جایگزین نیست.
- کد تولیدشده را در مخزن جدا، بدون secrets تولیدی و با حداقل مجوزهای `GITHUB_TOKEN` اجرا کنید؛ برای اجرای مؤثر روی محصول یا merge، بازبینی/تأیید انسانی بگذارید. جزئیات [workflow_dispatch](https://docs.github.com/actions/using-workflows/events-that-trigger-workflows)، [runnerها](https://docs.github.com/actions/using-jobs/choosing-the-runner-for-a-job) و [امنیت Actions](https://docs.github.com/actions/security-guides/security-hardening-for-github-actions) را پیش از اجرا بررسی کنید.

**معیار پذیرش PoC:** اجرای branch ایزوله با وابستگی‌های pin‌شده، نبود دسترسی به secrets/دادهٔ تولید، دریافت نتیجه در Agent، و تأخیر/سهمیهٔ قابل‌قبول برای کار پس‌زمینه. تا پیش از موفقیت این آزمون، GitHub Actions فقط نامزد بررسی است، نه قابلیت تضمین‌شدهٔ محصول.

### 8.4 مرزبندی قابلیت Free و محدودیت‌های آن

1. **محدودیت را زیرساخت تعیین می‌کند.** Think/Pi/OpenCode می‌توانند از DO SQLite در محدودهٔ quota استفاده کنند؛ `ContainerHarness` و اجرای کدِ Dynamic Worker جزو این برنامه نیستند.
2. **مدل سهمیهٔ جدا دارد.** Workers AI در Free محدود است؛ AI Gateway به‌تنهایی inference مدل ثالث را رایگان نمی‌کند.
3. **Skills بدون اجرای script همچنان مفیدند.** `SKILL.md`، reference و catalog مبتنی بر Files/R2/manifest، بدون `run_skill_script` در Worker، قابل استفاده‌اند.
4. **به مصرف پس از quota اتکا نکنید.** Free ممکن است پس از رسیدن به محدودیت روزانه درخواست‌ها را تا reset متوقف کند؛ برای هر سرویس سقف، هشدار و رفتار توقف تعریف کنید.
5. **در یک حساب چند Agent، سهمیهٔ حساب مشترک است.** برای تست/دموی شخصی، ترافیک روزانه، neurons، DO rows، browser time و log ingestion را جدا پایش کنید.

### 8.5 منابع رسمی سهمیه‌ها و محدودیت‌ها

- [Workers Pricing](https://developers.cloudflare.com/workers/platform/pricing/) · [Workers Limits](https://developers.cloudflare.com/workers/platform/limits/)
- [Durable Objects Pricing](https://developers.cloudflare.com/durable-objects/platform/pricing/) · [Durable Objects Limits](https://developers.cloudflare.com/durable-objects/platform/limits/)
- [Containers Pricing](https://developers.cloudflare.com/containers/platform/pricing/) · [Containers overview](https://developers.cloudflare.com/containers/)
- [Dynamic Workers Pricing](https://developers.cloudflare.com/dynamic-workers/pricing/) · [Computer Workspace](https://developers.cloudflare.com/agents/tools/filesystem/)
- [Workers AI Pricing](https://developers.cloudflare.com/workers-ai/platform/pricing/) · [AI Gateway Pricing](https://developers.cloudflare.com/ai-gateway/reference/pricing/)
- [Browser Run Pricing](https://developers.cloudflare.com/browser-rendering/platform/pricing/) · [Browser Run Limits](https://developers.cloudflare.com/browser-rendering/limits)
- [R2 Pricing](https://developers.cloudflare.com/r2/pricing/) · [Workflows Pricing](https://developers.cloudflare.com/workflows/reference/pricing/) · [Observability Pricing](https://developers.cloudflare.com/observability/pricing/)
- GitHub Actions: [workflow_dispatch](https://docs.github.com/actions/using-workflows/events-that-trigger-workflows) · [runnerها](https://docs.github.com/actions/using-jobs/choosing-the-runner-for-a-job) · [محدودیت‌ها و مصرف](https://docs.github.com/actions/reference/usage-limits-billing-and-administration) · [امنیت](https://docs.github.com/actions/security-guides/security-hardening-for-github-actions)
