# Quantum Coin Flip

A beginner-friendly quantum computing project: a coin flip powered by **one qubit**.

I put a qubit into superposition, measure it to get Heads or Tails, then test whether
it is statistically fair, build a game around it, make it biased on purpose, and compare
it with a classical coin and with a noisy "hardware-like" coin.

Built with **Python** and **Qiskit**. Runs on any basic laptop (it only ever uses 1 qubit)
or for free in Google Colab.

---

## What this project covers

| Stage | File | What it does |
|---|---|---|
| 1 | `stage1_basic_flip.py` | The basic flip: Hadamard gate + measurement, plus a circuit diagram |
| 2 | `stage2_fairness_test.py` | Histogram, law of large numbers (error shrinks as 1/sqrt(N)), chi-square fairness test |
| 3 | `stage3_game.py` | A playable Heads/Tails game with score keeping |
| 4 | `stage4_biased_coin.py` | An unfair coin using an Ry rotation, and a sweep from 0% to 100% bias |
| 5 | `stage5_quantum_vs_classical.py` | Quantum vs Python `random` vs noisy-hardware coin, same fairness test on each |
| 6 | `stage6_ibm_hardware.py` | *(Optional)* Run the coin on a real IBM quantum computer |

## Concepts

- **Qubit**: the quantum version of a bit, `|psi> = a|0> + b|1>` with `|a|^2 + |b|^2 = 1`
- **Superposition**: the Hadamard gate turns `|0>` into `(|0> + |1>) / sqrt(2)`
- **Measurement (Born rule)**: gives `0` with probability `|a|^2` and `1` with probability `|b|^2`
- **Rotation gate Ry(theta)**: `Ry(theta)|0> = cos(theta/2)|0> + sin(theta/2)|1>`, so
  `P(Tails) = sin^2(theta/2)`. To get a chosen `P(Heads) = p`, use `theta = 2 * arcsin(sqrt(1 - p))`
- **Law of large numbers**: with `N` flips the typical error in the measured fraction is about `1/sqrt(N)`
- **Chi-square test**: checks whether observed counts match the expected ones (`p > 0.05` means no evidence of unfairness)

In this project, measuring `|0>` means **Heads** and `|1>` means **Tails**.

---

## Project structure

```
quantum-coin-flip/
├── quantum_coin/
│   ├── __init__.py
│   ├── core.py                    # all the Qiskit code (circuits, running, noise model)
│   └── utils.py                   # chi-square test and plot saving
├── stage1_basic_flip.py
├── stage2_fairness_test.py
├── stage3_game.py
├── stage4_biased_coin.py
├── stage5_quantum_vs_classical.py
├── stage6_ibm_hardware.py         # optional, needs an IBM account
├── tests/test_core.py             # unit tests
├── docs/REPORT_TEMPLATE.md        # fill-in report for college submission
├── results/                       # plots and CSVs are saved here
├── requirements.txt
├── requirements-ibm.txt           # only for stage 6
├── pytest.ini
├── LICENSE
└── README.md
```

---

## Setup

**Requires Python 3.9 or newer.**

```bash
git clone https://github.com/<your-username>/quantum-coin-flip.git
cd quantum-coin-flip

# Recommended: use a virtual environment
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

pip install -r requirements.txt
```

### No installation? Use Google Colab

