# Halfsour

Halfsour lets [Pulumi](https://www.pulumi.com) run a program written in [Pkl](https://pkl-lang.org).

> Nothing is implemented yet. Version 0.0.0 holds the crate's name while the design is worked out here.

It is to provide `pulumi-language-pkl`, the plugin that Pulumi starts for a project whose `Pulumi.yaml` says `runtime: pkl`. The plugin evaluates and renders the program with [Brinery](https://github.com/radiosilence/brinery), then hands the result to Pulumi's HCL runtime.

## Why

Brinery alone writes a file that has to be rebuilt before each `pulumi up`. With a language host, `pulumi preview` reads the Pkl itself, so there is no generated file to commit, forget or leave stale.

## Licence

MIT; see [LICENSE](LICENSE).
