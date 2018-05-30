# Getting Neon2

Get the latest version of Neon2 by cloning the repository.
```
git clone https://github.com/DDMAL/Neon2
```
The `master` branch has all stable updates while `develop` is the latest and (hopefully) greatest!

## Requirements

[Yarn](https://yarnpkg.com) is used to handle dependencies for Neon2. Follow the [installation instructions](https://yarnpkg.com/en/docs/install) for your system and then simply run
```
yarn install
```
to get all the dependencies for Neon2.

## Running Neon2

By default Neon2 runs on port `9000`. To change this simply edit `server.js`. To run Neon2, run
```
yarn start
```
and then access Neon2 at [`http://localhost:9000`](http://localhost:9000) or the port number set in `server.js`.
