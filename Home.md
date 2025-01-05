This repo explores what it might look like to stitch together a simple webview component from Rust libraries.  If you could start a new browser project from scratch, and it was intended to be modular, using existing libraries in the Rust ecosystem whenever possible, and you wanted to make use of lessons from mistakes in the past, what would that browser look like?

Possible HTML5 tokenizers/parsers/tree builders:
* https://github.com/servo/html5ever (tree-builder tests passing)
* https://github.com/KWARC/rust-libxml
* Make an alternative to the html5ever tokenizer/parser combo that has the same feature set (namespaces, stream parsing, fragment parsing, most of the HTML5 state machine)

Possible DOM implementations:
* [RcDom](https://docs.rs/markup5ever_rcdom/latest/markup5ever_rcdom/struct.RcDom.html) (tree-builder tests passing)
* https://github.com/fitzgen/dodrio

Possible layout libraries:
* https://github.com/DioxusLabs/taffy
* https://gitlab.com/john_t/layout-engine
* https://github.com/nicopap/cuicui_layout
* https://github.com/facebook/yoga

Possible CSS parsers:
* https://github.com/servo/rust-cssparser
* https://github.com/linebender/simplecss
* https://github.com/rs-tml/rcss
* https://gitlab.com/MAlrusayni/css-style

Possible JS engines:
* https://github.com/boa-dev/boa
* https://github.com/denoland/rusty_v8

Projects that were explored:
* https://github.com/y21/tl (no support for namespaces)
* https://github.com/cloudflare/lol-html (only supports html, svg and math namespaces by way of an enum)
* https://github.com/untitaker/html5gum (intended for [simple scraping applications](https://github.com/untitaker/html5gum/blob/main/examples/tokenize_with_state_switches.rs))
* https://github.com/tafia/quick-xml (got pretty far, but it's not clear how to get fragment parsing working)
* https://github.com/RazrFalcon/xmlparser (doesn't look like there is a permissive parsing mode, and it's not clear how to use the fragment parsing without a complete input `&str`)

## Related projects

### Servo

A lot of time and skill have gone into [Servo](https://github.com/servo/servo), but it's not what I'm thinking of here.  It's a pretty massive, top-down project, focusing on fleshing out a fully-fledged browser with all of the bells and whistles.  It is not focused on being pure-Rust, nor does it pay close attention to details like a smooth rendering experience.  There are thousands of open issues.  Many of the libraries that it relies upon are Mozilla/Servo-specific, an approach that has its benefits, but might miss some insights from the Rust ecosystem.  For a new browser, I'm thinking of something that starts out small and keeps a focus on quality, and then gradually expands from there.

### Gosub

The [Gosub project](https://github.com/gosub-io/gosub-engine) is a noble effort, and I wish them the best of luck.  But in pursuit of learning, they're focused on rewriting everything from scratch, and they do not prioritize drawing from existing libraries in the Rust ecosystem.

### WebKit

It might be possible to use some of the [low-level WebKit code](https://github.com/WebKit/webkit/blob/main/Source/WebCore/html/parser/HTMLTokenizer.cpp).  But the subtleties of Rust/C interop feel especially risky here, given how complex browsers are.