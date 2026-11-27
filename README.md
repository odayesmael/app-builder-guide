# Mobile App Playbook — a Claude skill

A complete, practical guide for anyone who wants to build and launch a mobile app (iPhone + Android), learned from shipping a real AI app to both stores as a solo founder working with an AI coding agent.

**What's inside**
- The right order of steps, from idea to live app
- A proven stack and the libraries you need (Expo, React Native, Supabase, RevenueCat…)
- Strategy: niche, naming, pricing, unit economics, MVP scope
- AI features: picking models, controlling cost, quotas, consent
- A security checklist to run before every release
- App Store and Google Play: builds, review notes, common rejections and how we got past them (including a won appeal), the 12-testers rule, EU trader status
- Onboarding & UX that keeps users
- A $0 marketing plan
- How to work with an AI coding agent safely

## Install

**Claude Code (personal skill):**
```bash
git clone https://github.com/odayesmael/app-builder-guide ~/.claude/skills/mobile-app-playbook
```
Then just ask: *"I want to build an app for …"* — Claude loads the playbook automatically.

**Claude.ai:** zip the folder and upload it under Settings → Capabilities → Skills.

## Structure
```
SKILL.md                     overview, golden rules, phases
references/strategy.md       idea, niche, name, pricing, economics
references/stack.md          stack, libraries, setup order
references/backend.md        Supabase: migrations, RLS, storage, functions
references/ai-features.md    AI models, reliability, cost, consent
references/payments.md       RevenueCat, products, testing, paywall
references/security.md       release security checklist
references/release-ios.md    builds, App Store Connect, review traps, EU DSA
references/release-android.md Google Play, 12 testers × 14 days, trader status
references/ux-onboarding.md  onboarding, permissions, RTL, retention
references/marketing.md      $0 marketing plan, content system, honesty rules
references/working-with-ai.md routine and guard-rails with an AI agent
```

---

# دليل بناء التطبيقات — Skill لـ Claude

دليل عملي كامل لأي حدا بدّه يعمل تطبيق موبايل (آيفون وأندرويد) وينزّله عالمتاجر. كل اللي فيه تعلّمناه من بناء تطبيق حقيقي بالذكاء الاصطناعي ونشره على App Store وGoogle Play، بشخص واحد ومساعد برمجة ذكي.

**شو فيه:**
- الخطوات الصحيحة بالترتيب، من الفكرة لحد ما يصير التطبيق بالمتجر
- الأدوات والمكتبات اللازمة (Expo، React Native، Supabase، RevenueCat…)
- الاستراتيجية: اختيار الفئة، الاسم، الأسعار، حساب التكلفة والربح
- ميزات الذكاء الاصطناعي: كيف تختار الموديل وتتحكم بالتكلفة
- قائمة فحص الأمان (السكيوريتي) قبل كل إصدار
- أبل وجوجل: الرفض الشائع وكيف تتجاوزه، وقاعدة الـ 12 مختبِر لمدة 14 يوم
- تجربة المستخدم أول ما يفتح التطبيق
- خطة تسويق ببلاش
- كيف تشتغل مع الذكاء الاصطناعي بأمان

**التثبيت:** انسخ المجلد على `~/.claude/skills/mobile-app-playbook`، وبعدها احكي لـ Claude: «بدي أعمل تطبيق لـ…».

## License
MIT
