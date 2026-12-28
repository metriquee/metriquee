# Metriquee

Self-hosted application telemetry: requests, exceptions, logs, metrics, health and traces from your
apps, stored and explored on your own infrastructure.

This repository ties the Metriquee repositories together and keeps the design system and the SDK
specification. The code lives in the submodules:

| Folder | Repository | What it is | License |
|---|---|---|---|
| `SelfHosted/` | [metriquee-self-hosted](https://github.com/metriquee/metriquee-self-hosted) | The platform: ingest API, worker, query API, dashboard, installer | AGPL-3.0 |
| `Packages/metriquee-netcore/` | [metriquee-netcore](https://github.com/metriquee/metriquee-netcore) | The ASP.NET Core SDK (`Metriquee.NetCore` on NuGet) | Apache-2.0 |
| `Packages/metriquee-node/` | [metriquee-node](https://github.com/metriquee/metriquee-node) | The Node.js SDK (`@metriquee/node`) for Express, Fastify, NestJS and Next.js | Apache-2.0 |
| `Samples/netcore/` | [metriquee-sample](https://github.com/metriquee/metriquee-sample) | A .NET 10 sample API that uses the .NET SDK, for trying and testing the stack | |
| `Samples/node/` | [metriquee-sample-node](https://github.com/metriquee/metriquee-sample-node) | An Express sample app that uses the Node.js SDK | Apache-2.0 |
| `Site/` | [metriquee-site](https://github.com/metriquee/metriquee-site) | The website: landing page and documentation | |
| `spec/` | this repository | [SDK specification](spec/README.md) every Metriquee SDK follows, with shared test fixtures | Apache-2.0 |
| `DESIGN.md` | this repository | [Design system](DESIGN.md) of the dashboard and the new site | Apache-2.0 |

## Clone

Clone with every submodule:

```bash
git clone --recursive https://github.com/metriquee/metriquee.git
```

Already cloned without `--recursive`:

```bash
git submodule update --init --recursive
```

Each submodule is pinned to a commit of its repository's `main`. To move all of them to the latest
`main`, and record that here:

```bash
git submodule update --remote
git add Packages Samples SelfHosted Site
git commit -m "Submodules: latest main"
```

Work on a component in its own repository (or inside its submodule folder, on a branch of that
repository); pull requests go to that repository, not to this one.

The samples and the end-to-end tests build the SDKs from source and expect the repositories next to each
other under their own names (`metriquee-node`, `metriquee-sample-node`…). To run them, clone those
repositories into one folder.

## Where to start

- Install and run Metriquee: [SelfHosted README](https://github.com/metriquee/metriquee-self-hosted#readme)
  and the [Production guide](https://github.com/metriquee/metriquee-self-hosted/blob/main/instructions/05-deployment.md).
- Instrument an ASP.NET Core app: [SDK README](https://github.com/metriquee/metriquee-netcore#readme).
- Instrument a Node.js app: [Node.js SDK README](https://github.com/metriquee/metriquee-node#readme).
- Try it end to end: the [.NET sample](https://github.com/metriquee/metriquee-sample#readme) or the
  [Node.js sample](https://github.com/metriquee/metriquee-sample-node#readme).

## License

The files of this repository are licensed under [Apache-2.0](LICENSE). Each submodule has its own license,
see its repository.
