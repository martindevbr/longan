# Longan for agents: the whole surface

Page tests in Lychee, in one hidden Chromium. `import "github.com/martindevbr/longan"`, names with `longan.` before them.

A test is a named function `fn(p longan.Page) !`, or a literal that uses nothing from outside; it fails by `?`, `fail`, `assert`, any runtime error, or an uncaught error in the page.

```
run(tests []Test, Options{...}) !int       how many failed; prints a line for each: `exit(longan.run(...)?)`
Test{name: "login", do: login}
Options{site: "http://127.0.0.1:8080"}     where "/login" is; also at_once, wait_ms (10000), width (1280), height (800), shots
```

```
attach(name, port, "part of the address", Options{...}) !Page     a page of a program that runs already with --remote-debugging-port, WebView2 too
detach(p)                                  lets go; the program, its browser and the page go on
```

An attached page keeps its size, focus and data, and nobody looks for uncaught errors at the end: ask `errors(p)`. Longan ends only browsers it has started. Example: `examples/window`.

Arguments of the program choose tests by a part of their name; `--slow` lists what took 300 ms or longer.

```
open(p, "/login")   reload(p)              wait until loaded
click(p, sel)  double_click  right_click  hover        wait until it is visible, at rest, enabled and on top
fill(p, sel, "text")                       empties a field and puts the text in at once
type(p, "text\n")                          key by key where the focus is; \n is Enter
press(p, "Ctrl+Shift+F10")                 letters, digits, signs, F1-F12, Space, Enter, Escape, Tab, Backspace, Delete, Home, End, PageUp, PageDown, ArrowLeft...

wait_for(p, sel)   wait_gone(p, sel)   wait_text(p, "Saved")
until(p, "the list to load", "items.length > 3")       any JavaScript expression, also a promise; the words are for the message
text(p, sel) !str                          waits for the element; of a field, its value
visible(p, sel) !bool                      now, without waiting
eval(p, "code") !Json   get[int](p, "items.length") !int      the value of an expression, after its promise; get[T] also for structs

shot(p, "name") !str                       PNG in target/shots, gives the path
viewport(p, 390, 800)                      below 500 wide it is a phone
fits(p, "body")                            fails when an element sticks out of the window or a text out of its box
block(p, ["*.png"])   offline(p, true)
errors(p) ![]str                           uncaught errors so far, and forgets them: for a test that expects some
refused(p)  console(p)  dialogs(p)         "404 http://...", "log: text", texts of alert/confirm/prompt
p.yes = false                              answers the next dialogs with Cancel
p.wait_ms = 30000                          the limit of each step from here on
call(p, "Emulation.setEmulatedMedia", "{...}") !Json          any command of the DevTools protocol
```

A selector is CSS, or `text=Save` for the smallest element with exactly this text. The first visible match counts.

Rules:

- Never `sleep`: wait for what you would look at. If nothing on the page says that a step is done, use `until` with the state of the page or a request.
- A step that failed says what it saw. Read it, and the picture, before you change the test.
- Tests run at the same time: each needs data of its own on the server.
- A literal in `do` cannot use variables from outside; pass values by `Options.site` or the environment.
- Look at a server's answer with `eval(p, "fetch('/api/x').then(r => r.json())")`.

Files: `wire.lych` the connection, `browser.lych` start and end, `page.lych` opening, asking, waiting, `input.lych` mouse and keys, `look.lych` the rest, `run.lych` the runner, `attach.lych` pages of other programs. Tests: `lychee test tests/longan_test.lych`.
Environment: LONGAN_BROWSER the path of the browser, LONGAN_BROWSERS how many may run on the computer (1).
