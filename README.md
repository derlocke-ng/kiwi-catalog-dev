# kiwi-catalog-dev

The development catalog of Kiwi Network: the app template and test apps for
[kiwi-updater](https://github.com/derlocke-ng/kiwi-updater). It keeps
examples and experiments out of the
[Kiwi catalog](https://github.com/derlocke-ng/kiwi-catalog), which lists the
apps meant for everyday use.

## Use

On a machine you test on:

```bash
kiwi catalog add https://github.com/derlocke-ng/kiwi-catalog-dev.git
```

```bash
kiwi install kiwi-template
```

Adding a catalog means trusting it: installing one of its apps runs that
app's `install.sh`. Remove it again with
`kiwi catalog remove https://github.com/derlocke-ng/kiwi-catalog-dev.git`;
installed apps stay until you uninstall them.

## Apps

| App | What it is |
|---|---|
| [kiwi-template](https://github.com/derlocke-ng/kiwi-template) | starting point for a Kiwi desktop app, with the shared kit and an example app |
| [kiwi-agent](https://github.com/derlocke-ng/kiwi-agent) | Kiwi Agent: a person's computer in its Kiwi network (its VPN, disk, updates; join, bind, leave) |

One line per app in `apps.list`.
