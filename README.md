# WJQ, jq but in Web

A simple wrapper around [jq-web](https://github.com/fiatjaf/jq-web). Gives you an ability of using [jq](https://github.com/jqlang/jq) in browser with any JSON data that you can copy&paste. Also you can fetch some JSON and rip it off.

## How to

It should just work in any modern Web Browser that supports WebAssembly. Just try this [example](https://astynax.me/wjq/?url=example.json&query=.message.words+%7C+map%28.word%29&flags=-c&pretty=true&autorun).
