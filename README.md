# rex-annotate

[![Demo: annotating a Claude Code reply in Rex](https://cap.so/api/video/og?videoId=ypt4jsdpmk0m7t9&)](https://cap.so/s/ypt4jsdpmk0m7t9)

Annotate terminal output in [Rex](https://www.superlogical.com/rex), then hand all your notes to a coding agent at once.

Agents ask several things at once and bury decisions in long replies. With rex-annotate you answer each one in place: select the sentence, pick **yes** / **no** / **explain this to me**, or type your own note. Then send every answer back in a single paste.

Say your agent replies:

```
⏺ I found three ways to fix the flaky login test:
  1. Retry the request up to 3 times.
  2. Mock the auth server in the test.
  3. Increase the timeout from 5s to 30s.
  I'd go with option 2. I also bumped axios to 1.8.0 while I was in there.
  Should I update the other 12 tests that use the same pattern?
```

You select four sentences and answer each one. `cmd+shift+enter` pastes this into the agent's prompt:

```
Annotations on the output above:

1. > Mock the auth server in the test.
   yes

2. > I also bumped axios to 1.8.0 while I was in there.
   no — revert that, keep this change to the test fix

3. > Increase the timeout from 5s to 30s.
   explain this to me

4. > Should I update the other 12 tests that use the same pattern?
   yes, but in a separate PR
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

Every key and every canned response can be changed. Set a key to `false` to leave it unbound. For example, to answer code reviews faster and drop the copy key:

```lua
require("annotate").setup{
  keys = { mode = "alt+cmd+a", copy = false },
  verdicts = { "looks good", "change this", "explain this to me", "out of scope", "add a test" },
}
```

The defaults:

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
  paste_on_stop = false, -- stopping with the mode key also pastes into the focused pane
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
