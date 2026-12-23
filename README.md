# Vue 3 + TypeScript + Vite

This template should help get you started developing with Vue 3 and TypeScript in Vite. The template uses Vue 3 `<script setup>` SFCs, check out the [script setup docs](https://v3.vuejs.org/api/sfc-script-setup.html#sfc-script-setup) to learn more.

Learn more about the recommended Project Setup and IDE Support in the [Vue Docs TypeScript Guide](https://vuejs.org/guide/typescript/overview.html#project-setup).

# 🎲 HSR: Cosmicon, Roll On!

> A fan-made web implementation of the **"Cosmicon, Roll On!"** minigame from a Honkai: Star Rail event (version 3.x).
> This project is being developed for educational purposes. All rights to the original characters and mechanics belong to **HoYoverse / miHoYo**.

---

## 📸 Description

**Cosmicon, Roll On!** is an HSR multiplayer minigame featuring card duels and dice.
Players roll different types of dice (d4, d6, d8...), choose character cards with unique abilities, attack, and defend, trying to reduce their opponent's HP to zero.

Modes:
- **Story Battle** — single-player battles against AI
- **Free Co-Op / Random Match** — online ranked battles
- **Friends Duel** — a private match with a friend

---

## 🛠 Technology stack

### Frontend
| Technology | Version | Purpose |
|---|---|---|
| [Vue 3](https://vuejs.org/) | ^3.4 | UI framework, Composition API |
| [Vite](https://vitejs.dev/) | ^5.x | Bundler, development server |
| [TypeScript](https://www.typescriptlang.org/) | ^5.x | Typing |
| [Vue Router 4](https://router.vuejs.org/) | ^4.x | Navigation between screens |
| [Pinia](https://pinia.vuejs.org/) | ^2.x | State management (game state) |
| [VueUse](https://vueuse.org/) | ^10.x | Composition utilities |
| SCSS | — | Styles, CSS variables |

### Backend (recommended multiplayer stack)
| Technology | Purpose |
|---|---|
| [Node.js](https://nodejs.org/) + [Fastify](https://fastify.dev/) | REST API, HTTP server |
| [Socket.IO](https://socket.io/) or native **WebSocket** | Real-time battles, turn synchronization |
| [Redis](https://redis.io/) | Game session storage, matchmaking queue |
| [PostgreSQL](https://www.postgresql.org/) | Player profiles, cards, ranking |
| [Prisma ORM](https://www.prisma.io/) | Database access |
| JWT | Player authentication |

> **What does the original HSR use on the backend?**
> According to public reverse-engineering projects (DanhengServer — a C#/.NET private server):
> - **Transport**: KCP protocol (reliable UDP) + **Protocol Buffers** for packet serialization
> - **Web API**: ASP.NET Core (HTTP/HTTPS endpoints)
> - **Database**: SQLite + SqlSugar ORM (for the private server); HoYoverse uses its own infrastructure in production
> - **Runtime**: .NET 8.0
> - Client-server communication uses binary protobuf packets over KCP rather than a standard WebSocket
>
> WebSocket + JSON is sufficient for our fan project.

---

## 📁 Project structure

```
cosmicon-roll-on/
├── public/
│   └── favicon.ico
├── src/
│   ├── main.ts                   # Entry point
│   ├── App.vue                   # Root component
│   │
│   ├── types/
│   │   └── game.ts               # TypeScript interfaces (Card, Dice, BattleState...)
│   │
│   ├── router/
│   │   └── index.ts              # Vue Router routes
│   │
│   ├── stores/                   # Pinia stores
│   │   ├── gameStore.ts          # Main game state
│   │   ├── playerStore.ts        # Player profile, rank, collection
│   │   └── battleStore.ts        # Current battle state
│   │
│   ├── screens/                  # Full-screen pages
│   │   ├── LobbyScreen.vue       # Main screen with the arena
│   │   ├── MatchmakingScreen.vue # Match search / vs
│   │   ├── CollectionScreen.vue  # Cosmic Collection (cards + dice)
│   │   ├── EditScreen.vue        # Battle card selection
│   │   ├── BattleScreen.vue      # Battle screen
│   │   └── ResultScreen.vue      # Match result
│   │
│   ├── components/
│   │   ├── dice/
│   │   │   ├── DiceWidget.vue    # Die with roll animation
│   │   │   ├── DiceSelector.vue  # Dice selection in battle
│   │   │   └── DiceFaceGrid.vue  # Dice face display
│   │   ├── cards/
│   │   │   ├── CardThumb.vue     # Card thumbnail in a grid
│   │   │   ├── CardDetail.vue    # Detailed card view
│   │   │   └── CardBig.vue       # Large card (holographic)
│   │   ├── ui/
│   │   │   ├── HPBar.vue         # Health bar
│   │   │   ├── RankBadge.vue     # Rank badge (Silver/Gold/...)
│   │   │   ├── TimerBadge.vue    # Event timer
│   │   │   └── TopBar.vue        # Top navigation bar
│   │   └── battle/
│   │       ├── EnemyDiceZone.vue # Opponent's dice area
│   │       ├── MyDiceZone.vue    # Player's dice area
│   │       └── ConfirmButton.vue # Turn confirmation button
│   │
│   ├── composables/
│   │   ├── useDiceRoll.ts        # Dice roll logic
│   │   ├── useBattleLogic.ts     # Battle logic (ATK/DEF calculation)
│   │   ├── useMatchmaking.ts     # WebSocket match connection
│   │   └── useCardAbility.ts    # Card ability triggers
│   │
│   ├── assets/
│   │   ├── styles/
│   │   │   ├── _variables.scss   # CSS variables, colors
│   │   │   ├── _animations.scss  # Dice and card animations
│   │   │   └── global.scss       # Global styles
│   │   └── fonts/
│   │
│   └── utils/
│       ├── dice.ts               # Roll utilities (getRoll, getMax...)
│       └── battle.ts             # Damage and effect calculations
│
├── backend/                      # Optional Node.js backend
│   ├── src/
│   │   ├── server.ts             # Fastify server
│   │   ├── routes/
│   │   │   ├── auth.ts           # Authentication
│   │   │   └── matchmaking.ts    # Match queue
│   │   ├── socket/
│   │   │   └── battleSocket.ts   # WebSocket battle logic
│   │   └── db/
│   │       └── prisma.ts         # Prisma client
│   ├── prisma/
│   │   └── schema.prisma         # Database schema
│   └── package.json
│
├── index.html
├── vite.config.ts
├── tsconfig.json
└── README.md
```

---

## 🚀 Running

```bash
# Install dependencies
npm install

# Development server
npm run dev

# Production build
npm run build

# Preview the build
npm run preview
```

---

## 🎮 What needs to be implemented

### ✅ UI (priority 1)
- [ ] All 6 screens (Lobby, Matchmaking, Collection, Edit, Battle, Result)
- [ ] Dice roll animation (CSS transform + transition)
- [ ] Dice selection in battle (click → highlight → counter)
- [ ] Holographic card effect (shimmer animation)
- [ ] HP bars with smooth updates
- [ ] Adaptive screen transitions (Vue Router transitions)

### ✅ Game logic (priority 2)
- [ ] Rolling mechanics: each die has a type (d4/d6/d8) and color (orange/purple/blue)
- [ ] Select up to 3 dice for attack/defense
- [ ] ATK calculation: sum of selected dice + ATK Level bonuses
- [ ] DEF calculation: reduce incoming damage through DEF Level
- [ ] Card abilities: attack/defense triggers (Hack, Combo, Strength...)
- [ ] Prismatic die: special ability (Doctor's Advice, etc.)
- [ ] Reroll: a limited number of dice rerolls
- [ ] Weather effects: change several times per battle

### ✅ Multiplayer — WebSocket (priority 3)
- [ ] Matchmaking: waiting queue, opponent search
- [ ] Turn synchronization through WebSocket
- [ ] Turn timer (approximately 30 seconds by default)
- [ ] Ranking system: Bronze → Silver → Gold → Platinum → Diamond
- [ ] Friends Duel: a private room accessed by code

### ✅ Collection and progression (priority 4)
- [ ] Cards: collection, collection progress display
- [ ] Gild (card gilding): visual upgrade
- [ ] Prismatic Dice Index: dice management
- [ ] Experience Level: leveling up through matches

---

## 🔌 API endpoints (backend)

```
POST /api/auth/login          # Authentication
GET  /api/player/profile      # Player profile
GET  /api/player/collection   # Card and dice collection
POST /api/matchmaking/join    # Join the matchmaking queue
POST /api/matchmaking/leave   # Leave the queue

WS   /ws/battle/:roomId       # Battle WebSocket connection
```

### WebSocket battle events
```typescript
// Client → Server
'dice:roll'        // Roll dice
'dice:select'      // Select dice
'dice:reroll'      // Reroll
'turn:confirm'     // Confirm turn

// Server → Client
'turn:start'       // Turn start (with dice)
'turn:result'      // Turn result (damage, effects)
'battle:end'       // Battle end (victory/defeat)
'weather:change'   // Weather effect change
```

---

## 📌 Notes

- This is a **fan project** and is not affiliated with HoYoverse
- Use only original assets or your own; do not copy textures/models from the game
- Public wikis and screenshots may be used to study mechanics

---

## 📄 License

This project is licensed under the [MIT + NO CLAUDE License (MITNC-1.0)](LICENSE).