---
title: "Resource URIs"
description: "Use otovn as a database/sql-style driver so a host program can address otovn as otovn:// URIs."
weight: 20
---

`otovn` is a command line, but the `otovn` Go package is also a
small driver that makes otovn addressable as a resource URI. A host
program registers it the way a program registers a database driver with
`database/sql`, then dereferences `otovn://` URIs without knowing
anything about how otovn is fetched.

The host that does this today is [ant](https://github.com/tamnd/ant), a single
binary that puts one URI namespace over a family of site tools. The examples
below use `ant`; any program that links the package gets the same behaviour.

## Mounting the driver

A host enables the driver with one blank import, exactly like `import _
"github.com/lib/pq"`:

```go
import _ "github.com/tamnd/otovn-cli/otovn"
```

The package's `init` registers a domain with the scheme `otovn` for the
host `otovn.com`. The standalone `otovn` binary does not change.

## Addressing records

A URI is `scheme://authority/id`. The scaffold ships one type:

| URI                              | What it is                              |
| -------------------------------- | --------------------------------------- |
| `otovn://page/<path>`    | a page, keyed by its path on otovn.com |

```bash
ant get otovn://page/<path>    # the page record
ant cat otovn://page/<path>    # just the body text
ant url otovn://page/<path>    # the live https URL
ant resolve https://otovn.com/<path> # a pasted link, back to its URI
```

As you add resolver operations in `otovn/domain.go`, each new `URIType`
becomes another addressable authority here, with no extra wiring. See
[add a command](/guides/adding-a-command/).

## Walking the graph

`ls` lists the members of a collection, and every member is itself an
addressable URI, so a host can follow the graph and write it to disk:

```bash
ant ls     otovn://page/<path>             # the pages this one links to
ant export otovn://page/<path> --follow 1 --to ./data
```

The example `links` op emits page stubs, so each listed member is a
`otovn://page/` URI in its own right. When you model edges between your
real records with `kit:"link"` tags, `ant export --follow` and `ant graph` walk
those edges too, across tools when a link points at another site's scheme.

## Why this is the same code

The driver and the binary share one definition per operation. A resolver op
answers both `otovn page` on the command line and `ant get
otovn://page/...` through a host, from the same handler and the same
client. There is no second implementation to keep in step.
