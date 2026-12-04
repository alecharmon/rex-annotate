# rex-annotate

Annotate terminal output in [Rex](https://www.superlogical.com/rex), then hand all your notes to a coding agent at once.

Turn on annotate mode, select a sentence, and answer **yes** / **no** / **explain this to me**, or type your own note. Do that as many times as you like, then paste every annotation into the agent's prompt as one paste:

```
Annotations on the output above:

1. > the server listens on port 8080
   no — should be 3000

2. > tests passed
   yes
```

## Install

```sh
curl -o ~/.config/rex/annotate.lua https://raw.githubusercontent.com/alecharmon/rex-annotate/main/annotate.lua
echo 'require("annotate").setup()' >> ~/.config/rex/init.lua
rex config reload
```

## Use

| Key | Action |
| --- | --- |
| `cmd+shift+m` | Toggle annotate mode |
| `cmd+shift+a` | Annotate the copied text |
| `cmd+shift+enter` | Paste all annotations into the focused pane |
| `cmd+shift+c` | Copy all annotations to the clipboard |
| `cmd+shift+r` | Review the list, untick any to drop |

**Annotate mode:** press `cmd+shift+m`. An **ANNOTATE MODE** pane opens beside the current one and lists your annotations as you add them. Select text in any pane, and the prompt opens as soon as you let go. While the prompt is open, the pane shows the full selection. Press **Enter** or **Ctrl-C** in the pane, or `cmd+shift+m` again, to copy every annotation to the clipboard and close it.

**Without the mode:** copy some text with `cmd+c`, then press `cmd+shift+a`.

When you're done, press `cmd+shift+enter` in the agent's pane. The text is pasted but not sent, so you can edit it first. Pasting or copying empties the list.

Every action is also in the command palette, under **Annotate**.

Annotate mode works in panes on remote Rex servers too. Selections inside programs that handle the mouse themselves, such as Claude Code or vim, are picked up through their clipboard copy.

## Configure

Every key and every canned response can be changed. Set a key to `false` to leave it unbound.

```lua
require("annotate").setup{
  keys = {
    mode = "cmd+shift+m",
    add = "cmd+shift+a",
    paste = "cmd+shift+enter",
    copy = "cmd+shift+c",
    review = "cmd+shift+r",
  },
  verdicts = { "yes", "no", "explain this to me", "not sure" },
  rex = nil, -- path to the rex binary, if it isn't found on its own
}
```

Pending annotations are kept in `$XDG_STATE_HOME/rex-annotate.json` (default `~/.local/state`), so they survive `rex config reload`. Agents can read that file too.

Scripts can add annotations without the prompt:

```sh
rex do annotate_add quote="tests passed" note="yes"
```

## How it works

Config actions can't hear Rex events, so annotate mode starts a small `rex do` watcher on the machine running your config. The watcher connects to the server that holds the focused pane and listens for selections there. The side pane is display-only: a raw `cat` the watcher draws into, so it runs on any host. When the pane exits, the watcher copies the list and stops.

## Limits

- The prompt opens in the command palette, not next to the selection. Rex can't place prompts anywhere else.
- Annotated text isn't highlighted in the terminal. Rex has no API for that.
- `cmd+shift+a` reads the clipboard with `pbpaste`, `wl-paste` or `xclip` on the machine running the Rex server.

## License

MIT
