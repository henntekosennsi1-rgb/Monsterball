# Monsterball 🎮

[![Version](https://img.shields.io/badge/version-1.0.0-green.svg)](https://github.com/henntekosennsi1-rgb/Monsterball/releases)
[![Minecraft](https://img.shields.io/badge/Minecraft-1.21-blue.svg)](https://www.minecraft.net/)
[![Discord](https://img.shields.io/discord/YOUR_DISCORD_ID?label=Discord&logo=discord)](https://discord.gg/zYY55dzhjd)
[![License](https://img.shields.io/badge/license-MIT-yellow.svg)](LICENSE)
[![Java](https://img.shields.io/badge/Java-22-orange.svg)](https://www.oracle.com/java/)

Monster-themed ball battle minigame plugin for Minecraft servers / モンスターテーマのボールバトルミニゲームプラグイン

[English](#english) | [日本語](#日本語)

---

## English

### 🎮 Overview

Monsterball brings exciting monster-themed ball battles to your Minecraft server! Teams compete using special balls with unique abilities inspired by various monsters. Perfect for minigame servers or as an addition to any survival server.

### ✨ Features

- **🏆 Team Battles** - Support for 2-4 teams with customizable colors
- **🎯 5 Monster Ball Types** - Each with unique abilities and effects
- **🏟️ Arena System** - Multiple simultaneous games support
- **📊 Statistics Tracking** - Persistent player stats and leaderboards
- **🌐 Bedrock Support** - Full compatibility via Geyser
- **⚙️ Highly Customizable** - Extensive configuration options
- **💰 Economy Integration** - Vault support for rewards
- **🔧 Easy Setup** - Simple sign-based join system

### 🎯 Monster Ball Types

| Ball Type | Effect | Duration | Special |
|-----------|--------|----------|---------|
| 🧟 **Zombie Ball** | Slowness | 2 seconds | Extra damage |
| 💀 **Skeleton Ball** | Weakness | 3 seconds | High velocity |
| 💚 **Creeper Ball** | Explosion | Instant | Area damage |
| 🟣 **Enderman Ball** | Teleport | Instant | Confusion effect |
| 🕷️ **Spider Ball** | Poison | 2 seconds | Web trap |

### 📋 Commands

| Command | Permission | Description |
|---------|-----------|-------------|
| `/monsterball join [arena]` | `monsterball.play` | Join a game |
| `/monsterball leave` | `monsterball.play` | Leave current game |
| `/monsterball list` | `monsterball.play` | List available arenas |
| `/monsterball stats [player]` | `monsterball.stats` | View statistics |
| `/monsterball top` | `monsterball.stats` | Show leaderboard |
| `/monsterball reload` | `monsterball.reload` | Reload configuration |
| `/monsterball setup [arena]` | `monsterball.setup` | Setup new arena |
| `/monsterball delete [arena]` | `monsterball.admin` | Delete an arena |

### 🔑 Permissions

```yaml
monsterball.play:
  description: Allows players to join and play games
  default: true
  
monsterball.stats:
  description: Allows viewing statistics
  default: true
  
monsterball.vip:
  description: VIP features (join full games)
  default: false
  
monsterball.admin:
  description: All administrative permissions
  default: op
  children:
    monsterball.setup: true
    monsterball.reload: true
    monsterball.bypass: true
```

### 🚀 Installation

1. **Download** the latest `Monsterball.jar` from [Releases](https://github.com/henntekosennsi1-rgb/Monsterball/releases)
2. **Place** the file in your server's `plugins` folder
3. **Restart** your server
4. **Configure** the plugin in `plugins/Monsterball/config.yml`
5. **Setup arenas** using `/monsterball setup [arena_name]`
6. **Create join signs** with the format:
   ```
   [Monsterball]
   [arena_name]
   [Join]
   ```

### ⚙️ Configuration

<details>
<summary>Click to view config.yml example</summary>

```yaml
# Monsterball Configuration
game:
  min-players: 4
  max-players: 16
  game-duration: 300
  respawn-delay: 3
  countdown: 10
  
teams:
  red:
    display-name: "&cRed Team"
    spawn-material: RED_WOOL
  blue:
    display-name: "&9Blue Team"
    spawn-material: BLUE_WOOL
    
balls:
  zombie:
    damage: 2.0
    velocity: 1.5
    effect: SLOW
    effect-duration: 40
    effect-amplifier: 1
    
  skeleton:
    damage: 1.5
    velocity: 2.0
    effect: WEAKNESS
    effect-duration: 60
    effect-amplifier: 0
    
scoring:
  hit-player: 1
  eliminate-player: 3
  win-bonus: 10
  
rewards:
  enabled: true
  winner-reward: 1000
  participation-reward: 100
  per-kill-reward: 50
  
messages:
  prefix: "&6[Monsterball] &r"
  game-start: "&aGame starting in {countdown} seconds!"
  game-end: "&eGame ended! Winner: {winner}"
```

</details>

### 🏗️ Building from Source

```bash
# Clone the repository
git clone https://github.com/henntekosennsi1-rgb/Monsterball.git

# Navigate to the directory
cd Monsterball

# Build with Maven
mvn clean package

# The JAR file will be in target/
```

### 📊 PlaceholderAPI Support

| Placeholder | Description |
|------------|-------------|
| `%monsterball_wins%` | Total wins |
| `%monsterball_losses%` | Total losses |
| `%monsterball_kills%` | Total kills |
| `%monsterball_deaths%` | Total deaths |
| `%monsterball_points%` | Total points |
| `%monsterball_current_arena%` | Current arena name |
| `%monsterball_current_team%` | Current team name |
| `%monsterball_kdr%` | Kill/Death ratio |

### 📦 Dependencies

**Required:**
- Minecraft Server 1.20.6 - 1.21.x
- Java 17 or higher

**Optional:**
- [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) - For placeholders
- [Vault](https://www.spigotmc.org/resources/vault.34315/) - For economy rewards
- [Geyser](https://geysermc.org/) - For Bedrock support

### 🐛 Found a Bug?

Please report issues on our [Issue Tracker](https://github.com/henntekosennsi1-rgb/Monsterball/issues)

### 🤝 Contributing

We welcome contributions! Please see our [Contributing Guidelines](CONTRIBUTING.md) for details.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 日本語

### 🎮 概要

Monsterballは、Minecraftサーバーにエキサイティングなモンスターテーマのボールバトルをもたらします！チームはさまざまなモンスターにインスパイアされたユニークな能力を持つ特別なボールを使って競い合います。

### ✨ 機能

- **🏆 チームバトル** - カスタマイズ可能な2～4チーム対応
- **🎯 5種類のモンスターボール** - それぞれにユニークな能力と効果
- **🏟️ アリーナシステム** - 複数の同時ゲーム対応
- **📊 統計追跡** - プレイヤーの統計とリーダーボード
- **🌐 Bedrock対応** - Geyser経由で完全互換
- **⚙️ 高度なカスタマイズ** - 豊富な設定オプション
- **💰 経済統合** - 報酬のためのVaultサポート
- **🔧 簡単セットアップ** - シンプルな看板参加システム

### 🎯 モンスターボールの種類

| ボールタイプ | 効果 | 持続時間 | 特殊効果 |
|------------|------|---------|----------|
| 🧟 **ゾンビボール** | 鈍足 | 2秒 | 追加ダメージ |
| 💀 **スケルトンボール** | 弱体化 | 3秒 | 高速度 |
| 💚 **クリーパーボール** | 爆発 | 即時 | 範囲ダメージ |
| 🟣 **エンダーマンボール** | テレポート | 即時 | 混乱効果 |
| 🕷️ **スパイダーボール** | 毒 | 2秒 | クモの巣トラップ |

### 📋 コマンド

| コマンド | 権限 | 説明 |
|---------|------|------|
| `/monsterball join [アリーナ]` | `monsterball.play` | ゲームに参加 |
| `/monsterball leave` | `monsterball.play` | ゲームから退出 |
| `/monsterball list` | `monsterball.play` | アリーナ一覧表示 |
| `/monsterball stats [プレイヤー]` | `monsterball.stats` | 統計を表示 |
| `/monsterball top` | `monsterball.stats` | リーダーボード表示 |
| `/monsterball reload` | `monsterball.reload` | 設定をリロード |
| `/monsterball setup [アリーナ]` | `monsterball.setup` | 新規アリーナ設定 |

### 🚀 インストール方法

1. **ダウンロード**: [Releases](https://github.com/henntekosennsi1-rgb/Monsterball/releases)から最新の`Monsterball.jar`をダウンロード
2. **配置**: サーバーの`plugins`フォルダに配置
3. **再起動**: サーバーを再起動
4. **設定**: `plugins/Monsterball/config.yml`でプラグインを設定
5. **アリーナ設定**: `/monsterball setup [アリーナ名]`でアリーナを設定
6. **看板作成**: 以下の形式で参加看板を作成：
   ```
   [Monsterball]
   [アリーナ名]
   [Join]
   ```

### 📦 必要環境

**必須:**
- Minecraft Server 1.20.6 - 1.21.x
- Java 17以上

**オプション:**
- [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) - プレースホルダー用
- [Vault](https://www.spigotmc.org/resources/vault.34315/) - 経済報酬用
- [Geyser](https://geysermc.org/) - Bedrock対応用

### 💬 サポート

**Discord サーバー:** https://discord.gg/zYY55dzhjd

**MattariMinecraft** - 250人以上のプレイヤーが参加する日本のMinecraftサーバー

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👤 Author

**henrry (へんりー)**
- MattariMinecraft Server Owner/Developer
- Minecraft Plugin Developer
- 30+ plugins created

## 🌟 Special Thanks

- MattariMinecraft community for testing and feedback
- All contributors who have helped improve this plugin
- Spigot/Paper community for their excellent APIs

## 📈 Stats

![GitHub stars](https://img.shields.io/github/stars/henntekosennsi1-rgb/Monsterball?style=social)
![GitHub forks](https://img.shields.io/github/forks/henntekosennsi1-rgb/Monsterball?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/henntekosennsi1-rgb/Monsterball?style=social)

---

<p align="center">
Made with ❤️ for MattariMinecraft<br>
© 2026 henrry. All rights reserved.
</p>
