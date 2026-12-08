# Thunder UI

ThunderUI is the development and test UI that runs on top of Thunder. Thunder UI provides remote control over a Thunder enabled device for testing and debugging purposes.

## Prerequisites

You need Node.js 20.9.0 or newer and npm ([https://nodejs.org](https://nodejs.org)) installed to build Thunder UI. Node.js 22 or 24 LTS is recommended. Node.js is not required on the device serving the built UI.

## Setup

To get started run:

```
npm ci
```

## Build

To build a release version of Thunder UI please run:

```
npm run build
```

## Local

To run a local copy of Thunder UI (for dev purposes), first update the host in `.env.local` to point to the IP address of your local device.


Next run:
```
npm start
```

This will build a local version of Thunder UI (with sourcemaps) and open up a browser window pointing to this local version.

On top of that a watcher is initiated that will _rebuild_ Thunder UI every time a change is made in the `src` folder (note: manual browser refresh still required).
