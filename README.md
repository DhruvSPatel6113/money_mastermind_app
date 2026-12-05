# Money Mastermind (`money_mastermind_app`)

> An interactive React Native personal finance simulation game combining scenario-based financial decision-making, an exponential-smoothing behavioral AI profiler, a SIP compound interest calculator, and local offline persistence.

---

## 1. Project Overview (Non-Technical)

### Purpose & Target Audience
**Money Mastermind** is a mobile financial literacy and decision-making game built for students, young professionals, and aspiring investors. Instead of passive multiple-choice quizzes, players step through realistic life-stage money dilemmas—from their first freelance paycheck in college to tax planning, market crashes, and asset allocation—and immediately see how each choice affects their wealth, creditworthiness, and investing psychology.

### How the Financial Simulation Works
Every decision in the game creates simultaneous trade-offs across **four interconnected player metrics**:

1. **Liquid Cash (`cash`)** — Money immediately available in your bank account (starts at `₹10,000`).
2. **Net Worth (`netWorth`)** — Total portfolio value across cash and invested assets (starts at `₹10,000`).
3. **Credit Score (`creditScore`)** — A simulated 300–900 creditworthiness score (starts at `720`).
4. **Financial IQ (`financialIQ`)** — A 0–200 behavioral discipline score reflecting sound financial habits (starts at `100`).

As you make choices, an on-device **AI Behavioral Profiler** tracks three psychological traits—**Risk Appetite**, **Impulsivity**, and **Debt/Leverage Sensitivity**—and classifies you into an **Investor Archetype** (such as *The Quantitative Compounder*, *The Capital Fortress*, *The Impulse Speculator*, or *The Adaptive Balancer*).

### Core Features & User Workflows
- **Home Dashboard (`Home`)**: Displays your current AI Investor Archetype banner, four live portfolio vitals (`Net Worth`, `Liquid Cash`, `Credit Score`, `Financial IQ`), and navigation to all app modules. Automatically loads saved progress from device storage on mount.
- **Adaptive Arena (`Game`)**: Walks you sequentially through 5 life-stage scenarios across 3 stages (*Stage 1: College Days*, *Stage 2: Young Professional*, *Stage 3: Wealth Builder*). Selecting a choice reveals an immediate **Financial Impact Analysis** banner for 1.8 seconds before advancing to the next scenario, culminating in a completion summary with a **Play Again** option.
- **AI Investor DNA (`AIPersona`)**: Displays your detected investor archetype, strengths, vulnerabilities, percentage progress bars for your 3 behavioral metrics, and a log of your most recent decisions.
- **SIP & Compound Calculator (`Calculator`)**: Interactive Systematic Investment Plan calculator where you enter a monthly investment (`₹`), expected annual return (`% p.a.`), and time horizon (`Years`) to project maturity value, total invested capital, and wealth gain.
- **Achievements & Badges (`Rewards`)**: Lists milestone badges (locked `🔒` or unlocked `✓`) earned during gameplay.
- **Global Competitions (`Leaderboard`)**: Displays a ranked list of top investors by Net Worth and Financial IQ.

---

## 2. Tech Stack & Dependencies

All dependencies and versions below are taken directly from [`package.json`](package.json):

| Package | Version | Role |
| :--- | :--- | :--- |
| `react` | `18.3.1` | UI component library |
| `react-native` | `0.76.5` | Native mobile runtime (Android & iOS) |
| `@react-navigation/native` | `^6.1.18` | Navigation container and routing context |
| `@react-navigation/stack` | `^6.4.1` | Stack-based screen navigator |
| `@react-native-async-storage/async-storage` | `^2.1.0` | Local key-value persistence on device |
| `react-native-gesture-handler` | `^2.20.2` | Native touch/gesture support for stack navigation |
| `react-native-safe-area-context` | `^4.14.0` | Safe area inset handling (`SafeAreaProvider`) |
| `react-native-screens` | `^3.34.0` | Native screen container optimization |
| `zustand` | `^5.0.1` | Lightweight global state store (`useGameStore`) |

