# Banner

Banners are persistent ads pinned to the top or bottom of the screen. Use them on **idle screens** — main menu, lobby, pause overlay — and hide them during active gameplay.

## When to use

* You have a stable UI region where a banner won't overlap with controls.
* You want medium-tier passive monetization without interrupting the player.
* For more flexible placements (multiple banners, custom positions, responsive layouts) use [Advanced Banners](advanced-banners.md) instead.

## Is Banner Supported

Check this before reserving screen space or showing banner UI. Hide banner areas on platforms that do not support banners.

```lua
bridge.advertisement.is_banner_supported()
```

<details>

<summary>Platform support · 12 of 28 platforms</summary>

**Supports:** `bitquest`, `crazy_games`, `dlightek`, `facebook`, `game_distribution`, `gamepush`, `jio_games`, `msn`, `ok`, `vk`, `xiaomi`, `yandex`

**Does not support:** `absolute_games`, `discord`, `gamesnacks`, `huawei`, `lagged`, `microsoft_store`, `playdeck`, `playgama`, `poki`, `portal`, `reddit`, `samsung`, `telegram`, `tiktok`, `y8`, `youtube`

</details>

## Show Banner

Show a banner in a stable UI area where it will not overlap gameplay controls.

```lua
local bridge = require("bridge.bridge")

function init(self)
	local position = "bottom" -- optional, "top" | "bottom", default = "bottom"
	local placement = "test_placement" -- optional
	bridge.advertisement.show_banner(position, placement)
end
```

## Hide Banner

Hide the current banner before gameplay resumes or when the screen no longer has safe space for it.

```lua
bridge.advertisement.hide_banner()
```

## Banner State

Track banner state to adjust layout, avoid empty ad space, and debug failed loads.

```lua
bridge.advertisement.banner_state()
```

```lua
local bridge = require("bridge.bridge")

function init(self)
	bridge.advertisement.on("banner_state_changed", function (_, state)
		print("Banner state changed: ", state)
	end)
end
```

Possible values: `loading`, `shown`, `hidden`, `failed`.
