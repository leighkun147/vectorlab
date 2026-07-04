# 🌐 VECTORLAB

A premium, data-efficient gamified mobile learning platform designed explicitly for high school exam preparation. Built with Flutter, VectorLab delivers a hyper-responsive, distraction-free active recall environment tailored for optimal performance on low-bandwidth networks, featuring a fully custom, user-switchable theme ecosystem.

---

## 🎨 Tokenized Theme System (User-Customizable)
VectorLab relies on abstract semantic theme tokens rather than hardcoded UI colors, allowing students to switch visual profiles via their account settings.

### Available Theme Archetypes:
*   **Midnight Slate (Default Dark):** Pitch black backdrops paired with deep slate components. Optimized for low light levels and high-contrast vector lines.
*   **Amoled Stealth:** True `#000000` configuration designed for extreme battery saving and deep-black rendering surfaces.
*   **Cyber Punk:** High-saturation dark navy backdrop highlighted by sharp neon accents.
*   **Classic Academic:** A clean, high-contrast light mode alternative tailored for direct sunlight legibility.

---

## 🗺️ Application Architecture (Core Functional Navigation)

The core shell workspace uses a highly optimized, high-visibility 5-menu bottom navigation system layout designed for maximum scannability:

### 1. 📘 Study (The Curriculum Progression Map)
- Winding vertical skill tree composed of modular topic nodes.
- Shows clear progression states: Mastered (with check status), Active (Pulse indicator), and Locked.
- Houses the interactive bite-sized **Micro-Study Slide Cards** featuring:
  - Concise concept text blocks paired with pixel-perfect **Inline SVG** graphics.
  - Interactive tactile fill-in-the-blank text containers.
  - Rapid-fire multiple-choice concept checks with smooth bottom-sliding feedback trays.

### 2. 👥 Community (The Collaborative Hub)
- **Live Duels:** Instantly spin up a unique 6-digit room code (`652 901`) to synchronize fast-paced question duels with classmates.
- **National Olympiads:** Time-locked synchronized competition hub for nationwide subject tournaments.
- **By The Community:** A crowdsourced stream displaying question bundles created and upvoted by peer high-achievers.

### 3. 🏆 Ranks (The National Benchmarking Board)
- High-visibility scoring matrix featuring an optimized sticky anchor displaying your own metrics at the base.
- Fast horizontal toggle filtering navigation across three primary tiers:
  - `[ National Tier ]` — Country-wide leaderboard ranking.
  - `[ Regional Tier ]` — Performance localized by city or administrative zone.
  - `[ Olympiad Champions ]` — The historical hall of fame for live tournament winners.

### 4. 📝 Exams (The Testing Arena)
- **Practice Mode:** Untimed, low-friction study session tool providing slide-up step-by-step proofs and a shortcut button to save flag errors to your local device **Mistake Vault**.
- **Mock Exam Mode:** High-stakes simulator mimicking strict national exam timing constraints and blocking alternative background layout distractions.

### 5. 👤 Profile (The Achievement & Customization Dashboard)
- **Subject Radar Grid:** High-contrast polygon chart tracking individual precision boundaries across Math, Physics, Chemistry, and Biology.
- **Habit Tracker Matrix:** A compact monthly calendar visualization tracking streak streaks via solid theme-colored completion boxes.
- **Milestone Trophy Shelf:** A horizontal gallery displaying earned structural badges (`Pioneer Trophy`, `Vector Sage`).
- **⚙️ Theme Preference Deck:** Dedicated configuration drawer allowing users to switch the active design schema, modifying system-wide layout palettes dynamically.

---

## 📂 Project Structure

```text
lib/
├── main.dart                 # Application entry point and ThemeProvider initialization
├── core/
│   ├── constants/            # Universal layout sizes, route references, and storage keys
│   └── theme/                # ThemeProvider state controller and custom ColorPalette data classes
├── mock_data/                # Local JSON stores mapping static data for frontend layout simulation
├── widgets/
│   ├── common/               # Universal UI components (tactile buttons, loading metrics)
│   ├── custom_svg_box.dart   # High-speed container optimized for raw vector strings
│   └── interactive_cards.dart # The interactive slide card deck view framework
└── views/
    ├── study/                # Winding path nodes tree and slide-deck overlay layouts
    ├── community/            # Live matchmaking layouts, room code prompts, and feeds
    ├── ranks/                # Roster scoring layouts with header navigation filters
    ├── exams/                # Simulation interfaces and stopwatch overlay panels
    └── profile/              # Analytics radar grids, badge shelves, and theme preference decks# vectorlab