### Dev Dependencies
| Package | Version | Role |
| :--- | :--- | :--- |
| `@babel/core` | `^7.25.2` | JavaScript transpiler |
| `@babel/preset-env` | `^7.25.3` | Babel environment preset |
| `@babel/runtime` | `^7.25.0` | Babel runtime helpers |
| `babel-jest` | `^29.6.3` | Jest transformer for Babel |
| `jest` | `^29.6.3` | Test runner |
| `metro-react-native-babel-preset` | `^0.77.0` | Metro bundler Babel preset |

---

## 3. System Architecture & Data Flow

The app uses a unidirectional client-side architecture:
1. **`App.js`** wraps the app in `SafeAreaProvider` and `NavigationContainer`, registering a 6-screen `Stack.Navigator` with a dark slate theme (`#090d16` background, `#0f172a` header, `#38bdf8` accent).
2. **`useGameStore` (`src/store/gameStore.js`)** is the single source of truth for player metrics, scenario progression, decision history, unlocked badges, and an instance of `FinancialBehavioralAI`.
3. **Gameplay Loop**:
   - `HomeScreen` calls `loadGame()` on mount, hydrating state from `AsyncStorage` under key `@money_mastermind_save_v2`.
   - `GameScreen` reads `SCENARIOS[currentScenarioIndex]` from `src/data/scenarios.js`.
   - When the player taps a choice, `GameScreen` shows `choice.feedback` for `1800ms`, then calls `applyChoice(choice)`.
   - `applyChoice(choice)` updates `behavioralAI.recordDecision(...)`, clamps and updates the 4 financial metrics, evaluates badge unlock thresholds, appends to `history`, advances `currentScenarioIndex`, and persists the updated state via `saveGame()`.
4. **Standalone Screens**:
   - `InvestmentCalculatorScreen` manages its own local React `useState` inputs and computes SIP maturity locally.
   - `LeaderboardScreen` renders a static `LEADERBOARD_DATA` array.

```mermaid
flowchart TD
    App["App.js (SafeAreaProvider + Stack.Navigator)"] --> Home["HomeScreen (Dashboard + loadGame)"]
    App --> Game["GameScreen (Adaptive Arena)"]
    App --> AI["AIPersonaScreen (Investor DNA)"]
    App --> Calc["InvestmentCalculatorScreen (SIP Calculator)"]
    App --> Board["LeaderboardScreen (Static Rankings)"]
    App --> Rewards["RewardScreen (Badges)"]

    Home -->|"Reads & hydrates"| Store["useGameStore (Zustand)"]
    Game -->|"Reads SCENARIOS[index]"| Scenarios["src/data/scenarios.js"]
    Game -->|"Calls applyChoice / resetGame"| Store
    AI -->|"Reads persona & history"| Store
    Rewards -->|"Reads unlockedBadges"| Store

    Store -->|"recordDecision / getInvestorPersona"| Engine["FinancialBehavioralAI (src/ai/BehavioralAI.js)"]
    Store <-->|"JSON save/load (@money_mastermind_save_v2)"| Storage["AsyncStorage (Local Device)"]
```

---

## 4. Complete Codebase Map (File-by-File Reference)

### Directory Tree
```text
money_mastermind_app/
├── .gitignore                        # Ignores Xcode, Android, Node, Metro, bundle, and .env files
├── App.js                            # Root component: SafeAreaProvider, StatusBar, Stack.Navigator (6 routes)
├── package.json                      # Project metadata, scripts, and React Native 0.76.5 dependencies
├── README.md                         # Project documentation (this file)
└── src/
    ├── ai/
    │   └── BehavioralAI.js           # FinancialBehavioralAI class: EMA profiler, archetypes, dynamic stress tests
    ├── data/
    │   └── scenarios.js              # SCENARIOS array (5 scenarios across 3 life stages)
    ├── screens/
    │   ├── AIPersonaScreen.js        # Investor archetype card, 3 behavioral meters, last 4 decisions log
    │   ├── GameScreen.js             # Scenario player, 1800ms feedback banner, game-over summary & reset
    │   ├── HomeScreen.js             # Portfolio vitals, AI persona banner, navigation hub
    │   ├── InvestmentCalculatorScreen.js # Interactive SIP & compound interest calculator
    │   ├── LeaderboardScreen.js      # Static FlatList of top 5 investors
    │   └── RewardScreen.js           # FlatList of 5 badges showing locked/unlocked state
    └── store/
        └── gameStore.js              # Zustand store (useGameStore) + AsyncStorage persistence
```

