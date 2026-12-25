# Changelog

## 0.2.0

- `attach` drives a page of a program that runs already and listens on a debugging port, such as a window with WebView2; `detach` lets go of it. Neither ends the program or its browser.

## 0.1.1

- Finds and starts the browser on Windows also when the environment was cleaned; nothing writes to a folder named `%SystemDrive%` any more.
- `type` presses the keys one by one, so the page gets the events of a keyboard; `fill` still puts the text in at once.

## 0.1.0

First version: one hidden browser for a whole run, a clean context for every test, waiting without sleeps, a picture and the console of what failed.
