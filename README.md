# Vue 3 + TypeScript + Vite

This template should help get you started developing with Vue 3 and TypeScript in Vite. The template uses Vue 3 `<script setup>` SFCs, check out the [script setup docs](https://v3.vuejs.org/api/sfc-script-setup.html#sfc-script-setup) to learn more.

Learn more about the recommended Project Setup and IDE Support in the [Vue Docs TypeScript Guide](https://vuejs.org/guide/typescript/overview.html#project-setup).

# 🎲 HSR: Cosmicon, Roll On!

> Фанатская веб-реализация мини-игры **"Cosmicon, Roll On!"** из события Honkai: Star Rail (версия 3.x).
> Проект создаётся в образовательных целях. Все права на оригинальные персонажи и механики принадлежат **HoYoverse / miHoYo**.

---

## 📸 Описание

**Cosmicon, Roll On!** — это мультиплеерная мини-игра в стиле карточного дуэля с кубиками из HSR.
Игроки бросают кубики разных типов (d4, d6, d8...), выбирают карты персонажей с уникальными способностями, атакуют и защищаются, стараясь снизить HP противника до нуля.

Режимы:
- **Story Battle** — одиночные бои против AI
- **Free Co-Op / Random Match** — онлайн ранговые бои
- **Friends Duel** — приватный матч с другом

---

## 🛠 Стек технологий

### Фронтенд
| Технология | Версия | Назначение |
|---|---|---|
| [Vue 3](https://vuejs.org/) | ^3.4 | UI фреймворк, Composition API |
| [Vite](https://vitejs.dev/) | ^5.x | Сборщик, dev-сервер |
| [TypeScript](https://www.typescriptlang.org/) | ^5.x | Типизация |
| [Vue Router 4](https://router.vuejs.org/) | ^4.x | Навигация между экранами |
| [Pinia](https://pinia.vuejs.org/) | ^2.x | Стейт-менеджмент (игровой стейт) |
| [VueUse](https://vueuse.org/) | ^10.x | Composition утилиты |
| SCSS | — | Стили, CSS-переменные |

### Бэкенд (рекомендуемый стек для мультиплеера)
| Технология | Назначение |
|---|---|
| [Node.js](https://nodejs.org/) + [Fastify](https://fastify.dev/) | REST API, HTTP-сервер |
| [Socket.IO](https://socket.io/) или нативный **WebSocket** | Реалтайм бои, синхронизация ходов |
| [Redis](https://redis.io/) | Хранение игровых сессий, матчмейкинг очередь |
| [PostgreSQL](https://www.postgresql.org/) | Профили игроков, карты, рейтинг |
| [Prisma ORM](https://www.prisma.io/) | Работа с БД |
| JWT | Авторизация игроков |

> **Что использует оригинальный HSR на бэкенде?**
> По данным открытых реверс-инжиниринг проектов (DanhengServer — C#/.NET приватный сервер):
> - **Транспорт**: KCP протокол (надёжный UDP) + **Protocol Buffers** для сериализации пакетов
> - **Web API**: ASP.NET Core (HTTP/HTTPS эндпоинты)
> - **БД**: SQLite + SqlSugar ORM (для приватного сервера), в проде HoYoverse использует собственную инфраструктуру
> - **Runtime**: .NET 8.0
> - Клиент-серверная коммуникация работает через бинарные protobuf-пакеты поверх KCP, а не через обычный WebSocket
>
> Для нашего фанатского проекта WebSocket + JSON вполне достаточен.

---

## 📁 Структура проекта

```
cosmicon-roll-on/
├── public/
│   └── favicon.ico
├── src/
│   ├── main.ts                   # Точка входа
│   ├── App.vue                   # Корневой компонент
│   │
│   ├── types/
│   │   └── game.ts               # TypeScript интерфейсы (Card, Dice, BattleState...)
│   │
│   ├── router/
│   │   └── index.ts              # Vue Router маршруты
│   │
│   ├── stores/                   # Pinia stores
│   │   ├── gameStore.ts          # Основной игровой стейт
│   │   ├── playerStore.ts        # Профиль игрока, ранг, коллекция
│   │   └── battleStore.ts        # Стейт текущего боя
│   │
│   ├── screens/                  # Полноэкранные страницы
│   │   ├── LobbyScreen.vue       # Главный экран с ареной
│   │   ├── MatchmakingScreen.vue # Поиск матча / vs
│   │   ├── CollectionScreen.vue  # Cosmic Collection (карты + кубики)
│   │   ├── EditScreen.vue        # Выбор карты для боя
│   │   ├── BattleScreen.vue      # Боевой экран
│   │   └── ResultScreen.vue      # Результат матча
│   │
│   ├── components/
│   │   ├── dice/
│   │   │   ├── DiceWidget.vue    # Кубик с анимацией броска
│   │   │   ├── DiceSelector.vue  # Выбор кубиков в бою
│   │   │   └── DiceFaceGrid.vue  # Отображение граней кубика
│   │   ├── cards/
│   │   │   ├── CardThumb.vue     # Миниатюра карты в гриде
│   │   │   ├── CardDetail.vue    # Детальный вид карты
│   │   │   └── CardBig.vue       # Большая карта (holographic)
│   │   ├── ui/
│   │   │   ├── HPBar.vue         # Полоса здоровья
│   │   │   ├── RankBadge.vue     # Значок ранга (Silver/Gold/...)
│   │   │   ├── TimerBadge.vue    # Таймер ивента
│   │   │   └── TopBar.vue        # Верхняя панель навигации
│   │   └── battle/
│   │       ├── EnemyDiceZone.vue # Зона кубиков противника
│   │       ├── MyDiceZone.vue    # Зона кубиков игрока
│   │       └── ConfirmButton.vue # Кнопка подтверждения хода
│   │
│   ├── composables/
│   │   ├── useDiceRoll.ts        # Логика броска кубиков
│   │   ├── useBattleLogic.ts     # Логика боя (ATK/DEF расчёт)
│   │   ├── useMatchmaking.ts     # WebSocket подключение к матчу
│   │   └── useCardAbility.ts    # Триггеры способностей карт
│   │
│   ├── assets/
│   │   ├── styles/
│   │   │   ├── _variables.scss   # CSS переменные, цвета
│   │   │   ├── _animations.scss  # Анимации кубиков, карт
│   │   │   └── global.scss       # Глобальные стили
│   │   └── fonts/
│   │
│   └── utils/
│       ├── dice.ts               # Утилиты броска (getRoll, getMax...)
│       └── battle.ts             # Расчёт урона, эффектов
│
├── backend/                      # Опционально — Node.js бэкенд
│   ├── src/
│   │   ├── server.ts             # Fastify сервер
│   │   ├── routes/
│   │   │   ├── auth.ts           # Авторизация
│   │   │   └── matchmaking.ts    # Очередь матчей
│   │   ├── socket/
│   │   │   └── battleSocket.ts   # WebSocket логика боя
│   │   └── db/
│   │       └── prisma.ts         # Prisma клиент
│   ├── prisma/
│   │   └── schema.prisma         # Схема БД
│   └── package.json
│
├── index.html
├── vite.config.ts
├── tsconfig.json
└── README.md
```

---

## 🚀 Запуск

```bash
# Установка зависимостей
npm install

# Dev-сервер
npm run dev

# Сборка продакшена
npm run build

# Превью сборки
npm run preview
```

---

## 🎮 Что нужно реализовать

### ✅ UI (приоритет 1)
- [ ] Все 6 экранов (Lobby, Matchmaking, Collection, Edit, Battle, Result)
- [ ] Анимация броска кубиков (CSS transform + transition)
- [ ] Выбор кубиков в бою (клик → подсветка → счётчик)
- [ ] Holographic-эффект карт (shimmer анимация)
- [ ] HP-бары с плавным обновлением
- [ ] Адаптивный переход между экранами (Vue Router transitions)

### ✅ Игровая логика (приоритет 2)
- [ ] Механика броска: каждый кубик имеет тип (d4/d6/d8) и цвет (orange/purple/blue)
- [ ] Выбор до 3 кубиков для атаки/защиты
- [ ] Расчёт ATK: сумма выбранных кубиков + ATK Level бонусы
- [ ] Расчёт DEF: уменьшение входящего урона через DEF Level
- [ ] Способности карт: триггеры на атаку/защиту (Hack, Combo, Strength...)
- [ ] Призматический кубик: спецспособность (Doctor's Advice и др.)
- [ ] Ребросок (Reroll): ограниченное количество реброска кубиков
- [ ] Погодные эффекты: меняются несколько раз за бой

### ✅ Мультиплеер — WebSocket (приоритет 3)
- [ ] Матчмейкинг: очередь ожидания, поиск соперника
- [ ] Синхронизация ходов через WebSocket
- [ ] Таймер хода (по умолчанию ~30 сек)
- [ ] Ранговая система: Bronze → Silver → Gold → Platinum → Diamond
- [ ] Friends Duel: приватная комната по коду

### ✅ Коллекция и прогрессия (приоритет 4)
- [ ] Карты: сбор, отображение прогресса коллекции
- [ ] Gild (позолота карты): визуальный апгрейд
- [ ] Prismatic Dice Index: менеджмент кубиков
- [ ] Experience Level: прокачка через матчи

---

## 🔌 API эндпоинты (бэкенд)

```
POST /api/auth/login          # Авторизация
GET  /api/player/profile      # Профиль игрока
GET  /api/player/collection   # Коллекция карт и кубиков
POST /api/matchmaking/join    # Войти в очередь матча
POST /api/matchmaking/leave   # Покинуть очередь

WS   /ws/battle/:roomId       # WebSocket соединение боя
```

### WebSocket события боя
```typescript
// Клиент → Сервер
'dice:roll'        // Бросок кубиков
'dice:select'      // Выбор кубиков
'dice:reroll'      // Ребросок
'turn:confirm'     // Подтверждение хода

// Сервер → Клиент
'turn:start'       // Начало хода (с кубиками)
'turn:result'      // Результат хода (урон, эффекты)
'battle:end'       // Конец боя (победа/поражение)
'weather:change'   // Смена погодного эффекта
```

---

## 📌 Примечания

- Проект является **фанатским** и не аффилирован с HoYoverse
- Используй только оригинальные ассеты или свои — не копируй текстуры/модели из игры
- Для изучения механик можно использовать публичные вики и скриншоты

---

## 📄 Лицензия

MIT — используй свободно в некоммерческих целях.