---

### Root Entry Point: `App.js`
- Configures `StatusBar` (`barStyle="light-content"`, `backgroundColor="#0f172a"`).
- Defines `Stack = createStackNavigator()` with `initialRouteName="Home"` and shared dark header/card styling (`cardStyle: { backgroundColor: '#090d16' }`).
- Registered routes:
  - `Home` → `HomeScreen` (`title: 'Money Mastermind'`)
  - `Game` → `GameScreen` (`title: 'Adaptive Arena'`)
  - `AIPersona` → `AIPersonaScreen` (`title: 'AI Investor DNA'`)
  - `Calculator` → `InvestmentCalculatorScreen` (`title: 'SIP & Compound Calculator'`)
  - `Leaderboard` → `LeaderboardScreen` (`title: 'Global Competitions'`)
  - `Rewards` → `RewardScreen` (`title: 'Achievements & Badges'`)

---

### State Store: `src/store/gameStore.js`
Exports `useGameStore` created with Zustand `create((set, get) => ...)`. Persists to `AsyncStorage` using `STORAGE_KEY = '@money_mastermind_save_v2'`.

#### Initial State
| Key | Initial Value | Bounds / Type |
| :--- | :--- | :--- |
| `playerName` | `'Dhruv'` | `string` |
| `level` | `1` | `number` |
| `currentScenarioIndex` | `0` | `number` |
| `cash` | `10000` | `number` (clamped `>= 0`) |
| `netWorth` | `10000` | `number` (clamped `>= 0`) |
| `creditScore` | `720` | `number` (clamped `300..900`) |
| `financialIQ` | `100` | `number` (clamped `0..200`) |
| `isGameOver` | `false` | `boolean` |
| `gameSummary` | `null` | `null \| any` |
| `history` | `[]` | Array of decision log objects |
| `unlockedBadges` | `[]` | Array of badge title strings |
| `behavioralAI` | `new FinancialBehavioralAI()` | `FinancialBehavioralAI` instance |

#### Actions
- **`setPlayerName(name)`**: Updates `playerName`.
- **`resetGame()`**: Reinstantiates `FinancialBehavioralAI`, resets `level`, `currentScenarioIndex`, `cash`, `netWorth`, `creditScore`, `financialIQ`, `isGameOver`, `gameSummary`, and `history` to defaults (note: `playerName` and `unlockedBadges` are preserved), then calls `saveGame()`.
- **`applyChoice(choice)`**:
  1. Calls `behavioralAI.recordDecision(choice, currentScenario.stage || 'General')`.
  2. Computes clamped metrics:
     - `newCash = Math.max(0, cash + choice.cashDelta)`
     - `newNetWorth = Math.max(0, netWorth + choice.netWorthDelta)`
     - `newCreditScore = Math.min(900, Math.max(300, creditScore + choice.creditDelta))`
     - `newIQ = Math.min(200, Math.max(0, financialIQ + choice.iqDelta))`
  3. Advances `nextIndex = currentScenarioIndex + 1`; sets `isGameOver = nextIndex >= SCENARIOS.length`.
  4. Checks badge unlock rules:
     - `'Credit Ninja'` if `newCreditScore >= 800`
     - `'Capitalist Rookie'` if `newNetWorth >= 50000`
     - `'Buffett Protégé'` if `newIQ >= 150`
     - `'Disciplined Zen Monk'` if `behavioralAI.impulsivity < 0.25`
  5. Appends `{ scenarioId, title, chosenLabel, feedback, timestamp }` to `history`.
  6. Calls `saveGame()`.
