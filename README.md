<img src="assets/cipherq.svg" width="100%" alt="CipherQ Policy Lab — Quantum computing for access policy auditing · Qollab × IonQ Global Quantum Hackathon 2026">

<img height="32" alt="Python" src="assets/python.svg"> <img height="32" alt="Qiskit" src="assets/qiskit.svg"> <img height="32" alt="NumPy" src="assets/numpy.svg"> <img height="32" alt="unittest" src="assets/unittest.svg"> <a href="https://github.com/AdrianRPG/cipherq-policy-lab/actions/workflows/tests.yml"><img height="26" alt="Tests" src="https://github.com/AdrianRPG/cipherq-policy-lab/actions/workflows/tests.yml/badge.svg?branch=main"></a>

**Team CipherQ** · Florida International University · Student Track

**Can a contractor meet all the access criteria and still violate a security requirement?**

CipherQ turns synthetic access policies into quantum circuits and checks the results against an exact classical reference.

[Open on Qollab ↗](https://qollab.xyz/u/bmino/cipherq-policy-lab-2) &nbsp; · &nbsp; [Architecture](#system-architecture) &nbsp; · &nbsp; [Run locally](#run-locally) &nbsp; · &nbsp; [Results](#experimental-results) &nbsp; · &nbsp; [Tests](#testing-and-validation) &nbsp; · &nbsp; [Team](#team)

---

## Project Overview

In the original example, a contractor manages a project, uses a managed device, and completes multifactor authentication. The access rule checks all three conditions and grants access. A separate requirement prohibits contractors from reading the documents. The missing check is contractor status.

CipherQ lets students compare the original policy with a corrected version that explicitly excludes contractors. With four yes-or-no attributes, there are just **16 possible assignments**. Students can check all of them and see exactly what a simulator found or missed.

**Hackathon submission** · Qollab × IonQ Global Quantum Hackathon 2026 · October 9–11, 2026<br>
**Theme** · Quantum Unlocked · **University node** · Florida International University, Miami, FL

## Try the Lab

1. Open [CipherQ on Qollab](https://qollab.xyz/u/bmino/cipherq-policy-lab-2) and select **Code → Run Project → Run**.
2. Choose the built-in simulator. Set **Scenario Choice** to `0`, **Iterations** to `3`, and **Shots** to `512`.
3. Find `1111` in the console report. In order, the four bits represent contractor status, project responsibility, a managed device, and multifactor authentication.
4. Change **Scenario Choice** to `1` and run again. Compare the measured results with the exact classical verdict.

The console uses the attribute order `C, R, D, M`. Qollab’s probability panel may display raw qubit order and auxiliary bits. See the [project guide](docs/QOLLAB_PROJECT.md) for help reading the output.

<details>
<summary><strong>Explore all five synthetic scenarios</strong></summary>

| Choice | Scenario | What to examine |
| ---: | --- | --- |
| 0 | Original policy | One assignment satisfies both the access rule and the prohibition. |
| 1 | Corrected policy | The new rule excludes contractors. |
| 2 | Asymmetric policy | A negative device condition makes bit-order mistakes easier to spot. |
| 3 | Multiple solutions | Two assignments violate the requirement. |
| 4 | Overlapping OR | An assignment can satisfy more than one clause. |

All five scenarios have local test coverage. The saved Qollab application reports cover scenarios 0–2.

</details>

## System Architecture

The same synthetic policy feeds two independent computations. The classical evaluator checks every assignment. The quantum compiler builds its oracle from the policy rules without receiving the classical solution list.

```mermaid
flowchart TD
    A["Select a scenario · main.py"] --> B["Validate policy inputs"]
    B --> C["Enumerate assignments · classical.py"]
    B --> D["Build oracle and Grover circuit · quantum.py"]
    D --> E["Run simulator · execution.py"]
    E --> F["Decode measurements"]
    F --> G["Verify candidates and report results · application.py"]
    C --> G
```

[Interface specification](docs/INTERFACE.md) · [Integration report](docs/INTEGRATION.md) · [Compatibility checks](docs/QOLLAB_COMPATIBILITY.md)

## Experimental Results

In the original scenario, exactly **one of 16** assignments violates the requirement. The built-in simulator returned that assignment in **487 of 512** measurements. The Aria 1 noise model returned it in **116 of 512**.

Each linked result below comes from one saved Qollab run with **512 shots and three Grover iterations**. The percentages measure how often a sampled assignment passed classical verification as a violation. Repeated observations of the same assignment count separately.

| Scenario | Exact violations | Built-in simulator | IonQ Aria 1 noise model |
| --- | ---: | ---: | ---: |
| Original | 1 of 16 | [487/512 · 95.12%](docs/experiments/integration-builtin-original.json) | [116/512 · 22.66%](docs/experiments/integration-ionq-original.json) |
| Corrected | 0 of 16 | [0/512 · 0%](docs/experiments/integration-builtin-corrected.json) | [0/512 · 0%](docs/experiments/integration-ionq-corrected.json) |
| Asymmetric | 1 of 16 | [496/512 · 96.88%](docs/experiments/integration-builtin-asymmetric-reload.json) | [130/512 · 25.39%](docs/experiments/integration-ionq-asymmetric.json) |

**What establishes the corrected result?** Neither simulator observed a violation. The stronger conclusion comes from checking every assignment in the model. Sampling alone could have missed a violation.

### Scientific Limitations

- The experiments used simulators. They provide no evidence of a practical quantum speedup or performance on physical hardware.
- The team chose three iterations using the known one-solution example. Other scenarios can have different optimal settings.
- The saved runs illustrate variation between simulation settings. They do not isolate the effects of individual noise sources or establish repeatability across devices.
- The conclusions apply only to these small synthetic policies. CipherQ is an educational prototype.

## Run Locally

From the repository root, use Python 3.10 to match the test workflow. If you already have a configured `.venv`, skip environment creation and installation.

### Windows PowerShell

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install qiskit==2.5.2 numpy==2.2.6
.\.venv\Scripts\python.exe main.py --scenario 0 --iterations 3 --shots 512
```

### macOS and Linux

```bash
python3 -m venv .venv
.venv/bin/python -m pip install qiskit==2.5.2 numpy==2.2.6
.venv/bin/python main.py --scenario 0 --iterations 3 --shots 512
```

The local command runs Qiskit’s `BasicSimulator` and writes `policy_lab_result.json` in the working directory. Save a copy before running another experiment if you want to keep both outputs. Local runs do not submit IonQ jobs.

<details>
<summary><strong>Inspect the exact classical reference in Python</strong></summary>

```python
from policy_lab.classical import enumerate_violations
from policy_lab.fixtures import get_scenario

for name in ("contractor_access", "contractor_access_corrected"):
    print(name, enumerate_violations(get_scenario(name)))
```

</details>

## Testing and Validation

The local suite contains **23 tests** across three modules. The [Tests badge](https://github.com/AdrianRPG/cipherq-policy-lab/actions/workflows/tests.yml) tracks the workflow on `main`.

| Suite | Coverage |
| --- | --- |
| [Classical](tests/test_classical.py) | Input validation, truth tables, bit ordering, and explanations |
| [Quantum](tests/test_quantum.py) | Oracle phases, auxiliary qubits, and Grover amplitudes |
| [Integration](tests/test_integration.py) | End-to-end scenarios, result decoding, and execution errors |

**Windows PowerShell**

```powershell
.\.venv\Scripts\python.exe -m unittest discover -s tests -v
```

**macOS and Linux**

```bash
.venv/bin/python -m unittest discover -s tests -v
```

The [GitHub Actions workflow](.github/workflows/tests.yml) runs the suite on pushes to `main`, pull requests targeting `main`, and manual dispatches. These checks run locally on the CI runner and do not repeat the hosted Qollab experiments.

## Team

| Contributor | Responsibilities |
| --- | --- |
| **Adrian Pérez Galindo** · Team Captain | Led team coordination, implemented the quantum oracle and Grover circuit, and interpreted the security implications of the results. |
| **Boris Steeven Mino** | Integrated the application with Qollab, ran experiments, and prepared the presentation and publication package. |
| **Piero Espinoza** | Implemented the classical evaluator, validated scenarios, and contributed to experiments and analysis. |

## Repository Guide

<details>
<summary><strong>Source files, experiments, and documentation</strong></summary>

| Path | Purpose |
| --- | --- |
| [main.py](main.py) | Entry point for local and hosted runs |
| [policy_lab/fixtures.py](policy_lab/fixtures.py) | Synthetic scenario definitions |
| [policy_lab/classical.py](policy_lab/classical.py) | Input checks, exact evaluation, and explanations |
| [policy_lab/quantum.py](policy_lab/quantum.py) | Quantum circuits |
| [policy_lab/execution.py](policy_lab/execution.py) | Simulator execution |
| [policy_lab/application.py](policy_lab/application.py) | Application orchestration and reporting |
| [qollab_probe/](qollab_probe/) | Original compatibility probe |
| [docs/experiments/](docs/experiments/) | Saved reports and screenshots |
| [tests/](tests/) | Automated tests |

**Planning and collaboration** · [Original project context](context.md) · [Team workflows](workflows.md) · [Contributor and AI working agreement](AGENTS.md)

**Technical references** · [Interface](docs/INTERFACE.md) · [Integration](docs/INTEGRATION.md) · [Qollab setup](docs/QOLLAB_PROJECT.md) · [Compatibility](docs/QOLLAB_COMPATIBILITY.md)

</details>

## Contributing

Use a feature branch and open a focused pull request. Describe the change, the tests you ran, and any remaining limitations. Update the interface documentation when shared contracts change and request one teammate review before merging.

## License and Attribution

Project code and documentation are released under the [MIT License](LICENSE). See [sources and AI assistance](docs/SOURCES.md) and [icon credits](CREDITS.md) for attribution.

This effort is supported by Qollab & IonQ.
