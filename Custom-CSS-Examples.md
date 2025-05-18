# Information

Using MoonbouncePlus, you can add custom CSS to display in the Moonbounce Portal (the game rendered on the screen)!  
On the [MoonbouncePlus Settings Page](https://moonbounce.gg/u/@me/settings?moonbounceplus) (
<a href="https://moonbounce.gg/u/@me/settings?moonbounceplus">
<img src="https://img.shields.io/badge/Settings-orange.svg">
</a>), scroll to the bottom and you will see a text area to paste custom CSS into.

If you wish to edit your CSS live in a Userstyle Editor (such as Stylus), you may need to copy your CSS from the root page to the Moonbounce element.  
This can be achieved through another userscript I wrote to do just that, found [here](https://github.com/Jordy3D/user_____/tree/main/scripts#:~:text=Duplicate%20Styles%20to%20Shadow).

# Styles

Below are some examples of custom CSS that may enhance or improve your experience in Moonbounce!  
Please feel free to create an Issue for other useful CSS you make or come across!

## Compact Item Drop Notifications

This severely shrinks down the item drop notifications, and make them follow the system theme.

<img src="https://github.com/user-attachments/assets/a8d75191-f4c4-4af1-8848-3b265c03ea35" alt="CompactNotifications" width="300">

<details>
<summary>Show CSS</summary>

```css
/* Compact Drops */

#pickup-notification-container {
    --image-size: 25px;
    --gap-size: 5px;
    --pickup-width: 300px;
    --border-radius: 0px;

    > div {
        > div {
            background: var(--background-color);
            color: var(--text-color);
            border: 2px solid var(--text-color);
            border-radius: var(--border-radius);

            padding: var(--gap-size);
            gap: var(--gap-size);
            min-height: unset;
            width: var(--pickup-width);

            > div {
                padding: 0;
                background: none;
            }
        }
    }

    div[class*="_image_"] {
        width: var(--image-size);
        height: var(--image-size);
    }

    div:has(> div[class*="_title_"]) {
        padding: 0px;
    }
    div[class*="_title_"] {
        color: inherit;
    }
    div[class*="_title_"] + div {
        display: none;
    }
}
```

</details>

## Button Bar

If you have the Vertical option set in the Settings, will replace the buttons with a bar instead.  
Some options are configurable at the top (everything with the `--` in front of it), but you likely only want to modify `--menuBarWidth`.

> [!WARNING]
> Will visually break if the Vertical setting is not enabled. Enable it here: <a href="https://moonbounce.gg/u/@me/settings?moonbounceplus"> <img src="https://img.shields.io/badge/Settings-orange.svg"> </a>

| Before                                                                                                                         | After                                                                                                                         |
| ------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------- |
| <img src="https://github.com/user-attachments/assets/f9593e19-d504-4d6e-9d5d-2893f2a9c0fb" alt="ButtonBar_Before" width="300"> | <img src="https://github.com/user-attachments/assets/4e31d272-9874-45c1-9d73-d48547358207" alt="ButtonBar_After" width="300"> |

<details>
<summary>Show CSS</summary>

```css
/* Button Bar */

[id="MOONBOUNCE.PORTAL"] {
    [data-testid="moonbounce.extension.controlbox"] {
        --menuBarWidth: 55px;
        --menuChatDistance: 16px;
        --focusTagSize: 20px;
        --iconMaxSize: 24px;
        --mbpIconMaxSize: 20px;

        /* Move Chat Window to fix new size */
        > div > :last-child {
            left: calc(
                var(--menuBarWidth) + var(--menuChatDistance)
            ) !important;
        }

        /* Bar itself */
        > div > :first-child {
            background: var(--background-color);
            cursor: move;

            border-radius: 1em;
            outline: 2px solid white;
            gap: 5px !important;

            > div:not(:last-child) {
                width: var(--menuBarWidth) !important;
                height: var(--menuBarWidth);
            }

            button {
                border-color: #0000 !important;
                width: var(--menuBarWidth);
                height: var(--menuBarWidth);
                justify-content: center;
                align-items: center;

                padding: 0.5em;

                svg {
                    height: 100%;
                    max-height: var(--iconMaxSize);
                    width: 100%;
                    max-width: var(--iconMaxSize);
                }
            }

            > div:not(:last-child),
            > div:not(:last-child) button {
                border-radius: inherit;
                border: none;
            }

            > :first-child,
            > :first-child button {
                border-top-left-radius: 0 !important;
                border-top-right-radius: 0 !important;

                min-height: var(--menuBarWidth);

                &:hover {
                    height: calc(
                        var(--menuBarWidth) + var(--focusTagSize)
                    ) !important;
                }
            }

            > :nth-child(2),
            > :nth-child(2) button {
                border-bottom-left-radius: 0 !important;
                border-bottom-right-radius: 0 !important;
            }

            #moonbounce-plus-button-container {
                gap: 0;
                margin: 0 !important;

                .moonbounce-plus-button {
                    border: none;
                    border-radius: 0em;
                    border-top: 1px solid white;

                    padding: 0.5em;

                    width: var(--menuBarWidth);
                    height: var(--menuBarWidth);

                    &:not(:has(+ .moonbounce-plus-button)) {
                        border-bottom: 1px solid white;
                    }

                    svg {
                        height: 100%;
                        max-height: var(--mbpIconMaxSize);
                        width: 100%;
                        max-width: var(--mbpIconMaxSize);
                    }
                }
            }
        }
    }
}
```

</details>

## Disable Text Selection when Dragging the Window

Stops the chat window from triggering text-selection when it bumps up against the sides of the page or you move too quickly.  
This also stops elements of the page being selected in the same scenarios.  
Selecting text in the message input, or selecting sent message text still functions as expected.

| Before                                                                                                                       | After                                                                                                                       |
| ---------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| <img src="https://github.com/user-attachments/assets/a915a272-564b-44bf-9151-b15c275d07f9" alt="DragFix_Before" width="300"> | <img src="https://github.com/user-attachments/assets/70f55456-3708-4cd2-a48d-f4059d989101" alt="DragFix_After" width="300"> |

<details>
<summary>Show CSS</summary>

```css
/* Disable Text Selection on Drag */

div[data-testid="moonbounce.extension.controlbox"] {
    div:not(.message) {
        &:active > * {
            user-select: none;
        }
    }

    .message-content * {
        user-select: text !important;
    }
}
```

</details>

## Transparent Portal Elements

The control options? The Chat Window? The Drop Notifications?  
All of them can be made as transparent as you want with this CSS!  
Just change the `--controlBarOpacity`, `--chatWindowOpacity`, and `--dropNotifsOpacity` variables to your desired opacity.

<details>
<summary>Show CSS</summary>

```css
[id="MOONBOUNCE.PORTAL"] {
    --controlBarOpacity: 1;
    --chatWindowOpacity: 1;
    --dropNotifsOpacity: 1;
}

/* Transparent Portal Buttons */
[data-testid="moonbounce.extension.controlbox"] > div > :first-child {
    opacity: var(--controlBarOpacity);
}
/* Transparent Chat Window */
[data-testid="moonbounce.extension.controlbox"] > div > :last-child {
    opacity: var(--chatWindowOpacity);
}
/* Transparent Pickup Notifications */
#pickup-notification-container {
    opacity: var(--dropNotifsOpacity);
}
```

</details>

## Custom Chat Window Size

Change the size of the chat window to your liking!

<details>
<summary>Show CSS</summary>

<details> 
<summary>Note</summary>
* The gross line is due to the way the chat window is structured. Trying to change the system from the current one to a more dynamic flexbox system breaks the current "scroll to bottom" functionality, so this line is a compromise to keep that functionality.<br>
The numbers used are the heights of the elements in the chat window, to maintain their sizes while allowing the message feed to take up the remaining space.<br> 
I would recommend not changing this line unless you know what you're doing.<br>
I'll be working on a better solution in the future, probably implementing my own "scroll to bottom" functionality to take over from the current one when the CSS kicks in.
</details>

```css
#chat-container {
    /* Defaults: Height = 400px | Width = 300px */
    --chatWindowHeight: 400px;
    --chatWindowWidth: 300px;

    /* If you have the bar CSS too, the following is a little more powerful */
    /*   --chatWindowWidth: calc(100vw - var(--menuBarWidth) - (var(--menuChatDistance) * 2.5)); */
    /*   --chatWindowHeight: calc(100vh - var(--menuChatDistance)); */

    height: var(--chatWindowHeight);
    width: var(--chatWindowWidth);

    #chat-window {
        height: 100%;
        width: 100%;

        flex-direction: column;

        > div {
            width: 100%;
            box-sizing: border-box;
        }
        > div:nth-child(4) {
            /* This line is gross, explanation in wiki */
            height: calc(var(--chatWindowHeight) - 63px - 1px - 44px - 48px);
        }

        #message-feed {
            height: 100%;
            box-sizing: border-box;
            overflow-y: auto;

            max-width: unset;
        }

        .message-text {
            max-width: unset;
        }
    }
}
```
</details>

## Moonbounce Cursors

Make the pointer and default cursor types look like Moonbounce's cursor items!  
Will only work in the Moonbounce app (not the site), and on this repo.

<img src="https://github.com/user-attachments/assets/08f5c72e-d968-4462-91c6-1968afe22c5e" alt="Cursors" width="300">

<details>
<summary>Show CSS</summary>
```css  
html:has([id*="moonbounce"]) {
    cursor: url("data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAYAAABzenr0AAAAAXNSR0IArs4c6QAAAWRJREFUWEdjZBhgwDjA9jOMOgAjBNy8kv+DouXduycosXPmxE6ahNbgdcDOrXPAITBj7kYwXVPXgBIib59doEqI4AyBAXdAZ2sO2McGBgZguql9BkoITJoykyohgjMEBswBMG/5R1WAc0NDaThKSKRnV6P43NDIDMyfO2c61jKNUO7BmZAGnQOePIGUCz4+PljThLu7O0oI5GRngvlUCwG6OwA9LaREWoOFZGRkUNLE+i2HUXwuICAE5peVFlMWAoPOATP7CsBuev78OZiWlJQE0+Li4mB6/5GrYDo0PAZME1tSEixOYblhwBwAiwpYLQkrol++fIkSAiLShmB+Xk46mN68aQNK2sCVGwiGwKB1AMxhppYeYGZ9NaTu0NbWBtMPnn4jKjeQHQID5gBcLSX0NILuQKqlgQFzAEqSxsKBZVeY1PcPr8HMXdvm4o1motPAoHcAIQfikqdaCIw6YDQEyA0BALZD8CHBZD23AAAAAElFTkSuQmCC") 8 8, auto !important;
  
  a, button {
    cursor: url("data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAYAAABzenr0AAAAAXNSR0IArs4c6QAAAUBJREFUWEdjZCASmFi4/0dWeubETkYiteJVRrQhA+YAmMWnj+9A8YmppQeYT2lIEAyBUQeMhsCgDwH0TA7LFcRmW4pzAdUdgO5ymAW4ygGY+KNHj8BKg8PTwDQucfRyAyMEBswB6IkNl49gIQKTl5OTAwt9/PgRTPPz86PECro4egkKD4FB5wCYy108wlHiFOY9XD7GVfWhmwdLCzhDYNA7gNS2ANVDgOYOwGXB+i1HwVLv3n8G08mxkHYBDOCSJzkE6O4AmIW4Kh+Y/MGjl1BCINDHGsWtuOTRyxWMXDBkHHD52n2UELC31kMJAVzyVAsBmjuA2KggNhvCfA7LBUlppWCtONPAoHEApQ4h5HOY+WS3iAhFAdUcgB4Se3asxGo3LI5hkrjiHF0zwRAYNA5AdwihKIDJE+o7Eh0CtHIAAJDMujCuWKv2AAAAAElFTkSuQmCC") 16 8, auto !important;
  }
}
```
</details>
