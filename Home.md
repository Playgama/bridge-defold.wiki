# Setup

## Integration steps

Use this order for a new integration:

1. Install the Bridge package for your engine.
2. Create or update `playgama-bridge-config.json` in the [config editor](https://playgama.github.io/bridge-config-editor/).
3. Wait for Bridge initialization before calling SDK APIs.
4. Read `platform.language` and apply localization.
5. Load saved progress with `storage.get(...)`.
6. Send `platform.sendMessage('game_ready')` when the first playable frame is ready.
7. Add interstitial ads at natural pauses, such as level transitions or game over.

### Installation

Copy the `Source code.zip` link from the [GitHub release page](https://github.com/Playgama/bridge-defold/releases) and add it as a dependency in your project settings.

<figure><img src="assets/defold_dependency_setup.png" alt=""><figcaption></figcaption></figure>

Then select `Project` → `Fetch Libraries`.

### Config

Use the [config editor](https://playgama.github.io/bridge-config-editor/) to create or update `playgama-bridge-config.json`. Import it into `res/web` and add the `/res` folder to `Bundle Resources`. This file stores SDK settings: platform identifiers, in-game purchases, ad placements, and more.

<figure><img src="assets/defold_bundle_resources.png" alt=""><figcaption></figcaption></figure>

### Initialization and Build

The Defold package initializes Bridge automatically while the game loads. No extra initialization call is required.

Select the Bridge index template before building.

<figure><img src="assets/defold_index_template.png" alt=""><figcaption></figcaption></figure>
