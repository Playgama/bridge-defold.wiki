# Achievements

Use achievements to mark in-game milestones, such as defeating the first boss or collecting 100 coins. Optional. Check `isSupported`, then call `unlock(...)` when the criteria are met.

**Support**

Check this before enabling achievement logic or showing achievement UI.

```lua
bridge.achievements.is_supported()
```

Check this before calling `getList(...)`. Some platforms can unlock achievements but cannot return the full list.

```lua
bridge.achievements.is_get_list_supported()
```

Check this before showing a native achievement overlay.

```lua
bridge.achievements.is_native_popup_supported()
```

<details>

<summary>Platform support · 2 of 28 platforms</summary>

**Supports:** `lagged`, `y8`

**Does not support:** `absolute_games`, `bitquest`, `crazy_games`, `discord`, `dlightek`, `facebook`, `game_distribution`, `gamepush`, `gamesnacks`, `huawei`, `jio_games`, `microsoft_store`, `msn`, `ok`, `playdeck`, `playgama`, `poki`, `portal`, `reddit`, `samsung`, `telegram`, `tiktok`, `vk`, `xiaomi`, `yandex`, `youtube`

</details>

**Unlock achievement**

Unlock an achievement after the player meets its in-game condition. Send each achievement only once.

```lua
local bridge = require("bridge.bridge")

function init(self)
    local options = {
        y8 = {
            achievement = "ACHIEVEMENT_NAME",
            achievementkey = "ACHIEVEMENT_KEY"
        },
        lagged = {
            achievement = "ACHIEVEMENT_ID"
        }
    }

    bridge.achievements.unlock(options, function ()
        -- success
    end, function ()
        -- error
    end)
end
```

<details>

<summary>Platform support · 2 of 28 platforms</summary>

**Supports:** `lagged`, `y8`

**Does not support:** `absolute_games`, `bitquest`, `crazy_games`, `discord`, `dlightek`, `facebook`, `game_distribution`, `gamepush`, `gamesnacks`, `huawei`, `jio_games`, `microsoft_store`, `msn`, `ok`, `playdeck`, `playgama`, `poki`, `portal`, `reddit`, `samsung`, `telegram`, `tiktok`, `vk`, `xiaomi`, `yandex`, `youtube`

</details>

**Get List**

Returns the achievement list when the platform supports it. The returned fields are platform-specific.

```lua
local bridge = require("bridge.bridge")

function init(self)
    local options = { }
    bridge.achievements.get_list(options, function (_, data)
        -- success
    end, function ()
        -- error
    end)
end
```

<details>

<summary>Platform support · 1 of 28 platforms</summary>

**Supports:** `y8`

**Does not support:** `absolute_games`, `bitquest`, `crazy_games`, `discord`, `dlightek`, `facebook`, `game_distribution`, `gamepush`, `gamesnacks`, `huawei`, `jio_games`, `lagged`, `microsoft_store`, `msn`, `ok`, `playdeck`, `playgama`, `poki`, `portal`, `reddit`, `samsung`, `telegram`, `tiktok`, `vk`, `xiaomi`, `yandex`, `youtube`

</details>

**Show Native Popup**

Some platforms can show a built-in achievement overlay. Use it instead of building custom UI when available.

```lua
local bridge = require("bridge.bridge")

function init(self)
    local options = { }
    bridge.achievements.show_native_popup(options, function ()
        -- success
    end, function ()
        -- error
    end)
end
```

<details>

<summary>Platform support · 1 of 28 platforms</summary>

**Supports:** `y8`

**Does not support:** `absolute_games`, `bitquest`, `crazy_games`, `discord`, `dlightek`, `facebook`, `game_distribution`, `gamepush`, `gamesnacks`, `huawei`, `jio_games`, `lagged`, `microsoft_store`, `msn`, `ok`, `playdeck`, `playgama`, `poki`, `portal`, `reddit`, `samsung`, `telegram`, `tiktok`, `vk`, `xiaomi`, `yandex`, `youtube`

</details>