- **`saveGame()`**: Serializes `playerName`, `level`, `currentScenarioIndex`, `cash`, `netWorth`, `creditScore`, `financialIQ`, `unlockedBadges`, `history`, and `aiState` (`riskAppetite`, `impulsivity`, `leveragePropensity`) to `AsyncStorage`.
- **`loadGame()`**: Reads `STORAGE_KEY` from `AsyncStorage`, parses JSON, reconstructs `new FinancialBehavioralAI(saved.aiState || {})`, and merges into store state.

---

### Behavioral AI Engine: `src/ai/BehavioralAI.js`
Exports `FinancialBehavioralAI`.

#### Constructor & Vector State
- `riskAppetite` (default `0.5`, range `0.0–1.0`)
- `impulsivity` (default `0.5`, range `0.0–1.0`)
- `leveragePropensity` (default `0.5`, range `0.0–1.0`)
- `decisionHistory` (default `[]`)
- `alpha = 0.25` (Exponential Moving Average smoothing factor)

#### Scoring & Update Formulas (`recordDecision(choice, scenarioCategory)`)
On each decision, three instantaneous factors are derived from the choice deltas:
- `riskFactor`: `0.8` if `choice.cashDelta < 0 && choice.netWorthDelta > 20000`, else `0.3` if `choice.cashDelta > 0`, else `0.5`
- `impulseFactor`: `0.9` if `choice.iqDelta < 0`, else `0.1`
- `debtFactor`: `0.85` if `choice.creditDelta < 0`, else `0.15` if `choice.creditDelta > 20`, else `0.4`

Each trait updates via Exponential Moving Average (EMA):
$$\text{trait}_{t} = \alpha \cdot \text{factor} + (1 - \alpha) \cdot \text{trait}_{t-1}, \quad \alpha = 0.25$$

#### Investor Archetype Classification (`getInvestorPersona()`)
Evaluated in order:
1. `impulsivity > 0.65` → **The Impulse Speculator** (`#f87171`)
2. `riskAppetite < 0.35 && leveragePropensity < 0.3` → **The Capital Fortress** (`#38bdf8`)
3. `riskAppetite >= 0.5 && impulsivity <= 0.35` → **The Quantitative Compounder** (`#4ade80`)
4. Otherwise → **The Adaptive Balancer** (`#a855f7`)

Each returns `{ archetype, description, strength, vulnerability, badgeColor }`.

#### Dynamic Stress Tests (`getNextDynamicChallenge(allScenarios, currentIndex)`)
Generates an `AI-STRESS-${Date.now()}` scenario if:
- `impulsivity > 0.6` → *"Exclusive High-Yield Crypto Meme Fund"* (Impulse Trap)
- `riskAppetite < 0.35` → *"Macroeconomic Stagflation Wave"* (Inflation Squeeze)
- Otherwise returns `null`.
> **Note:** `getNextDynamicChallenge` is implemented in `FinancialBehavioralAI` but is not yet wired into `GameScreen.js` or `gameStore.js`.

---

### Scenario Data Schema: `src/data/scenarios.js`
Exports `SCENARIOS`, an array of 5 scenario objects:
```js
{
  id: number,        // 1..5
  stage: string,     // 'Stage 1: College Days' | 'Stage 2: Young Professional' | 'Stage 3: Wealth Builder'
  title: string,     // Scenario headline
  context: string,   // Narrative prompt shown to the player
  choices: [
    {
      id: string,           // 'A' | 'B' | 'C'
      label: string,        // Action text
      feedback: string,     // Shown in feedback banner after selection
      cashDelta: number,    // Change to Liquid Cash (₹)
      netWorthDelta: number,// Change to Net Worth (₹)
      creditDelta: number,  // Change to Credit Score
      iqDelta: number,      // Change to Financial IQ
    }
  ]
}
```
Included scenarios:
1. **First Freelance Paycheck** (*Stage 1: College Days*)
2. **Pre-Approved Credit Card Offer** (*Stage 1: College Days*)
3. **Job Switch & Signing Bonus** (*Stage 2: Young Professional*)
4. **Market Dip / Flash Crash** (*Stage 2: Young Professional*)
5. **Real Estate vs. Angel Allocation** (*Stage 3: Wealth Builder*)

