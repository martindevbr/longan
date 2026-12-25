<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/logo-light.svg">
    <img alt="Longan" src="assets/logo-light.svg" width="420">
  </picture>
</p>

# Longan

[![CI](https://github.com/martindevbr/longan/actions/workflows/ci.yml/badge.svg)](https://github.com/martindevbr/longan/actions/workflows/ci.yml)

Page tests that are light on the computer. Longan drives the Edge, Chrome or Chromium that is already there, from a program in [Lychee](https://github.com/martindevbr/lychee): one hidden browser for the whole run, and for every test a page with cookies, storage and cache of its own.

```
import "github.com/martindevbr/longan"

fn login(p longan.Page) ! {
	longan.open(p, "/login")?
	longan.fill(p, "#name", "Ana")?
	longan.click(p, "text=Sign in")?
	longan.wait_text(p, "Hello, Ana")?
	longan.fits(p, "body")?
}

fn main() ! { exit(longan.run([longan.Test{name: "login", do: login}], longan.Options{site: "http://127.0.0.1:8080"})?) }
```

`lychee add github.com/martindevbr/longan@v0.2.0` adds it; nothing else is installed. A run says:

```
FAIL  login  10397 ms
      waited 10000 ms for the text "Hello, Ana"
      the page: http://127.0.0.1:8080/login "Sign in"
      it shows: Name Password Sign in Wrong password
      picture: target/shots/login-failed.png
1 tests, 1 failed, 11.2 s, 1 at once, browser ready after 469 ms, 436 MB at most
```

- **No sleeps.** Every step waits for what it needs, looking every 20 ms inside the page, and says what it waited for and what the page showed. A click waits until its target is in sight, at rest, enabled and not covered; if the page moves in that moment, the click reaches no neighbour and is done again.
- **Few processes.** Edge starts 14 extensions of its own in every hidden browser; Longan switches them off. Three pages at once took 10 processes and 195 MB on one Windows PC, 25 processes and 519 MB before that.
- **Errors fail the test.** An exception that nobody caught in the page is enough.
- **Nothing stays behind.** The browser ends with the program, also after Ctrl+C or when the program is killed, and its profile is removed, at the latest by the next run.
- **One browser on the whole computer** by default: other programs with Longan wait for their turn. `LONGAN_BROWSERS=2` allows two.
- **Never your browser.** It has no window and a profile of its own, and signs in nowhere.

A window with WebView2 or an Electron program can be tested too: start it with a debugging port, then `longan.attach("notes", port, "", longan.Options{})` gives its page. Longan never ends a program or a browser it has not started. [examples/window](examples/window/window.lych) does it with a window of [guarana](https://github.com/martindevbr/guarana).

[AGENTS.md](AGENTS.md) is the whole reference, in less than 60 lines. `lychee test tests/longan_test.lych` runs the tests; `LYCHEE` names the compiler when it is not on the PATH.

## Limits

Chromium browsers only. A frame of another site and a second window cannot be reached. While it runs, the browser listens for commands on a port of 127.0.0.1 that it chooses, and any program of this computer can use that port: do not open pages with real accounts. It was tried on Windows with Edge and on Linux with Chromium.
