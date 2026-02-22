# 🎮 Shadow Fight: Ultimate Edition

An epic 2D fighting game with RPG progression elements. Battle through 25 stages across 5 acts, unlock 13 legendary weapons, upgrade your skills, and become the ultimate warrior!

![Version](https://img.shields.io/badge/version-1.0.0-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

## 🌟 Features

### ⚔️ Combat System
- **Smooth 2D fighting mechanics** with combos and special moves
- **4 attack types**: Light Attack (J), Heavy Attack (K), Projectile (L), Ultimate (I)
- **Dynamic AI** with 17 difficulty levels (0.65 - 1.7 multiplier)
- **Combo system** - Chain attacks for massive damage
- **Blocking mechanic** (S) - Reduce incoming damage by 70%
- **Energy management** - Build energy for powerful abilities

### 📜 Campaign Mode
- **25 epic stages** across 5 unique acts
- **Progressive difficulty** - From novice warriors to immortal gods
- **Boss battles** with special visual effects
- **Escalating rewards** - Earn coins to buy better weapons

#### Act Structure:
1. **Act I: The Dojo** - Learn the basics (120-450 HP enemies)
2. **Act II: Night City** - Face urban threats (550-1,600 HP enemies)
3. **Act III: Titan's Realm** - Challenge legendary warriors (2,000-6,000 HP)
4. **Act IV: Shadow Realm** - Battle dark forces (7,500-20,000 HP)
5. **Act V: Celestial Throne** - Defeat divine beings (25,000-80,000 HP)

### ⚔️ Arsenal System
- **13 unique weapons** with different stats
- **Weapon progression**: Fists → Eclipse Blade
- **Damage range**: 15 - 350 base damage
- **Speed modifiers**: 0.7x - 1.5x attack speed
- **Range variations**: 60 - 200 pixels
- **Visual effects**: Unique colors and glows per weapon

### 🌟 Skill Tree
Upgrade 8 powerful skills with earned skill points:

| Skill | Effect | Max Level |
|-------|--------|-----------|
| 💥 Damage Boost | +10% damage per level | 5 |
| ⚡ Energy Regen | +20% regen per level | 5 |
| 🎯 Critical Strike | +15% crit chance per level | 3 |
| ❤️ Lifesteal | +5% heal per level | 3 |
| 🛡️ Counter Attack | +10% counter chance per level | 3 |
| ⚡⚡ Multi-Strike | Hit 2x or 3x times | 2 |
| ⏱️ Slow Motion | Slow time on dodge | 1 |
| 💢 Berserk | +50% damage at low HP | 1 |

### 🏆 Achievements (8 Total)
- 🏆 **First Blood** - Win your first battle (100💰)
- 🏆 **Combo Master** - Land a 10-hit combo (250💰)
- 🏆 **Perfect Round** - Win without taking damage (500💰)
- 🏆 **Weapon Collector** - Own 5 weapons (300💰)
- 🏆 **Titan Slayer** - Defeat Act III boss (1,000💰)
- 🏆 **Speedrunner** - Win in under 30 seconds (750💰)
- 🏆 **Ultimate Master** - Use 5 ultimates in one fight (400💰)
- 🏆 **Untouchable** - Win 5 consecutive stages (1,500💰)

### 📜 Quest System (5 Long-Term Goals)
Complete quests for huge rewards: Coins + Skill Points!

- **Novice Warrior** - Clear Act I (800💰 + 1 SP)
- **Weapon Master** - Collect 3 weapons (600💰 + 1 SP)
- **Damage Dealer** - Deal 10,000 total damage (1,000💰 + 1 SP)
- **Combat Veteran** - Win 10 battles (1,200💰 + 1 SP)
- **Skill Seeker** - Upgrade 5 skills (1,500💰 + 1 SP)

### 📋 Daily Challenges
Fresh challenges every day with bonus rewards:

- Win 2 battles (400💰)
- Deal 3,000 damage (300💰)
- Land 15 heavy attacks (350💰)

### 👑 Reputation System
Earn reputation through combat excellence:

| Tier | Reputation | Benefits |
|------|-----------|----------|
| 🥉 Novice | 0-99 | Starting tier |
| 🥈 Warrior | 100-499 | Proven combatant |
| 🥇 Champion | 500-1,499 | Elite fighter |
| 💎 Legend | 1,500-4,999 | Master warrior |
| 👑 Immortal | 5,000+ | Ultimate status |

**Reputation Gains:**
- Per Stage: 10 + (Act × 5)
- Act Completion Bonus: 50 + (Act × 25)

### 💾 Save System
- **Auto-save** every 10 seconds during gameplay
- **Save on stage completion**
- **LocalStorage persistence** - Progress saved across sessions
- **Full data backup**: Coins, inventory, skills, achievements, quests

### 🥋 Tutorial Mode
7-step guided training covering:
- Movement (A/D) and Jumping (W)
- Light attacks (J) and Heavy attacks (K)
- Projectiles (L) and Ultimate abilities (I)
- **Reward**: 500💰 on completion

## 🎯 Controls

| Key | Action |
|-----|--------|
| A | Move Left |
| D | Move Right |
| W | Jump |
| J | Light Attack |
| K | Heavy Attack (costs 30 energy) |
| S | Block (reduces damage by 70%) |
| L | Projectile (costs 20 energy) |
| I | Ultimate Ability (costs 100 energy) |

## 🚀 Quick Start

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/shadow-fight-ultimate.git
   cd shadow-fight-ultimate
   ```

2. **Open in browser**
   ```bash
   # Simply open index.html in your browser
   open shadow-fight-ultimate.html
   # or
   firefox shadow-fight-ultimate.html
   ```

3. **Start playing!**
   - Click "START JOURNEY" to begin
   - Or try "TRAINING" mode to learn the controls

## 📁 Project Structure

```
shadow-fight-ultimate/
├── shadow-fight-ultimate.html    # Main HTML file with game UI
├── game.js                        # Core game logic (modular structure)
├── README.md                      # This file
├── LICENSE                        # MIT License
└── screenshots/                   # Game screenshots (optional)
    ├── title-screen.png
    ├── gameplay.png
    └── skills-menu.png
```

## 🛠️ Technologies Used

- **HTML5 Canvas** - 2D rendering
- **Vanilla JavaScript** - Game logic (no frameworks!)
- **CSS3** - UI styling with gradients and animations
- **LocalStorage API** - Save system
- **Google Fonts** - Orbitron font family

## 🎨 Code Architecture

The game uses a modular design pattern:

```javascript
const Game = (function() {
    // Private variables and functions
    let gameState = { ... };
    
    // Public API
    return {
        showScreen: function() { ... },
        startFight: function() { ... },
        // ... more public methods
    };
})();
```

## 📊 Game Statistics

- **Total Stages**: 25
- **Total Weapons**: 13
- **Skills**: 8
- **Achievements**: 8
- **Quests**: 5
- **Daily Challenges**: 3 (refresh daily)
- **Reputation Tiers**: 5
- **Lines of Code**: ~2,000

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Ideas for Contributions:
- New weapons and attack animations
- Additional game modes (survival, time attack)
- Multiplayer functionality
- More achievements and quests
- Sound effects and music
- Mobile touch controls
- Leaderboard system

## 🐛 Known Issues

- None currently! Report issues on the [Issues page](https://github.com/yourusername/shadow-fight-ultimate/issues)

## 📝 Changelog

### Version 1.0.0 (2024-12-24)
- ✅ Initial release
- ✅ 25 stages across 5 acts
- ✅ 13 unique weapons
- ✅ Skill tree system
- ✅ Achievement system
- ✅ Quest system
- ✅ Daily challenges
- ✅ Reputation system
- ✅ Full save/load functionality
- ✅ Tutorial mode

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🌟 Acknowledgments

- Inspired by classic 2D fighting games
- Built with passion for game development
- Special thanks to the JavaScript gaming community

## 📞 Contact

- **GitHub**: [@yourusername](https://github.com/yourusername)
- **Email**: your.email@example.com
- **Website**: [yourwebsite.com](https://yourwebsite.com)

---

⚔️ **Made with ❤️ by Shadow Fight Ultimate Team**

*Fight. Upgrade. Conquer.*
