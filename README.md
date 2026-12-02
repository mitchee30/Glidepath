# Glidepath

[English](#english) | [中文](#中文)

## English

A fat-loss coach web app that won't let you crash diet. You put in your stats and a goal, and if the goal is too aggressive it tells you and suggests a safer pace. After that it helps with food, training and sleep: log meals with a photo, follow a training plan that gets harder on its own, and look at your weight trend instead of the day-to-day noise. Mobile-first, installable as a PWA, English and Chinese.

The name: a glide path is the slope a plane follows down to the runway. Same idea, come down at a safe slope, land on the goal, then level off into maintenance.

It's not a medical product and doesn't replace a doctor or dietitian.

### Features

- Onboarding with a feasibility check. If the goal is too fast, it offers 2-3 safe options instead (slower pace, faster but still safe, or keep the date and aim for a milestone weight).
- Health screening. Under 18, pregnant or breastfeeding, a history of eating disorders, or a BMI already under 18.5 means no fat-loss plan, just help resources.
- Food log: photo recognition (calorie range per item, every item editable), a built-in table of 112 common Chinese and Western foods, recent foods, and "same as yesterday".
- Weight chart with a 7-day average. After about 1 kg of change it suggests updating your calorie target, and once you reach the goal it moves you to maintenance.
- Training plan built from 28 exercises based on your equipment, schedule and injuries. Rest timer, automatic progression, demo photos from [free-exercise-db](https://github.com/yuhonas/free-exercise-db).
- Camera rep counting for squats and push-ups with [MediaPipe](https://github.com/google-ai-edge/mediapipe), running in the browser so the video never leaves the phone. Half reps don't count.
- Optional body log (all off by default): waist, menstrual cycle, sleep quality, water.
- Export all data, delete account, dark mode, kg / jin / lb, and a demo account with 4 weeks of sample data.

### Safety rules

These live in `public/js/core/plan.js`. The server checks them again when a plan is saved, and a unit test runs 400 random profiles against them.

| Rule | Value |
|---|---|
| Max weekly loss | 1% of body weight (the "steady" pace is 0.5%) |
| Min daily intake | never below resting metabolism, and at least 1200 kcal (women), 1500 (men), 1350 (other) |
| Goal weight | BMI 18.5 or higher |
| Resting metabolism | Mifflin-St Jeor x activity factor |
| Protein | 1.6-2.2 g per kg of goal weight |

Eating-disorder help lines are in `RESOURCES` in `public/js/pages/shared.js` (NEDIC for Canada, the National Alliance for Eating Disorders for the US). Change them if you deploy it somewhere else.

### Run it

Needs Node.js 22.13+. The database is Node's built-in SQLite, so there's nothing native to compile (Node 22 prints an "experimental" warning, which is fine).

```bash
npm install
npm start          # http://localhost:3000
```

Without an API key, photo recognition runs in demo mode and returns fixed sample results. For real recognition, put `ANTHROPIC_API_KEY` (or `OPENAI_API_KEY`) in a `.env` file. All the settings are listed in `.env.example`. Photos are shrunk to 1024 px before upload and thrown away after recognition. Set a spending limit on your API account.

### Tests

```bash
npm test                          # 102 unit + API tests
npx playwright install chromium   # once
npm run e2e                       # 16 browser tests at phone size
```

The rep-counting tests use landmarks MediaPipe actually found on the demo photos (`test/fixtures/pose-frames.json`), so the thresholds are checked against real model output.

### Deploy

There's a `render.yaml` (New -> Blueprint on Render). Heads up: on Render's free plan the disk isn't persistent, so every restart wipes the SQLite database. For real use you need a persistent disk and `DB_PATH` pointing at it.

### Privacy

- Passwords are hashed with scrypt; only hashes of session tokens are stored.
- Write requests need a custom header (CSRF protection), cookies are HttpOnly and SameSite=Lax.
- Each account can only see its own data, and there are API tests for that.
- Camera counting runs entirely in the browser.
- The database isn't encrypted by the app, so put it on an encrypted disk in production.

### Layout

```
server/          Express app, API routes, data access, photo recognition, auth, SQLite schema
public/js/core/  logic shared by browser and server (plan, nutrition, foods, trend, training, reps, body, cycle)
public/js/       pages, camera screen, charts, translations
test/            unit, api, e2e
```

### To do

- More body log items and camera counting for lunges and planks
- Bigger food database, barcode scanning
- An iOS app with HealthKit

### License

MIT. Third-party work (free-exercise-db photos, MediaPipe, the Archivo font) is listed in `THIRD_PARTY_NOTICES.md`. Food values come from USDA FoodData Central and common Chinese food-composition tables; Chinese dishes vary a lot, so treat them as estimates.

---

## 中文

一个不让你乱减的减脂网页应用。填好身体数据和目标，如果目标太急，它会直接告诉你，并给出更安全的节奏。之后从饮食、训练、作息三方面帮你：拍照记饮食，训练计划会自己慢慢加量，看体重趋势而不是每天的波动。手机优先，可以添加到主屏幕，中英双语。

名字的意思：Glidepath 是飞机降落时的下滑道。减重也一样，按安全的坡度往下走，到目标后改平，进入维持期。

它不是医疗产品，不能代替医生或营养师。

### 功能

- 建档时做可行性检查：目标太快就不照做，给 2-3 个安全的方案。
- 健康筛查：未满 18 岁、怀孕或哺乳、有进食障碍史、BMI 已低于 18.5 的，不生成减脂计划，只给求助资源。
- 饮食记录：拍照识别（每样食物给热量范围，可以改）、内置 112 种常见中西餐、常吃的一键添加、复制昨天的一餐。
- 体重图有 7 天平均线；变化约 1 公斤时提醒更新热量目标，到达目标后进入维持期。
- 训练计划：按器材、时间和伤病从 28 个动作里生成，有组间倒计时，会自动加量，动作示范图来自 free-exercise-db。
- 摄像头计数：深蹲和俯卧撑，用 MediaPipe 在浏览器里识别，画面不离开手机，蹲不够低的不算。
- 可选的身体记录（默认都关）：腰围、生理期、睡眠质量、饮水。
- 导出数据、删除账号、深色模式、公斤/斤/磅、带 4 周示例数据的演示账号。

### 安全规则

写在 `public/js/core/plan.js`，服务器保存计划时会再检查一遍，单元测试用 400 组随机数据检查过。

| 规则 | 数值 |
|---|---|
| 每周最多减 | 体重的 1%（稳妥节奏是 0.5%） |
| 每天最少吃 | 不低于基础代谢，且女性 ≥ 1200、男性 ≥ 1500、其他 ≥ 1350 大卡 |
| 目标体重 | BMI 不低于 18.5 |
| 基础代谢 | Mifflin-St Jeor 公式 × 活动系数 |
| 蛋白质 | 目标体重 × 1.6-2.2 克 |

进食障碍求助热线在 `public/js/pages/shared.js` 的 `RESOURCES` 里（加拿大 NEDIC、美国 National Alliance for Eating Disorders），面向其他地区要换成当地的。

### 本地运行

需要 Node.js 22.13 以上，数据库用 Node 自带的 SQLite。

```bash
npm install
npm start          # http://localhost:3000
```

没有 API key 时拍照识别是演示模式，返回固定的示例结果。要真识别，在 `.env` 里填 `ANTHROPIC_API_KEY`（或 `OPENAI_API_KEY`），所有配置见 `.env.example`。照片上传前缩到 1024 像素，识别完就丢掉。记得在 API 后台设好花费上限。

### 测试

```bash
npm test                          # 102 个单元 + 接口测试
npx playwright install chromium   # 只需一次
npm run e2e                       # 16 个手机尺寸的浏览器测试
```

### 部署

有 `render.yaml`，在 Render 上选 New -> Blueprint 就行。注意免费版硬盘不持久，每次重启 SQLite 都会清空；真给人用需要持久盘，并把 `DB_PATH` 指过去。

### 隐私

密码用 scrypt 哈希，会话 token 只存哈希；写请求要带自定义请求头防 CSRF；每个账号只能看到自己的数据（有接口测试）；摄像头计数全在浏览器里做；数据库本身没加密，生产环境要放在加密磁盘上。

### 许可证

MIT。第三方内容（free-exercise-db 图片、MediaPipe、Archivo 字体）见 `THIRD_PARTY_NOTICES.md`。食物数据来自 USDA FoodData Central 和常见中国食物成分表，中式菜品差别很大，只当估算。
