This repo explores what it might look like to stitch together a simple webview component from Rust libraries.  If you could start a new browser project from scratch, and it was intended to be modular, using existing libraries in the Rust ecosystem whenever possible, and you wanted to make use of lessons from mistakes in the past, what would that browser look like?

Possible HTML parsers:
* https://github.com/y21/tl
* https://github.com/servo/html5ever
* https://github.com/cloudflare/lol-html
* https://github.com/untitaker/html5gum

Possible JS engines:
* https://github.com/boa-dev/boa
* https://github.com/denoland/rusty_v8