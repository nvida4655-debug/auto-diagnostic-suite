# Auto Diagnostic Suite

Car diagnostics in the browser. Plug in an OBD-II adapter and read trouble codes, watch live data, run guided checks and part tests, and keep a garage of your cars.

A hosted version with free and paid plans is run by William Dahl. This repository holds the open source code behind it.

## Safety rules

- Every command that changes something in a car goes through a safety gate: a checked list per make, model and year, the right conditions (engine state, battery level) and a backup first.
- This project never adds reflashing, odometer or VIN changes, or anything that defeats emissions or safety systems.

Contributions that break these rules will not be accepted.

## Built with

- TanStack Start (React, TypeScript, Tailwind CSS)
- Convex for the backend and database
- Vitest for tests
- Built on [Hercules](https://hercules.app)

The hosted app uses Hercules services for sign-in, payments and hosting. A copy run elsewhere needs its own replacements for those.

## License

The code is licensed under the [Apache License 2.0](LICENSE).

Bundled data files keep their original licenses (CC0, MIT and CC BY-SA 4.0). See [NOTICE](NOTICE) for details.

Car makers' names are trademarks of their owners. This project is not affiliated with any car maker.
