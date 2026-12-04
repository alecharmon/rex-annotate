# rex-annotate

Annotate terminal output in [Rex](https://www.superlogical.com/rex), then hand all your notes to a coding agent at once.

Select a sentence, press a key, answer **yes** / **no** or type a note. Do that as many times as you like, then paste every annotation into the agent's prompt as a single paste:

```
Annotations on the output above:

1. > the server listens on port 8080
   no — should be 3000

2. > tests passed
   yes
```

## Install

```sh
curl -o ~/.config/rex/annotate.lua https://raw.githubusercontent.com/OWNER/rex-annotate/main/annotate.lua
echo 'require("annotate").setup()' >> ~/.config/rex/init.lua
rex config reload
```

## Use

| Key | Action |
| --- | --- |
| `cmd+shift+m` | Toggle annotate mode: every mouse selection asks for a note |
| `cmd+shift+a` | Annotate the copied text |
| `cmd+shift+enter` | Paste all annotations into the focused pane |
| `cmd+shift+c` | Copy all annotations to the clipboard |
| `cmd+shift+r` | Review the list, untick any to drop |

**Annotate mode** (easiest): press `cmd+shift+m`. A narrow **ANNOTATE MODE** pane opens beside the current one and lists your pending annotations as you add them. Now just select text, in any pane: each selection opens the prompt. Press `cmd+shift+m` again, or close the pane, to stop.

**One at a time:**

1. Select text and copy it with `cmd+c`. If you turn on **Settings → Copy on Selection**, selecting is enough.
2. Press `cmd+shift+a`, then pick an answer or type a note.
3. Repeat, then press `cmd+shift+enter` in the agent's pane. The text is pasted but not sent, so you can edit it first. Pasting or copying empties the list.

Every action is also in the command palette, under **Annotate**.

## Configure

```lua
require("annotate").setup{
  keys = { mode = "cmd+shift+m", add = "cmd+shift+a", paste = "cmd+shift+enter", copy = "cmd+shift+c", review = "cmd+shift+r" },
  verdicts = { "yes", "no", "not sure" },
}
```

Pending annotations are kept in `$XDG_STATE_HOME/rex-annotate.json` (default `~/.local/state`), so they survive `rex config reload`. Agents can read that file too.

Scripts can add annotations without the prompt:

```sh
rex do annotate_add quote="tests passed" note="yes"
```

## Limits

- The clipboard is read on the machine running the Rex server, using `pbpaste`, `wl-paste` or `xclip`. With a remote server, use `rex do annotate_add quote=…` instead.
- The prompt opens in the command palette, not next to the selection. Rex can't place it elsewhere.
- The annotate-mode pane runs a `rex do` script, because config actions can't hear selection events. The pane also shows that the mode is on.
- Annotations aren't highlighted in the terminal. Rex has no API for that yet.
