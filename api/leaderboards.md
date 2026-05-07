# Leaderboards

Leaderboards rank players by score. Bridge wraps native platform leaderboards and provides an in-game data API when the platform does not render a leaderboard UI. **The module is optional** — implement it only if your game has comparable scores.

## Leaderboard types — pick logic by `leaderboards.type`

First read [`leaderboards.type`](#leaderboards-type). It tells you which leaderboard flow the current platform supports:

| Type           | What you do                                              | What the platform does          |
| -------------- | -------------------------------------------------------- | ------------------------------- |
| `not_available` | Hide all leaderboard UI                                  | nothing                         |
| `in_game`      | Call `setScore(...)`, render your own UI from `getEntries(...)` | nothing — you draw the board |
| `native`       | Call `setScore(...)` only                                | Renders the leaderboard itself  |
| `native_popup` | Call `setScore(...)` and `showNativePopup()` to open it  | Renders an overlay              |

## Leaderboards Type

Returns the leaderboard mode for the current platform. Use it to decide which leaderboard UI to show or hide.

```javascript
bridge.leaderboards.type
```

| Type | Game logic |
| ---- | ---------- |
| `not_available` | Hide leaderboard UI. |
| `in_game` | Call `setScore(...)` and render your own leaderboard with `getEntries(...)`. |
| `native` | Call `setScore(...)` only. The platform renders the leaderboard, and `getEntries(...)` is unavailable. |
| `native_popup` | Call `setScore(...)` and open the native overlay with `showNativePopup(...)`. `getEntries(...)` is unavailable. |

<details>

<summary>Platform support · 9 of 28 platforms</summary>

**`in_game` supports:** `bitquest`, `y8`, `yandex`

**`native` supports:** `gamesnacks`, `jio_games`, `lagged`, `msn`, `youtube`

**`native_popup` supports:** `facebook`

**Does not support:** `absolute_games`, `crazy_games`, `discord`, `dlightek`, `game_distribution`, `gamepush`, `huawei`, `microsoft_store`, `ok`, `playdeck`, `playgama`, `poki`, `portal`, `reddit`, `samsung`, `telegram`, `tiktok`, `vk`, `xiaomi`

</details>

## Setup

Configure leaderboards in `playgama-bridge-config.json`. Add an `id` for each leaderboard and use that ID in game code. If a platform uses a different native ID, map it under that platform key. Use the [config editor](https://playgama.github.io/bridge-config-editor/) to create or update the config.

```json
{
    ...    
    "leaderboards": [
        {
            "id": "test_leaderboard", // use this id in game logic
            "<ANY_PLATFORM_ID_HERE>": "<OVERRIDED_ID_FOR_PLATFORM_HERE>"
        }
    ]
}
```

## Set Score

Submit the player's score after a meaningful result, such as level completion or game over. Avoid submitting temporary or per-frame values.

```lua
local bridge = require("bridge.bridge")

function init(self)
    local leaderboardId = "YOUR_LEADERBOARD_ID" -- id that you specified in the config file
    local score = 42

    bridge.leaderboards.set_score(leaderboardId, score, function ()
        -- success
    end, function ()
        -- error
    end)
end
```

## Get Entries

Load leaderboard entries when `leaderboards.type` is `in_game` and render them in your own UI.

```lua
local bridge = require("bridge.bridge")

function init(self)
    local leaderboardId = "YOUR_LEADERBOARD_ID" -- id that you specified in the config file
    bridge.leaderboards.get_entries(leaderboardId, function (_, data)
        -- success
        for key, value in pairs(data) do
            print("ID:", value.id)
            print("Name:", value.name)
            print("Photo:", value.photo)
            print("Score:", value.score)
            print("Rank:", value.rank)
        end
    end, function ()
        -- error
    end)
end
```

## Show Native Popup

Opens the platform's native leaderboard overlay. Use it only when `leaderboards.type` is `native_popup`.

```lua
local bridge = require("bridge.bridge")

function init(self)
    local leaderboardId = "YOUR_LEADERBOARD_ID" -- id that you specified in the config file

    bridge.leaderboards.show_native_popup(leaderboardId, function ()
        -- success
    end, function ()
        -- error
    end)
end
```
