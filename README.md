# prism-builds

The built Pillar runtimes that installs download: `prism.js` (iPhone) and
`prism-desktop.js` (desktop). They are generated from
`adynt8/prism`; don't edit them here.

`plugins/` and `themes/` are frozen copies kept so that phones still running
an older build keep working. They are no longer updated. The live ones are in
[prism-store](https://github.com/adynt8/prism-store), and that's where pull
requests go.

The website moved to [prism-site](https://github.com/adynt8/prism-site).

`store/store.json` (with `store.json.sig`) is the signed store list installs
trust: every plugin pinned to the fingerprint of its reviewed code, and the
block list. It's made by the Sign store workflow in `adynt8/prism`.

`test/` holds the Guard Check plugin, installed only from Pillar's Safety page.
