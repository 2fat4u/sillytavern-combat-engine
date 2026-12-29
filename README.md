# Tavern Tactics — Combat Engine for SillyTavern

[Deutsche Anleitung mit Bildern](docs/README.de.md) · [Install](#install-in-sillytavern) · [Play your first round](#play-your-first-round) · [Example battles](#example-battles) · [2.0.0-rc.2](CHANGELOG.md)

Tavern Tactics adds a tactical virtual tabletop (VTT) to your SillyTavern chat. Move on a grid, choose attacks and play against built-in AI opponents. The engine rolls the dice and tracks damage, ammunition and conditions. Connect a language model if you want it to narrate the action.

![Lyra on C4 faces Basalt on G4. Green squares show where she can move. Her turn panel shows three movement points and one action.](docs/images/quickstart/board-en.png)

*Lyra can shoot from here. The green outline shows movement, so a target beyond it can still be in bow range.*

## Install in SillyTavern

1. Open **Extensions → Install extension** and paste the repository address below.

   `https://github.com/2fat4u/sillytavern-combat-engine`

2. Install the extension and reload SillyTavern. Open a test chat, then click **⚔ Combat** or type `/kampf`.
3. If the interface opens in German, choose **Oberfläche → Sprache → English**. The screenshots use **Interface → Enable compact mode**.

Git must be installed on the machine running SillyTavern. [Extension installation instructions](https://docs.sillytavern.app/extensions/#third-party-extensions).

<details>
<summary>Already using an earlier ZIP installation?</summary>

The earlier ZIP used the folder name `sillytavern-combat`; installing this repository normally creates `sillytavern-combat-engine`. Keep only one copy enabled. Export your current combat, disable the old copy, then install/reload the Git version. The internal chat-data key remains `deterministic_combat_v1`; the project rename does not reset chat combat or saved character templates. Existing numerical values and actor settings remain intact.

Use SillyTavern's extension manager to check for updates. Do not install both copies side by side as active extensions.

</details>

## Play your first round

You control Lyra, Ivo and Nadir. Three Advanced AI opponents stand across a 14 × 10 board. This encounter keeps its German character, weapon and ability names even with the English interface.

### 1. Load the encounter

**Use a test chat or export your current fight first.** A full combat import replaces the encounter in that chat.

1. Save [08-Beta-Manuell-Chat.json](https://raw.githubusercontent.com/2fat4u/sillytavern-combat-engine/main/examples/beta200beta1/08-Beta-Manuell-Chat.json) as a JSON file. If you open the [GitHub file page](examples/beta200beta1/08-Beta-Manuell-Chat.json), use **Download raw file**. Saving the page itself gives you HTML.
2. Click **Import** in the top toolbar, select the file and confirm with **Import**. You should see six participants.
3. Click **Start combat**, leave **Roll initiative once** unchecked and confirm. The saved order puts Lyra first.

![Preparation toolbar with Import beside Export, Start combat on the left and six participants loaded.](docs/images/quickstart/setup-en.png)

### 2. Fire Lyra’s shortbow

1. Find **Lyra (LY)** on **C4**. Right-click **Basalt (BA)** on **G4**. A left click just selects him by default.
2. Under **Attacks**, choose the first **Kurzbogen** entry. This prepares the shot. You can still change your mind.
3. Check that **Target** shows Basalt and the cost is one arrow. Click **Resolve ranged attack**. Lyra spends the arrow even if she misses.

![Basalt’s Actions menu with Kurzbogen highlighted, then the attack panel with Basalt selected, 20 arrows available and the Resolve ranged attack button.](docs/images/quickstart/attack-en.png)

### 3. Read the result

Open **Rolls and details** to see how the hit and damage were calculated. In this example Lyra rolled **10 physical damage**. Basalt’s resistance halved it to 5 and his block absorbed another 2. He lost **3 HP** and has 57 left. Your roll may differ.

![Latest result shows a hit for 3 damage, Basalt at 57 of 60 HP and the controls for reviewing or narrating the turn.](docs/images/quickstart/result-en.png)

With a model connected in SillyTavern, you can have it **narrate the turn**. Choose **Last turn** under **Narration scope**, expand **Action sequence** to review the events, then click **Narrate result**. Choose **Last AI batch** to narrate several AI turns together.

### 4. Help Nadir and let the opponents act

To move after the shot, select Lyra and click an empty green cell. You can also stay on C4. Click **End turn** to pass control to Ivo.

- **Ivo** — Right-click the wounded **Nadir (NA)** on **D5**. Choose **Heilende Befreiung** and click **Resolve ability**. The attempt costs one mana. A successful check heals Nadir and removes **Held**.
- **Nadir** — End Ivo’s turn, play Nadir’s turn, then click **End turn** again.
- **Basalt** — Choose **Run AI turn** for one opponent or **Run AI until manual turn** for the group. If a reaction prompt appears, choose a response and click **Confirm decision** to continue.

![Ivo’s healing ability targets Nadir. On Basalt’s turn the AI controls offer one turn or all turns until the next manual participant.](docs/images/quickstart/turns-en.png)

On a later turn, try a **Feuerpfeil** (fire arrow) against Asche. Even a hit deals no fire damage because Asche is immune. Open **Log** to compare the shot with Basalt’s resistance. **Undo** and **Redo** let you revisit a result with the original roll.

## Example battles

- [The Border Watch](examples/beta200beta6/) includes a manual opening, a fully automated battle and a smaller scene for special abilities. These encounters are already in progress when imported.
- [Seven map examples](examples/beta200beta2/) cover forest paths, clearings and dungeons.
- [More encounters](examples/beta200beta1/) include a 12-actor arena, a 40-actor battle and a 50 × 50 search map. File 04 contains profiles and file 05 contains rules. The other numbered JSON files are full encounters.

<details>
<summary>Test guides and optional Combat DM setup</summary>

- [Optional Combat DM 1.4.0 card and setup](docs/COMBAT-DM.de.md)
- [Step-by-step beta checks](docs/BETA-TESTPLAN.de.md) · [AI exercises](docs/AI-BETA5HF1.de.md) · [Opportunity attacks](docs/BETA5-EXPERIMENT.de.md)
- [Narration sequence](docs/NARRATION-BETA5HF3.de.md) · [Turn narration, corrosion and Redo](docs/COMFORT-BETA5HF7.de.md)
- [Shared supplies and ability conditions](docs/COMFORT-TEST.de.md) · [Throwing items](docs/THROWING-ITEMS.de.md)
- [Testing](docs/TESTING.md) · [Changelog](CHANGELOG.md)

</details>

## What it does

- Grid battlemaps with terrain, cover, heights, ladders, pits and random map layouts.
- Initiative, movement, melee/ranged weapons, damage types, healing, resources and configurable action budgets.
- Conditions, condition immunities, damage resistances/immunities, shields and reactions.
- Manual Hidden status and optional experimental opportunity attacks with Disengage (off by default).
- Custom abilities and DC checks with optional damage, healing and one condition effect.
- Alert ability for manual actors and AI: fixed opponent approach clues or caller rally points, Basic pack response and shared anti-repeat cooldowns. [Alert test guide (German)](docs/ALERT-APPROACH-BETA5HF11.de.md).
- Basic AI or Advanced AI with weighted targets, observed combat knowledge, optional search parties, alerts, territories and retreat.
- Vision range and optional hiding of unseen enemies from the board, initiative and player overview.
- Revival, raising servants, temporary allegiance changes, rescue and carrying allies.
- Combat, map, character-profile and rule import/export, per-chat saving, a combat log, Undo and Redo.
- German/English interface, optional compact controls, custom sounds and experimental terrain textures.

You can play the full encounter without a language model. For narration, **Automatic** uses the last available AI batch or falls back to the last turn. **Latest single result** focuses on one event. The engine handles rolls and HP changes. Model-generated DM action proposals remain experimental.

Once the narrator has described an action, ending the turn only sends new events for narration. When combat ends or you stop it, the extension stops adding combat context to ordinary chat. Your messages and combat log remain available. Click **Narrate result** to request the ending again.

## Forest and dungeon layouts

Under **Board → Random map**, Forest now offers **Light woodland**, **Tree clusters and clearings**, **Dense forest** and **Forest trail**. Trees form clusters; low cover is sparse and spaced apart. Forest trails stay clear of trees and cover, and open clearings remain connected.

Compact dungeons retain multiple rooms. **Large rooms and halls** still creates larger spaces than the mixed setting on a 30×30 map. Cover is scattered inside rooms, with corridors kept clear. Very small maps leave less space for separate rooms and furniture.

[Seven map examples](examples/beta200beta2/) cover a 12×12 dungeon, 30×30 room variants and all four forests. Existing saved terrain is unchanged; generate a new map to use the adjusted layouts. Seeds are repeatable with the same settings and placed actors in this version.

## Local preview and development

`manifest.json`, `index.js` and `style.css` are at the repository root, as required for installation from a Git URL. No npm installation or build step is needed to use this extension.

With Node.js 24, run:

```sh
npm test
node preview-server.mjs
```

Open `http://127.0.0.1:8775/demo.html` for the local preview. The preview uses the same engine/UI modules, but stores its own state in the browser and has no SillyTavern chat or model connection.

The project has no npm dependencies. `npm run build` regenerates the English UI and synchronizes local module version references from `manifest.json`. The committed generated files are already ready for installation.

## Release candidate status

The suite has **2,261 passing tests in 86 files**. The chat tests simulate SillyTavern. Live narration and native TTS still need manual playtesting. [Published builds and release notes](https://github.com/2fat4u/sillytavern-combat-engine/releases).

Terrain textures and model-generated DM proposals are experimental. Full campaign/quest objectives, hidden traps and freely extensible attributes are outside the current scope.

## Feedback

Use [GitHub issues](https://github.com/2fat4u/sillytavern-combat-engine/issues) for reproducible bugs. Include the extension version, the action you took and what differed from the expected result. Share only a minimal combat/debug example you want to make public; do not include credentials or private chat content.

## Credits and license

**Development credits:** Project direction, gameplay decisions and manual playtesting by **[2fat4u](https://github.com/2fat4u)**. Substantial portions of the programming, debugging, automated tests and documentation were developed with **ChatGPT/Codex (OpenAI)**. [Full credits](CREDITS.md).

[MIT](LICENSE). The original extension notice is preserved in [NOTICE](NOTICE).