---

### Screens (`src/screens/`)
- **`HomeScreen.js`**: Subscribes to `netWorth`, `cash`, `creditScore`, `financialIQ`, `behavioralAI`, `loadGame`. Calls `loadGame()` in `useEffect` on mount. Renders the AI Persona banner (navigates to `AIPersona`), Portfolio Vitals card (credit score turns `#4ade80` at `>= 750`, else `#f59e0b`), and buttons for `Game`, `Calculator`, `Rewards`, and `Leaderboard`.
- **`GameScreen.js`**: Reads `currentScenarioIndex`, `isGameOver`, `applyChoice`, `resetGame`, `netWorth`, `creditScore`, `financialIQ`. When `isGameOver || currentScenarioIndex >= SCENARIOS.length`, renders the completion card with **Play Again** (`resetGame()`) and **Return to Dashboard** (`navigation.navigate('Home')`). Otherwise renders the current scenario, choice cards with non-zero delta pills (`NW`, `Credit`, `IQ`), and a `selectedFeedback` banner that holds for `1800ms` before calling `applyChoice(choice)`.
- **`AIPersonaScreen.js`**: Displays the active `persona` card (`archetype`, `description`, `strength`, `vulnerability`), percentage bars for `riskAppetite`, `impulsivity`, and `leveragePropensity`, and the last 4 entries of `history` (`history.slice(-4)`).
- **`InvestmentCalculatorScreen.js`**: Local state defaults: `monthlySIP = '5000'`, `returnRate = '12'`, `years = '10'`. Computes:
  - $p = \text{monthlySIP}$, $i = \frac{\text{returnRate}}{100 \times 12}$, $n = \text{years} \times 12$
  - $\text{totalInvested} = p \times n$
  - If $i > 0$ and $n > 0$:
    $$M = p \times \frac{(1 + i)^n - 1}{i} \times (1 + i)$$
  - $\text{estimatedReturns} = \max(0, M - \text{totalInvested})$
- **`LeaderboardScreen.js`**: Renders a `FlatList` of 5 hardcoded entries in `LEADERBOARD_DATA` (`Dhruv (Mastermind)`, `Aarav Sharma`, `Ananya Verma`, `Rohan Mehta`, `Priya Iyer`).
- **`RewardScreen.js`**: Renders `ALL_BADGES` (5 items: `Credit Ninja`, `Capitalist Rookie`, `Buffett Protégé`, `Debt Free Master`, `Compounding Titan`) and checks `unlockedBadges.includes(item.title)` from `useGameStore`.

---

## 5. Getting Started

### Prerequisites
- **Node.js** 18+ and **npm**
- **Android Studio** (Android SDK + emulator or physical device) for Android builds
- **Xcode** + **CocoaPods** (macOS only) for iOS builds

### Environment Variables
No environment variables are used by the application code. (`.gitignore` already excludes `.env`, `.env.local`, and `.env.production`.)

### Installation
```bash
git clone https://github.com/DhruvSPatel6113/money_mastermind_app.git
cd money_mastermind_app
npm install
```

### Run Commands
Defined in [`package.json`](package.json):
```bash
# Start Metro bundler
npm start

# Build and run on Android
npm run android

# Build and run on iOS (after installing CocoaPods in ios/ if present)
npm run ios
```

> **Repository Note:** This repository currently contains only the JavaScript application source (`App.js`, `src/`), `package.json`, `.gitignore`, and `README.md`. Native project folders (`android/`, `ios/`), `index.js`, `babel.config.js`, and `metro.config.js` are not committed in this repo—you will need a standard React Native `0.76.5` native host shell to run `npm start` / `run-android` / `run-ios`.