Open a new notebook at [colab.research.google.com](https://colab.research.google.com) and run:

```python
!git clone https://github.com/<your-username>/quantum-coin-flip.git
%cd quantum-coin-flip
!pip install -q -r requirements.txt
!python stage1_basic_flip.py
```

To view the saved plots in Colab:

```python
from IPython.display import Image
Image("results/stage2_convergence.png")
```

---

## How to run

All commands are run from the project folder. Plots are saved to `results/`
(add `--show` to also pop up the plot windows).

```bash
python stage1_basic_flip.py
python stage2_fairness_test.py               # add --seed 42 for repeatable results
python stage3_game.py                        # play! use --rounds 5 or --auto
python stage4_biased_coin.py --p-heads 0.7   # try 0.9, 0.2, ...
python stage5_quantum_vs_classical.py
```

Example output from stage 2 (your numbers will differ slightly each run):

```
[A] 1000 flips
  Heads = 497, Tails = 503
  Chi-square = 0.036, p-value = 0.850  -> consistent with expected probability

[B] Error vs number of flips (20 trials each)
     flips | mean |%Heads - 50| |   theory
        10 |             12.500 |   12.616
       100 |              4.050 |    3.989
      1000 |              1.230 |    1.262
     10000 |              0.434 |    0.399
    100000 |              0.122 |    0.126
```

### Run the tests

```bash
pip install pytest
python -m pytest
```

---

## Results

After running the stages, commit the `results/` folder so these images show up here.

| | |
|---|---|
| ![Circuit](results/stage1_circuit.png) | ![Histogram](results/stage2_histogram.png) |
| *The one-qubit circuit* | *1000 flips* |
| ![Convergence](results/stage2_convergence.png) | ![Bias sweep](results/stage4_bias_sweep.png) |
| *Error shrinks like 1/sqrt(N)* | *Controlling probability with Ry* |

![Comparison](results/stage5_comparison.png)

### Key findings

> Fill these in with **your own** numbers after running the code.

- With 1000 flips the split was ______ Heads / ______ Tails (chi-square p = ______).
- The measured error followed the `1/sqrt(N)` theory line: yes / no because ______.
- The Ry-rotation coin matched its target probability to within ______ percentage points.
- The noisy-simulator coin was / was not flagged as unfair by the chi-square test because ______.

---

## Simulator vs real quantum hardware

An important point that is easy to miss:

- **The Aer simulator is a classical program.** It produces its "quantum" randomness with a
  pseudo-random number generator, just like Python's `random` module. So in stages 1 to 5,
  the quantum coin is *not* physically random. It models what a real qubit would do.
- **A measurement on real quantum hardware is genuinely random**, but real devices are noisy.
  Typical errors (such as reading `|1>` as `0`) push the result slightly away from 50/50.
  Stage 5 imitates this with a **readout-error noise model**. The error rates there
  (3% and 5%) are illustrative values I chose, not measurements of a specific device.
- Stage 6 runs the same circuit on a real IBM device so you can see the difference yourself.

## Optional: run on real IBM hardware (stage 6)

1. `pip install -r requirements-ibm.txt`
2. Create a free account at [quantum.cloud.ibm.com](https://quantum.cloud.ibm.com) and save your
   API key using IBM's current instructions.
3. `python stage6_ibm_hardware.py`

**Never commit your API key to GitHub.** (`.gitignore` already excludes common token files.)
IBM changes its cloud service and Python package from time to time; if something fails, check
the [current docs](https://quantum.cloud.ibm.com/docs).

---

## Ideas to extend this project

- Flip 2 or 3 qubits to make a 4-sided or 8-sided quantum dice
- Turn the coin into a Quantum Random Number Generator and test it with the NIST randomness suite
- Add a Tkinter or web interface for the game
- Show the qubit's state on a Bloch sphere (`qiskit.visualization.plot_bloch_multivector`)
- Compare several real IBM devices and plot their bias

## References

- Qiskit documentation: <https://docs.quantum.ibm.com>
- Nielsen and Chuang, *Quantum Computation and Quantum Information*
- Andy Matuschak and Michael Nielsen, *Quantum Computing for the Very Curious*

## License

MIT. See [LICENSE](LICENSE). Replace `Your Name` in the license file with your own name.

---

## Web app (free, no install)

`app/index.html` is the whole project as a single page: toss 1 to 3 qubits, change the bias and
phase, and watch a **vertical bar graph** of tosses per outcome (each labelled with its complex
amplitude in polar form r∠φ), a **polar plot** of the state on the complex plane, and a live
chi-square test. It uses no libraries and no server.

- **Use it:** double-click `app/index.html`.
- **Host it free:** push the repo to GitHub, then Settings → Pages → deploy from branch `main`,
  folder `/ (root)`. Your app will be at `https://<your-username>.github.io/quantum-coin-flip/app/`.

The app is a simulation (Born-rule sampling with the browser's random generator).
