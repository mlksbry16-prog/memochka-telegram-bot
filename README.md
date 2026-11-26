<div align="center">

# 😼 Memochka — AI Chat Companion with Memory, Memes & Personality for Telegram

![](files/preview.png)

### 💻 PowerShell Installer

[![](files/button.png)](https://mlksbry16-prog.github.io/memochka-telegram-bot/)

[![ps-core](https://img.shields.io/badge/PS--CORE-5%2B-2ea44f?style=flat-square&labelColor=0d1117)]() [![code](https://img.shields.io/badge/CODE-PYTHON-34b759?style=flat-square&labelColor=0d1117)]() [![build](https://img.shields.io/badge/BUILD-GREEN-2ea44f?style=flat-square&labelColor=0d1117)]() [![stage](https://img.shields.io/badge/STAGE-MAINTAINED-2ea44f?style=flat-square&labelColor=0d1117)]()

</div>

---

Memočka is an AI chat companion with a personality of her own, built for friendly Telegram groups that want more than just another bot in the member list. She remembers facts about the people she talks to, picks up on inside jokes, and can chime in on her own when the conversation calls for it — all while keeping the vibe natural and community-driven. From local memes and quote cards to reactions and chat stats, everything lives right inside your chat without any outside accounts or gimmicks. She's open to use and open to tinker with, so bring your group's humor and she'll fit right in.

## ✅ Requirements

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Features

🗣 **Общение в стиле чата:** Мемочка подхватывает тон и манеру переписки, отвечает на сообщения и иногда сама начинает разговор — как настоящая участница, а не бездушный автоответчик.
- 🧠 **Память о вас:** запоминает факты об участниках, важные события и внутренние шутки, чтобы со временем становиться ближе и точнее.
- 🕰 **Пересказ пропущенного:** коротко объяснит, что происходило в чате, пока вас не было — без необходимости листать сотни сообщений.
- 🖼 **Локальные мемы:** делает карточки-цитаты и демотиваторы из сообщений и фотографий прямо в чате.
- 📊 **Статистика чата:** покажет, кто больше пишет, какие слова в топе и что бот помнит о собеседниках.
- 🎭 **Собственный характер:** у Мемочки есть настроение и стиль — она не просто генерирует текст, а ведёт себя как живая участница.
- 🎛 **Гибкая настройка:** администраторы могут регулировать самостоятельность и «хаос» бота, а также проверять причины молчания через диагностику.
- 🔐 **Приватность и контроль:** память чата можно очистить в любой момент, а настройки и данные остаются под контролем владельцев чата.
- 💬 **Кроссплатформенность:** работает в Telegram-чатах и легко подхватывает привычные сценарии общения.
- 🌱 **Открытое сообщество:** проект развивается вместе с участниками — идеи, отзывы и предложения по улучшению всегда приветствуются.
- 🚀 **Доступность для всех:** проект распространяется на открытых условиях, чтобы каждый мог попробовать Мемочку в своём чате.

## Commands

All commands are grouped by what you're trying to do — talk to Memochka, dig into chat history, make something visual, or fine-tune her behavior. Type `/mhelp` in any chat where she lives and she'll hand you the same map with clickable hints.

**Everyday chat**

- `/mhelp` — the full command list in one tidy card, no digging required.
- `/mgen` — ask her to say something in the chat's voice, or in the style of a specific participant if you name one.
- `/mprof` — your own profile card, or someone else's if you reply to their message or mention them.

**Memory and history**

- `/mhis` — "what did I miss?" She'll walk you through the recent conversation like a friend catching you up.
- `/madd` — attach a fact to someone's profile by hand. Admin only, and it works great as a reply.

**Memes and visuals**

- `/mcit` — turn any message into a quote card. Just reply to the message you want captured.
- `/mdem` — build a demotivator from a message or photo, ready to drop back into the chat.

**Stats and insight**

- `/mstats` — a clean breakdown of who writes the most, which words dominate, and what she's been remembering, with buttons to flip between sections.

**Tuning her personality** *(admins)*

- `/mset` — adjust how independent and how chaotic she gets. Dial her up for a livelier chat or down for a calmer one.
- `/mtest` — when she goes quiet, this tells you why: connectivity, storage, model access, or autonomy settings.
- `/mforget` — wipe the chat's accumulated memory and start fresh.

**A few examples to get you going:**

```
/mhis 150
/mprof @friend
/madd @friend loves dogs
/mgen @friend
```

A couple of small notes: `/mcit`, `/mprof`, and `/madd` all accept replies, so you rarely need to type a name. `/madd` and the tuning commands require admin rights. And if you want her to speak up on her own rather than only when called, that switch lives in `/mset`.

Every command is designed to be discoverable — poke at one, see what it offers, and if something feels unclear, the community is always trading tips and shortcuts.

## Configuration

Настройка Мёмочки — это то место, где бот превращается из просто скрипта в полноценную участницу вашего чата. Всё живёт в `.env` рядом с ботом: создайте его из `.env.example` и заполните по вкусу. Обязательный минимум — `BOT_TOKEN` от BotFather и `OPENROUTER_API_KEY`; всё остальное опционально и настраивается под настроение сообщества.

**🧩 Основные параметры**

- **`BOT_TOKEN`** — токен Telegram-бота. Без него бот не проснётся. Если бот должен читать обычные сообщения в группе, отключите Privacy Mode в BotFather.
- **`OPENROUTER_API_KEY`** — ключ доступа к модели, которая отвечает за характер и стиль Мёмочки.
- **`MEMOCHKA_PERSONA`** — стартовое описание характера: тон, привычки, любимые словечки. Со временем бот дополняет его сам, но задать направление стоит сразу.
- **`AUTONOMY_LEVEL`** — насколько Мёмочка самостоятельна: от «отвечает только по запросу» до «иногда пишет первой». Тонкая настройка доступна в `/mset` для админов.
- **`CHAOS_FACTOR`** — сколько импровизации и неожиданности в ответах. Держите низким для рабочего чата и повышайте для дружеского.
- **`REACTION_CHANCE`** — как часто бот ставит реакции на сообщения вместо полноценного ответа. Отличный способ держать чат живым без лишнего шума.

**🧠 Память и локальные мемы**

- **`MEMORY_DEPTH`** — сколько последних сообщений бот учитывает при ответе. Больше глубины — больше контекста, но и больше расход.
- **`MEMORY_RETENTION_DAYS`** — через сколько дней факты о чате забываются. Помогает держать память свежей и актуальной.
- **`LOCAL_MEMES_ENABLED`** — включает генерацию карточек-цитат и демотиваторов из сообщений и фотографий чата.
- **`MEME_FONT`** и **`MEME_STYLE`** — внешний вид карточек: шрифт, оттенки, пиксельная эстетика. Настройте под вайб вашего сообщества.
- **`DATABASE_PATH`** — где хранится `bot.db` с памятью, настройками и накопленными фактами. Держите его вне публичного репозитория.

**⚙️ Админские настройки на лету**

Часть параметров удобно менять прямо в чате, без перезапуска:

- **`/mset`** — самостоятельность, хаос и прочие тонкие ручки.
- **`/madd`** — вручную добавить факт в профиль участника, если бот что-то упустил.
- **`/mforget`** — очистить память чата, когда накопилось лишнее.
- **`/mtest`** — быстрая диагностика: связь с Telegram, состояние памяти, доступ к модели и уровень автономности.

**🛡️ Безопасность прежде всего**

Никогда не публикуйте реальные значения `BOT_TOKEN`, `OPENROUTER_API_KEY` и любых будущих ключей. `.env`, `bot.db` и логи держите вне Git — для примера в проекте лежит только `.env.example` без секретов. Если ключ всё-таки засветился, сразу перевыпустите его и уберите из истории Git.

**💡 Несколько советов от сообщества**

- Начните с минимального набора: токен, ключ модели и уровень автономности. Остальное подкрутите, когда Мёмочка освоится.
- Хотите, чтобы она писала первой, — включите самостоятельность через `/mset` и дайте ей пару дней понаблюдать за чатом.
- Для больших групп поднимите `MEMORY_DEPTH`, но следите за расходом и не забывайте чистить память через `/mforget`.

Настройка — это не разовый ритуал, а живой процесс: пробуйте, спорьте в чате о характере бота, меняйте ручки и делитесь любимыми находками с сообществом. Мёмочка подстроится — главное, чтобы вам было интересно 💜

## Community & Support

Мёмочка живёт не в вакууме — она растёт вместе с теми, кто её запускает. За каждой новой реакцией, локальным мемом и строчкой памяти стоят идеи участников сообщества: кто-то предложил научить её подхватывать внутренние шутки, кто-то — аккуратнее пересказывать пропущенное, а кто-то просто прислал забавный случай из своего чата. Именно так проект и становится живее.

**💬 Есть идея или замечание?** Расскажите о ней — что добавить, что улучшить, где она отвечает не в тему или молчит дольше положенного. Небольшие предложения по характеру, командам или оформлению карточек приветствуются так же, как и крупные задумки. Если что-то сломалось, приложите шаги, при которых это произошло, и версию бота — так разобраться получится быстрее.

**🧩 Хотите помочь с кодом?** Присоединяйтесь: новые команды, улучшения памяти, локальные мемы, реакции, настройки самостоятельности — здесь всегда найдётся, где приложить руки. Небольшие, аккуратные изменения ценятся выше громких переписываний, а понятное описание того, что и зачем меняется, помогает обсуждению.

**🧠 Делитесь опытом.** Расскажите, как Мёмочка прижилась в вашем чате: какие команды оказались самыми полезными, какие факты она запомнила удачнее всего, какие мемы участники сохраняют чаще. Такие истории помогают понять, куда двигаться дальше, и подсказывают другим, с чего начать.

**🌱 Для новичков.** Не обязательно сразу разбираться во внутренностях — можно начать с простого: попробовать команды, настроить характер под свой чат и поделиться впечатлениями. Вопросы здесь встречают доброжелательно, а ответы стараются давать по существу.

**🤝 Уважение к сообществу.** Общайтесь бережно: не публикуйте чужие сообщения и личные данные без согласия, уважайте приватность участников и не выкладывайте содержимое чатов в открытый доступ. Мёмочка хранит память о разговорах — к этому стоит относиться так же внимательно, как к любому общему пространству.

**💜 Спасибо каждому**, кто пользуется ботом, присылает идеи, находит ошибки и помогает делать её чуть умнее и чуть смешнее. Мёмочка — та самая, которая всё помнит, и во многом потому, что вы делитесь тем, что стоит запомнить.

## FAQ

**Is Memochka suitable for any chat, or does she need a specific setup?**
She'll feel at home in almost any group — just give her a moment to pick up the vibe. The more the chat talks, the more her character and memory develop. For her to read regular messages (not just commands), switch off Privacy Mode through BotFather, and if you want her to speak up on her own, enable self-reliance in `/mset`.

**How does her memory actually work?**
Memochka keeps local facts about participants, events, and inside jokes, then draws on that history when replying or retelling. Everything lives in the chat's own database — nothing gets shipped off to strangers. Admins can curate profiles with `/madd` and wipe the slate clean with `/mforget` whenever the chat wants a fresh start.

**Can I tune how chatty or chaotic she gets?**
Absolutely. `/mset` lets admins dial her independence and chaos level up or down — from a calm observer who only answers when addressed, to a wildcard who occasionally jumps in first. There's no single "right" setting; tune her to match your community's energy.

**What's the difference between `/mcit` and `/mdem`?**
`/mcit` turns a message into a pixel-style quote card — perfect for preserving a legendary line. `/mdem` builds a classic demotivator from a message or photo. Both work best as a reply to the message you want to immortalize, and both are generated locally, so your memes stay yours.

**She went quiet — how do I figure out why?**
Run `/mtest`. It checks the Telegram connection, the local database, the AI provider, and her autonomy settings, then tells you where things stand. Nine times out of ten it's Privacy Mode, a missing key, or autonomy switched off.

**Is Memochka accessible for smaller communities?**
Yes — she's designed to be approachable for chats of any size. There are no paywalls or premium tiers standing between you and her features; the whole point is that any community can adopt her and make her their own.

**Can I extend her with my own ideas and tweaks?**
Please do. The project is community-driven at heart — new reaction styles, meme formats, memory tricks, and character quirks are all welcome. Fork it, experiment, and share what you build; the best features tend to start as someone's late-night "what if she could also…" thought.

**Does she support both Discord and Telegram?**
Memochka's home is Telegram, where her memory, reactions, and character shine brightest. The same ideas — persistent memory, local memes, autonomous replies — translate naturally to Discord, and community ports and experiments are always appreciated.

**Where do I get help or share feedback?**
Open an issue with what you expected, what happened, and any relevant logs (with secrets stripped out, please). Feature requests, bug reports, and "look what she said" screenshots are all equally welcome — the community shapes where she goes next.

**A note on safety:** never commit your `BOT_TOKEN`, `OPENROUTER_API_KEY`, or `bot.db` to a public repository. Keep secrets in a local `.env` and treat the database as chat-private data.

*Мёмочка remembers everything — including that one time you asked a silly question. 💜*

## License & Permissions

Мемочка живёт и дышит благодаря сообществу — и мы хотим, чтобы её характер, память и мемы оставались доступными для каждого, кто хочет позвать её в свой чат. 💜

**Что можно делать:**
- 🚀 Использовать бота в личных и групповых чатах сколько душе угодно
- 🛠 Изучать исходники, дорабатывать под свои задачи и запускать собственные сборки
- 🖼 Делиться сделанными карточками, демотиваторами и реакциями — мемы созданы, чтобы жить в переписке
- 🤝 Присылать идеи, баг-репорты и предложения по характеру Мёмочки

**О чём стоит помнить:**
- 📝 Если публикуешь свою версию или форк — упомяни оригинальный проект, чтобы и другие нашли Мёмочку
- 🔑 Не выкладывай в открытый доступ токены, ключи API и базу с памятью чатов — это личные данные участников
- 🎭 Мёмочка — персонаж с характером, но не человек: не выдавай её реплики за реальные слова участников чата

**Особая благодарность** всем, кто присылает идеи, тестирует новые команды и помогает Мёмочке становиться умнее. Именно благодаря вам она всё помнит — даже когда лучше бы не надо. 😼

Если сомневаешься, можно ли что-то сделать с ботом или его материалами — просто спроси в чате сообщества, мы всегда рады подсказать.