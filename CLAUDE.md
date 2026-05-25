# CNC Development Environment

## Project Overview

Local development environment for gsender CNC control software with FluidNC simulator.

### What is this project?

- **Purpose**: Develop and test new features for gsender before deploying to production CNC
- **Context**: Production runs on a separate Linux PC with physical CNC hardware
- **Deployment**: Manual deployment to production PC (no direct access from this Mac)

### Components

- **gsender**: Web-based GCode sender for CNC machines (Sienci Labs)
  - Repository: https://github.com/Sienci-Labs/gsender
  - Supports grbl and grblHAL firmware
  - FluidNC is grbl-compatible
- **FluidNC**: CNC controller firmware (normally runs on ESP32)
  - Repository: https://github.com/bdring/FluidNC
  - Simulated in development environment

### Architecture

**Production**:
```
Linux PC running gsender → USB serial → CNC Machine (ESP32 with FluidNC)
```

**Development (this setup)**:
```
Mac → Docker Compose → gsender container (web UI)
                     ↓ (TCP/IP network)
                     → fluidnc-sim container (grbl protocol simulator)
```

## Current Development Focus

**Active Feature: Stock Probing for gsender**

Stock probing allows the CNC to automatically probe a workpiece to determine its dimensions and set work coordinates. This feature is being developed as an addition to gsender's existing tooling/probing workflow.

### Development Rules

- **Minimally invasive changes**: gsender modifications must not alter any existing functionality. Stock probing is added on top of — never in place of — existing features.
- **Testing via `tests/` folder**: All verification and validation must use the test routines in the `tests/` directory. Do not test features manually without a corresponding automated test.
- **Keep supporting components in sync**: `fluidnc-sim`, `simulator-ui`, and `tests/` must always be updated to support the current state of the stock probing feature. If gsender gains new probing commands, the simulator must handle them and tests must cover them.
- **Playwright files go in `fluidnc-simulator/tests/` or `/tmp`**: Playwright CLI sessions, screenshots, traces, and any temp files must be stored within `fluidnc-simulator/tests/` (test-results, playwright-report) or in `/tmp`. Never store Playwright artifacts inside `gsender/`.

## Repository Structure

Three separate repositories, composed here via Docker Compose:

```
/workspace/                        # This repo — dev environment orchestration
├── CLAUDE.md                      # This file
├── README.md                      # Quick start guide
└── docker-compose.yml             # Container orchestration

/workspace/gsender/                # Upstream gsender repo (Sienci Labs)
├── AGENTS.md                      # Detailed gsender architecture
├── Dockerfile                     # Production build (not used in dev)
└── Dockerfile.dev                 # Development build (created by us)

/workspace/fluidnc-simulator/      # Our repo — all simulator & testing tooling
├── sim/                           # FluidNC grbl protocol simulator
│   ├── Dockerfile
│   └── simulator.py
├── ui/                            # Simulator monitoring/control UI (Nuxt/Vue)
│   ├── Dockerfile
│   └── ...
└── tests/                         # Automated Playwright test suites
    ├── specs/                     # Test specs for stock probing feature
    ├── helpers/
    └── playwright.config.ts
```

Playwright temp files (screenshots, traces, test-results) stay inside `fluidnc-simulator/tests/` or `/tmp`. Never store them inside `gsender/`.

## Getting Started

### Prerequisites

- Docker Desktop for Mac
- Basic understanding of CNC/GCode concepts

### Start Development Environment

```bash
cd /Users/andreas/Projects/cnc
docker-compose up
```

This starts:
1. **gsender** - Web UI at http://localhost:8000
2. **fluidnc-sim** - Virtual CNC controller at fluidnc-sim:23

### Connect gsender to Simulator

1. Open http://localhost:8000 in your browser
2. Click "Connect" in gsender UI
3. Select "Network/Ethernet" connection
4. Enter:
   - **Host/IP**: `172.18.0.2` (or check current IP with: `docker inspect fluidnc-simulator -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}'`)
   - **Port**: `23`
5. Click Connect

**Note**: The container IP address is assigned by Docker and may change if containers are recreated. Use the docker inspect command above to find the current IP.

You should now see the simulated CNC controller connected!

## Development Workflow

### Making Changes to gsender

1. Edit files in `./gsender/src/` directory
2. Changes auto-reload (hot-reload enabled)
3. Test changes with the simulator
4. When ready, manually deploy to production PC

### Testing with Simulator

- Simulator responds to basic grbl commands
- Simulates fake positions (doesn't actually move)
- Good enough for UI/workflow testing
- Not suitable for motion planning validation

### Deploying to Production

1. Test thoroughly in development environment
2. Commit changes to local git branch
3. Copy changes to production Linux PC (manual process)
4. Test on actual hardware before production use

## Important Notes

### What NOT to do

- **Don't modify gsender upstream files directly** - Fork or patch carefully
- **Don't break existing gsender features** - Stock probing is additive only
- **Don't commit node_modules** - Always in .gitignore
- **Don't test dangerous operations** on production hardware first
- **Don't store Playwright files in gsender/** - Use `fluidnc-simulator/tests/` or `/tmp` instead

### Package Management

- gsender uses **yarn** (not npm)
- Run `yarn install` in gsender directory if dependencies change
- See `gsender/AGENTS.md` for all yarn commands

### Simulation Limitations

- Simulator is MINIMAL - only basic command responses
- No accurate motion planning/timing
- No physical safety checks
- Always test on real hardware before production

## Troubleshooting

### Container won't start

```bash
docker-compose down
docker-compose build --no-cache
docker-compose up
```

### Can't connect to simulator

- Check containers are running: `docker-compose ps`
- Check logs: `docker-compose logs fluidnc-simulator`
- Verify network: `docker network inspect cnc_cnc-network`

### Changes not reflecting

- Check volume mounts: `docker-compose config`
- Restart containers: `docker-compose restart gsender`
- Clear browser cache

### Port already in use

If port 8000 or 23 is already in use:

```bash
# Find process using port
lsof -i :8000
lsof -i :23

# Kill the process or change ports in docker-compose.yml
```

## References

- [gsender Documentation](https://sienci.com/gsender-documentation/)
- [gsender GitHub](https://github.com/Sienci-Labs/gsender)
- [FluidNC GitHub](https://github.com/bdring/FluidNC)
- [grbl Protocol](https://github.com/gnea/grbl/wiki)
