# simlab

A test bench for 3D models, written in [Blood](https://github.com/anomalyco/blood). Give it a
shape and it reports:

- **Radar reflection**: how strongly the shape sends a radar signal back (its radar cross
  section), from every direction round it.
- **Air resistance**: lift and drag at supersonic and hypersonic speed.
- **Speed and fuel**: the thrust a steady cruise needs, the fuel it burns, how long the fuel
  lasts and how far that takes it, at each speed from Mach 3 to 10.

It is a simulation, not a game: it runs once and writes a report page you open in a browser.

**Read every result as a rough estimate.** The methods are the simplified ones from textbooks.
The radar part reproduces the textbook answers for simple shapes, but nothing here has been
checked against measurements of a real aircraft. Have someone qualified check any design before
it is used for anything real.

## Run it

Install Blood 0.0.28 (it needs Clang 16 or later), then from this folder:

```bash
blood build --release
```

```bash
./simlab --shape sphere --size 2 --out reports/sphere.html
```

```bash
./simlab --stl models/research-plane.stl --nose neg-y --mass 13084 --capture 1.68 --out reports/research-plane.html
```

The mass is the plane with its fuel aboard: 10,584 kg of structure and 2,500 kg of fuel. The plane takes about a minute on four cores. `./simlab --help` lists every option.

### Your own model

Export it as an STL file (text or binary) and pass it with `--stl`. Then say:

- `--units mm` or `--units m`: the units the file is in.
- `--nose x`, `neg-x`, `y` or `neg-y`: which way the nose points in the file. The file's +z is up.

The air and fuel tests need a closed solid whose facets face outward. An open sheet gets the
radar test only.

### Options that matter most

| Option | Meaning | Default |
|---|---|---|
| `--freq-ghz` | Radar frequency | 3 |
| `--elevation` | Radar height angle, degrees. 0 is level with the model, negative is below it | 0 |
| `--az-step` | Step between look directions, degrees | 2 |
| `--rays`, `--bounces` | Rays across the model, and reflections followed per ray | 300, 4 |
| `--mach`, `--altitude-km` | Cruise speed and height | 6, 27 |
| `--mass`, `--fuel` | Mass at the start of the cruise and fuel to burn, kg | 10000, 2500 |
| `--isp` | Engine specific impulse, seconds | 1000 |
| `--capture` | Area of the air stream the intake swallows, square metres | 1.5 |
| `--radar-only` | Skip the air and fuel tests | off |

## What is in this folder

| File | What it does |
|---|---|
| `mesh.blood`, `stl.blood` | Triangle meshes, built-in test shapes, STL reader |
| `trace.blood` | Ray casting with a bounding-volume tree |
| `cx.blood`, `rcs.blood` | Radar cross section: physical optics plus ray-traced reflections |
| `air.blood` | Standard atmosphere |
| `aero.blood` | Lift and drag by the local-inclination method |
| `flight.blood` | Cruise, fuel, range, and the radar range equation |
| `bench.blood`, `report.blood`, `main.blood` | The test runs, the report page, the command line |
| `*_tests.blood` | 44 tests; run them with `blood test` |
| `models/research-plane.stl` | The Mach 6 research plane concept, as drawn |
| `reports/` | Reports from the three runs above |
| `docs/engine-concept.html` | Explainer page for a concept Mach 6 engine, with a cutaway diagram |

## How it works

### Radar

The model is treated as bare metal, lit by a distant radar that also does the listening.

1. **Direct reflections** use physical optics. Every facet the radar can see re-radiates the wave
   that strikes it, and the contributions are added with their phase. The integral over each flat
   facet is exact (Gordon's formula), and facets hidden behind others are left out.
2. **Reflections between surfaces** use shooting and bouncing rays. A grid of rays follows mirror
   reflections from facet to facet, and each later strike re-radiates toward the radar. This is
   what makes inside corners bright.

The tests check it against closed-form answers:

| Shape | Textbook value | Tolerance in the tests |
|---|---|---|
| Flat plate, square-on | 4πA²/λ² | exact |
| Tilted flat plate | sinc pattern | exact |
| Sphere, large against the wavelength | πr² | 0.6 dB |
| Two-sided corner | 8πa²b²/λ² | 0.5 dB |
| Three-sided corner | 4πa⁴/(3λ²) | 0.7 dB |

Left out: waves bending round edges and tips, waves creeping round curved surfaces, polarisation,
and any coating or non-metal material. For a sharp, slender shape seen nose-on or tail-on, those
are the effects that matter most, so those figures are the least reliable. A long open duct needs
many more reflections than the few followed by default. Curved surfaces are made of flat facets,
which adds false glints at short wavelengths.

The detection ranges in the report come from the radar range equation with round textbook
numbers for an example radar in empty space. They are not those of any real radar.

### Air resistance

Each facet gets a pressure from its angle to the oncoming air alone: oblique-shock pressure at
shallow angles, modified Newtonian pressure at steep ones, a Prandtl-Meyer expansion on surfaces
facing away, and nothing where something upstream is in the way. Skin friction is a turbulent
flat-plate value corrected for compressibility. Surfaces deep inside a duct are left out.

The tests check the shock, expansion and pitot-pressure formulas against gas tables, the standard
atmosphere against its tables, and a sphere's drag coefficient (0.96 here, about 0.92 measured).

Left out: shock waves striking other parts, separated flow, hot-gas chemistry. It is valid from
about Mach 2 and best above Mach 3. Expect errors of tens of percent.

### Fuel

Thrust is the air the intake swallows, times the fuel-to-air ratio, times the specific impulse.
Fuel burn in cruise is drag divided by specific impulse. Range is the Breguet equation. Nothing
models the engine: its numbers are inputs you give, and the specific impulse is held fixed at
every speed, which flatters the fast end.

## Develop

```bash
blood test
```

```bash
blood check
```

```bash
blood lint
```
