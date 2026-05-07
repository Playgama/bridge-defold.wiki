# Rewarded

Rewarded ads are **opt-in** full-screen ads. The player chooses to watch in exchange for an in-game reward, such as an extra life, double coins, a hint, or a skip. They usually have high eCPM and low friction because the player consents.

## When to use

* The player can use a small boost (revive, extra hint, skip a hard level).
* You have premium content gated behind a soft paywall — let non-paying players unlock it via an ad.
* You want to convert engagement into revenue without hurting retention.

## Is Rewarded Supported

Check this before showing a rewarded-ad button.

```lua
bridge.advertisement.is_rewarded_supported()
```

<details>

<summary>Platform support · 26 of 28 platforms</summary>

**Supports:** `absolute_games`, `bitquest`, `crazy_games`, `dlightek`, `facebook`, `game_distribution`, `gamepush`, `gamesnacks`, `huawei`, `jio_games`, `lagged`, `microsoft_store`, `msn`, `ok`, `playdeck`, `playgama`, `poki`, `portal`, `samsung`, `telegram`, `tiktok`, `vk`, `xiaomi`, `y8`, `yandex`, `youtube`

**Does not support:** `discord`, `reddit`

</details>

## **Rewarded State**

Track state changes to grant the reward only when the final state is `rewarded`. For muting and pausing the game, prefer the universal platform [`AUDIO_STATE_CHANGED`](../platform.md#is-audio-enabled) / [`PAUSE_STATE_CHANGED`](../platform.md#pause) events described below instead of reacting to each ad state separately.

```lua
bridge.advertisement.rewarded_state()
```

Possible values: `loading`, `opened`, `closed`, `rewarded`, `failed`.

```lua
local bridge = require("bridge.bridge")

function init(self)
	bridge.advertisement.on("rewarded_state_changed", function (_, state)
		print("Rewarded state changed: ", state)
	end)
end
```

## **Rewarded Placement**

Read the current rewarded placement when one button can request different rewards. Use it to decide which reward to grant after the state becomes `rewarded`.

```lua
bridge.advertisement.rewarded_placement()
```

## **Show Rewarded Ad**

Request a rewarded ad from a direct player action, such as tapping "Watch ad for reward".

```lua
local placement = "test_placement" -- optional
bridge.advertisement.show_rewarded(placement)
```
