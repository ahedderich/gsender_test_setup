# CNC Development Environment

Local development environment for [gsender](https://github.com/Sienci-Labs/gsender) with a FluidNC simulator. Currently focused on developing the **stock probing** feature for gsender.

## Repositories

| Directory | Repo | Purpose |
|---|---|---|
| `/workspace` | This repo | Docker Compose orchestration |
| `gsender/` | [Sienci-Labs/gsender](https://github.com/Sienci-Labs/gsender) | CNC control web app |
| `fluidnc-simulator/` | Our repo | Simulator, UI, and tests |

---

## Getting Started

### Prerequisites

- Docker Desktop
- Git (with submodules cloned)

### 1. Clone

```bash
git clone <this-repo>
cd <this-repo>
git clone https://github.com/Sienci-Labs/gsender gsender
git clone <fluidnc-simulator-repo> fluidnc-simulator
```

### 2. Start all services

```bash
docker-compose up
```

This starts three services:

| Service | URL | Description |
|---|---|---|
| gsender | http://localhost:8000 | CNC control web UI |
| fluidnc-simulator | localhost:23 | grbl protocol simulator |
| simulator-ui | http://localhost:3000 | Simulator monitor & control |

### 3. Connect gsender to the simulator

1. Open http://localhost:8000
2. Click **Connect** → choose **Network/Ethernet**
3. Enter host `localhost`, port `23`
4. Click **Connect**

---

## How to Develop

### gsender (stock probing feature)

Source files are volume-mounted — changes hot-reload automatically.

```bash
# Edit gsender source
code gsender/src/

# Watch logs
docker-compose logs -f gsender
```

**Rules:**
- Changes must be minimally invasive — existing features must not be affected.
- Stock probing is added on top of existing gsender functionality, never replacing it.

### fluidnc-simulator

The simulator must be kept in sync with whatever grbl commands the stock probing feature requires.

```bash
# Simulator source
fluidnc-simulator/sim/simulator.py

# Simulator UI (Nuxt/Vue)
fluidnc-simulator/ui/

# Rebuild simulator after changes
docker-compose build fluidnc-sim
docker-compose up -d fluidnc-sim
```

### Rebuilding containers

```bash
# Rebuild everything
docker-compose up --build

# Rebuild one service
docker-compose build gsender
docker-compose up -d gsender
```

---

## How to Test

Tests live in `fluidnc-simulator/tests/` and use Playwright.

### Run all tests

```bash
cd fluidnc-simulator/tests
npm install          # first time only
npx playwright test
```

### Run a specific spec

```bash
npx playwright test specs/stock-probing.spec.ts
```

### View test report

```bash
npx playwright show-report
```

### When to update tests

Any change to the stock probing feature in gsender must be accompanied by an update to the test suite and (if new grbl commands are involved) the simulator. The three components always move together:

```
gsender feature change  →  update fluidnc-simulator/sim/  →  update fluidnc-simulator/tests/
```

---

## Stopping / Resetting

```bash
# Stop all services
docker-compose down

# Full reset (remove volumes)
docker-compose down -v

# Rebuild from scratch
docker-compose build --no-cache
docker-compose up
```

---

## Troubleshooting

**Containers won't start**
```bash
docker-compose down
docker-compose build --no-cache
docker-compose up
```

**Can't connect to simulator**
```bash
docker-compose ps                          # check all services are up
docker-compose logs fluidnc-sim            # check for errors
```

**Changes not reflecting**
```bash
docker-compose restart gsender             # restart service
# then hard-reload browser (Cmd+Shift+R)
```

**Port conflict**
```bash
lsof -i :8000   # gsender
lsof -i :23     # simulator grbl port
lsof -i :3000   # simulator UI
lsof -i :8080   # simulator API
```

---

## More Detail

See [CLAUDE.md](./CLAUDE.md) for architecture, deployment workflow, and project context.