---

## 6. Testing & Linting

Scripts defined in [`package.json`](package.json):
- `npm test` → runs `jest` (`jest` `^29.6.3` and `babel-jest` `^29.6.3` are in `devDependencies`).
- `npm run lint` → runs `eslint .`

**Current Status:**
- There are **no test files** (`*.test.js` / `__tests__/`) and no `jest.config.js` or `babel.config.js` in the repository yet.
- `eslint` is **not listed** in `devDependencies` in `package.json`, and there is no `.eslintrc*` configuration file. Running `npm run lint` will fail unless `eslint` and an ESLint config are installed.

---

## 7. Developer Editing Guide

### Recipe 1: Add a New Financial Scenario
1. Open [`src/data/scenarios.js`](src/data/scenarios.js).
2. Append a new object to `SCENARIOS` with a unique `id`, `stage`, `title`, `context`, and `choices` array.
3. Each choice must include `id`, `label`, `feedback`, `cashDelta`, `netWorthDelta`, `creditDelta`, and `iqDelta`.
4. `GameScreen.js` automatically reads `SCENARIOS.length` for progress (`Scenario X of Y`) and completion detection.

### Recipe 2: Tweak Credit Score, Wealth, or Badge Rules
1. Open [`src/store/gameStore.js`](src/store/gameStore.js).
2. Inside `applyChoice`:
   - Metric bounds are enforced on lines 49–52 (`cash >= 0`, `netWorth >= 0`, `creditScore` in `300..900`, `financialIQ` in `0..200`).
   - Badge unlock conditions are evaluated on lines 58–62 (`Credit Ninja`, `Capitalist Rookie`, `Buffett Protégé`, `Disciplined Zen Monk`).
3. If you add or rename a badge in `gameStore.js`, also update `ALL_BADGES` in [`src/screens/RewardScreen.js`](src/screens/RewardScreen.js) so the UI displays it.

### Recipe 3: Modify Behavioral AI Weights or Personas
1. Open [`src/ai/BehavioralAI.js`](src/ai/BehavioralAI.js).
2. Adjust `this.alpha` (currently `0.25`) in `constructor` to change how quickly recent decisions shift the player's profile.
3. Update `riskFactor`, `impulseFactor`, or `debtFactor` heuristics in `recordDecision(choice, scenarioCategory)`.
4. Adjust archetype thresholds or add new archetypes in `getInvestorPersona()`.

### Recipe 4: Add a New Screen
1. Create your screen component in `src/screens/YourScreen.js`.
2. Import it in [`App.js`](App.js) and register a `<Stack.Screen name="YourRoute" component={YourScreen} options={{ title: 'Your Title' }} />` inside `Stack.Navigator`.
3. Navigate to it from any screen via `navigation.navigate('YourRoute')`.

### Known Gotchas in the Current Codebase
- **Badge List Mismatch**: `gameStore.js` unlocks `'Disciplined Zen Monk'`, which is not in `RewardScreen.js`'s `ALL_BADGES` list. Conversely, `'Debt Free Master'` and `'Compounding Titan'` appear in `ALL_BADGES` but have no unlock logic in `gameStore.js`.
- **Unused Dynamic AI Challenge**: `FinancialBehavioralAI.getNextDynamicChallenge()` in `src/ai/BehavioralAI.js` is never called by `GameScreen.js` or `gameStore.js`.
- **Partial Persistence**: `saveGame()` does not persist `isGameOver` or `behavioralAI.decisionHistory` (though `store.history` is persisted and `GameScreen` also checks `currentScenarioIndex >= SCENARIOS.length`).
- **Static Leaderboard**: `LeaderboardScreen.js` renders hardcoded `LEADERBOARD_DATA` rather than reading from `useGameStore` or a backend.
- **Currency & Locale**: All currency values are formatted with `₹` (`toLocaleString()`) and reference Indian instruments (ELSS, Sovereign Gold Bonds, CIBIL-style 300–900 credit score).
