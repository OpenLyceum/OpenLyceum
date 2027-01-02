# OpenLyceum

Thin **workspace bootstrapper** for the [OpenLyceum](https://github.com/OpenLyceum)
organization. This repo tracks the bootstrap files and workspace docs; it has **no
submodules**. Running the script clones the whole org — every simulation, the shared
infrastructure, and the shared tooling — side by side in one directory, which is
exactly the layout the Baton scripts expect.

Each member repo stays a fully independent git repo with its own remote, branches, issues, and
release cadence. There are no submodule pointers to bump: [`Baton/structure/repos.json`](https://github.com/OpenLyceum/Baton/blob/main/structure/repos.json)
is the single source of truth for what the org contains.

## Setup

```bash
git clone git@github.com:OpenLyceum/OpenLyceum.git
cd OpenLyceum
./bootstrap.sh
```

`bootstrap.sh` clones `Baton` (which carries the catalog) and then hands off to
[`Baton/scripts/clone-fleet.sh`](https://github.com/OpenLyceum/Baton/blob/main/scripts/clone-fleet.sh),
which clones every repo in the catalog as a sibling directory here. It is **re-runnable** —
repos already present are skipped:

```bash
./bootstrap.sh                 # clone whatever is missing
./bootstrap.sh --simulation    # just the simulations
./bootstrap.sh --update        # also fast-forward repos already cloned
./bootstrap.sh --dry-run       # show the plan, change nothing
./bootstrap.sh --https         # clone over HTTPS instead of SSH
```

A dry run uses the local Baton checkout and catalog without fetching updates, so it needs Baton
on disk: on a fresh workspace, run `./bootstrap.sh` once before using `--dry-run`.

The cloned repos are git-ignored here, so `git status` in this superproject stays clean no
matter what state the member repos are in.

## Layout

After `./bootstrap.sh`, the workspace holds the infrastructure and tooling repos plus the simulations:

| Repo | Type | Purpose |
|---|---|---|
| [`.github`](https://github.com/OpenLyceum/.github) | config | Org community-health defaults (license, contributing, code of conduct, security, issue/PR templates, org profile) **plus** shared AI-assistant guidance (`AGENTS.md`). GitHub requires these in the special `.github` repo. |
| [`Baton`](https://github.com/OpenLyceum/Baton) | tool | Org **orchestration**: reusable CI/CD workflows, the cross-repo automation scripts, Dependabot templates, the machine-readable repo catalog (`structure/repos.json`), fleet conventions (`CONVENTIONS.md`, `ACCESSIBILITY.md`), SceneryStack AI reference docs (`skills/`), and the GitHub Pages landing page. |
| [`Baseline`](https://github.com/OpenLyceum/Baseline) | tool | Immutable upstream **ground truth** for sims: pinned git clones (`scripts/fetch-baselines.sh`) and committed non-git snapshots (NAAP dumps, SPINS, etc.). |
| [`Almanach`](https://github.com/OpenLyceum/Almanach) | tool | File-based SceneryStack knowledge base (API guides, software patterns, styling, accessibility conventions) for humans and LLM agents, published at [openlyceum.github.io/Almanach](https://openlyceum.github.io/Almanach/). |
| [`Keystone`](https://github.com/OpenLyceum/Keystone) | tool | Shared building blocks for sims (time controls, disposal helpers, video-analysis components), published to npm as `@openlyceum/keystone`. |
| [`SceneryStackTemplate`](https://github.com/OpenLyceum/SceneryStackTemplate) | template | GitHub template + `npm run rename` / `scaffold-screens` — new sims via **Use this template** or `Baton/scripts/create-sim.sh`. |
| `ACPhasor`, `BackwardAcceleration`, `BasicCoordinatesAndSeasons`, `BellInequality`, `BiomechanicsArm`, `Brachistochrone`, `CalorimetryLab`, `CapacitorLab`, `CarnotHeatEngine`, `CartCollisions`, `CavendishExperiment`, `CirculationLab`, `ColliderLab`, `ComputedTomography`, `ContourExplorer`, `CrystalLattice`, `DataLab`, `DiffractionLab`, `DopplerEffect`, `DoubleIntegralBuilder`, `ElectricFieldMapper`, `ElectricFieldOfDreams`, `Electrochemistry`, `ElectronConfiguration`, `EntropyAndMicrostates`, `EquilibriumLab`, `ExoplanetsDatabase`, `ExtrasolarPlanets`, `FieldBoundary`, `FluidDynamics`, `FluidPressureAndFlow`, `FourierOptics`, `FranckHertz`, `GalaxyRotationCurves`, `GaussLaw`, `GravitationalLensing`, `GravitationalWaves`, `HabitabilityLab`, `HabitableZones`, `HallEffect`, `HeatTransfer`, `HRDiagram`, `InterferometryLab`, `IsingModel`, `LadyBug`, `LaserCooling`, `Lasers`, `LewisStructures`, `LightAndAtoms`, `LightPropagation`, `LimitExplorer`, `LinearTransformations`, `LockInAmplifier`, `LunarLander`, `MazeGame`, `MeanValueTheorem`, `MercuryElongations`, `MillikanOilDrop`, `MolScope`, `MotionMatch`, `MotionSensor`, `MotionsOfTheSun`, `MovingMan`, `NeutrinoOscillations`, `NonInertialReferenceFrames`, `NuclideChart`, `OpticalIllusions`, `OpticsLab`, `OrbitalManeuvers`, `OscillationsAndChaos`, `Oscilloscope`, `ParticleZoo`, `PeriodicTrends`, `PhotonInteractions`, `PIDController`, `PlanetaryConfigurations`, `PlateTectonics`, `Precession`, `QuantumAtom3D`, `QuantumPotential`, `QubitSketch`, `RadioactivityAndStatistics`, `RadioWaves`, `RelatedRates`, `RelativisticDynamics`, `RelativisticMagnetism`, `Resonance`, `RiemannSumBuilder`, `RocketEquation`, `RollingWithoutSlipping`, `RootFinding`, `RotatingSky`, `SamplingAndAliasing`, `SeismologyLab`, `SimplifiedMRI`, `SlopeFields`, `SolarSystemModels`, `SpecialRelativity`, `SpectroscopyLab`, `StandingWaves`, `StellarWobble`, `Stereochemistry`, `SternGerlach`, `TaylorSeries`, `TheRamp`, `ThinFilmInterference`, `TitrationLab`, `TrackLab`, `TransitHunter`, `TransmissionLines`, `Trilateration`, `VariableStarPhotometry`, `VernierScales`, `WaveComposer`, `WheatstoneBridge`, `Zenith` | simulation | Public `active` SceneryStack simulations (Pages + fleet-health). Draft/private catalog entries stay out of this list and out of hosted fleet jobs. |

> **`.github` vs `Baton`:** `.github` holds only what GitHub *must* serve from the special repo
> (community health + org-wide `AGENTS.md`). Everything operational — CI workflows, catalog,
> scripts, fleet conventions, SceneryStack AI skills, Pages — lives in `Baton`. Keep that split:
> don't add workflows to `.github` or community-health files to `Baton`.

`Baton/structure/repos.json` is the source of truth for what exists in the org. The bootstrapper,
the compliance audit, the Pages landing page, and every `Baton/scripts/*` tool read it. The
scripts default `FLEET_WORKSPACE` to this directory, so they find sibling repos with no
extra configuration.

## Common tasks

```bash
# List the simulation repos
Baton/scripts/parse-repos.sh names --simulation

# Bootstrap a new sim (optional: --shared-model, --onboard, --pr)
Baton/scripts/create-sim.sh --repo MyNewSim --name "My New Sim" --screens Intro,Lab --onboard

# Audit README + CI compliance for one sim
Baton/scripts/check-repo-compliance.sh DopplerEffect

# Preview a change across all sims (dry-run, opens nothing)
Baton/scripts/fleet-exec.sh --simulation -- npm pkg set dependencies.scenerystack=^3.1.0
```

### Pull or push all repos

Use [`Baton/scripts/fleet`](Baton/scripts/fleet) — any git command across every local catalog
checkout. See [`Baton/doc/fleet-git.md`](Baton/doc/fleet-git.md) for details.

```bash
# one-time: put `fleet` on your PATH
ln -sfn ~/OpenLyceum/Baton/scripts/fleet ~/.local/bin/fleet

fleet push
fleet pull --ff-only
fleet status -s
fleet --simulation log -1 --oneline
```

**Pull all (also clone anything missing from the catalog):**

```bash
./bootstrap.sh --update
# or: Baton/scripts/clone-fleet.sh --update
# simulations only: Baton/scripts/clone-fleet.sh --simulation --update
```

See [`Baton/README.md`](https://github.com/OpenLyceum/Baton/blob/main/README.md) for
orchestration and [`Baton/scripts/README.md`](https://github.com/OpenLyceum/Baton/blob/main/scripts/README.md)
for the full tooling reference.

## Working in a member repo

Each repo is an ordinary, independent git repo — `cd` in, branch, commit, and push as usual.
Nothing in this superproject needs updating afterward (that's the point of dropping submodules):

```bash
cd DopplerEffect
git switch -c my-change
# ...edit, commit, push...
```
