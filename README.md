# Factory Sim SAP ECC

**Part 1 of 2: the simulator.** Part 2 is its Fuuz package, listed separately.

An SAP ECC 6.0 system the way an integration meets it: production orders, stock, confirmations and goods movements behind the real BAPI and RFC function module interfaces, over classic RFC and RFC over SOAP.

This is the **SAP ECC 6.0** simulator (`sap-ecc`) of the [Factory Simulation Suite](https://github.com/Fuuz-Deployment/factory-simulation-suite). It runs in Docker on
your own computer, speaks its native protocol on ports 7121, 8121, 3321, and has its page at http://localhost:7121.
Nothing is installed into Fuuz from here.

## How the parts fit

| | What it is | Where it runs | Marketplace listing |
|---|---|---|---|
| Part 1 | This simulator | Docker on your computer | [Factory Sim SAP ECC](https://marketplace.fuuz.com/apps/factory-sim-sap-ecc) |
| Part 2 | Its Fuuz package | Your Fuuz tenant | Factory Sim SAP ECC Package (listed separately) |
| Suite | Installer, launch panel and the shared device gateway (`sims-gateway`) | Your computer | [Factory Simulation Suite](https://marketplace.fuuz.com/apps/factory-simulation-suite) |

The suite's installer and launch panel install only the version Fuuz approved on this simulator's listing: the
release has to come from the approved commit, and its Docker image is pinned by digest.

## Install the simulator

- **Windows:** download [Install-SAPECC.cmd](https://github.com/Fuuz-Deployment/factory-simulation-suite/releases/latest/download/Install-SAPECC.cmd) and double-click it, or in PowerShell
  `& ([scriptblock]::Create((irm https://github.com/Fuuz-Deployment/factory-simulation-suite/releases/latest/download/install.ps1))) -Sim sap-ecc`.
- **macOS or Linux:** `curl -fsSL https://github.com/Fuuz-Deployment/factory-simulation-suite/releases/latest/download/install.sh | bash -s -- sap-ecc`

The installer installs Docker if you don't have it (it asks first), starts the simulator and the shared device
gateway, and opens the launch panel at http://localhost:7990. Open **SAP ECC** there, or go to http://localhost:7121.

## Connect it to Fuuz (Part 2)

1. Pair the gateway once: open http://localhost:5990, sign in with your Fuuz email, password and domain, pick your
   tenant, keep the suggested gateway user email and click **Create/Log in user**. It pairs as `sims-gateway`.
2. Install **Factory Sim SAP ECC Package** into the same tenant from the Fuuz Marketplace.

For development, demos and training, not for production use.

## The simulator's source

This repo is also the simulator itself: the source, tests and image build. See [SIMULATOR.md](SIMULATOR.md) for the
device, its protocol and how to run it. A `vX.Y.Z` tag (matching `package.json`) runs the tests, pushes
`ghcr.io/fuuz-deployment/plant-sim-sap-ecc:X.Y.Z` and publishes the release that the Factory Simulation
Suite installs once Fuuz approves the version on the marketplace. It is built on the
[Factory Simulation Suite SDK](https://github.com/Fuuz-Deployment/factory-sim-sdk).
