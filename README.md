# From Wire to Flight: artifact for review

This repository is the anonymised artifact for the paper *From Wire to Flight: Certifying
UAV Mission Completion Against Detector-Evading Attacks*. It contains the schema, the ingestion adapters, the
detector harness, the certificate engine, every result file, and the scripts that turn those
files into the figures and tables of the paper.

It is anonymised for double-blind review. Author names, affiliations and the address of the
public data mirror have been removed and will be restored on acceptance.

| | |
|---|---|
| Language | Python 3.10 or newer; C++17 for the third-party detector replay |
| Dependencies for the offline check | `numpy`, `scipy`, `jsonschema`; a TeX Live 2022+ installation to build the paper |
| Offline check | about a minute on a laptop CPU, no download, no GPU |
| Licence | MIT (`LICENSE`); third-party code and data remain under their own licences |

## 1. Quick check (offline, about a minute)

Every figure and table in the paper is generated from the CSV files in `results/`. The quickest
useful check is to regenerate them and confirm that nothing changes.

```bash
python3 -m pip install numpy scipy jsonschema
python3 experiments/compose_certified.py     # theta -> Delta -> delta -> certified floor
python3 experiments/provenance_ledger.py     # provenance distribution of the corpus
python3 experiments/px4_sitl/analyse_campaign.py   # closed-loop PX4 SITL campaign, from the reduced flight series
python3 experiments/px4_sitl/analyse_sat.py                     # calibrate-then-validate campaign, from the reduced flight series
python3 experiments/make_paper_figures.py    # every figure and table block of the paper
git status --short results/                  # expected: no output
```

`make_paper_figures.py` rewrites `results/paper_figures/`, and the paper includes those blocks
directly (copied to `paper/figures/`). If the regenerated files differ from the committed ones,
`git status` will list them; an empty output means the paper and the data agree.

To build the paper:

```bash
cd paper && pdflatex main && bibtex main && pdflatex main && pdflatex main
```

## 2. Where each claim comes from

| Claim in the paper | Script | Result file |
|---|---|---|
| Undetected delay saturates at the contact-window slack: no undetected per-hop residual above 4.84 s over 15,392 hops (Lemma 1) | `experiments/sweep_full.py` | `results/hop_ledger.csv`, `results/missed_windows.csv` |
| Threshold-aware attacker: never flagged (1,248 runs); realises a median 73% of H·min(θ, s) at θ = 0.25 s (0.36 s of 0.50 s) and 99% once saturated; never exceeds the bound | `experiments/tuned_attacker.py` | `results/tuned_attacker_{perseed,summary}.csv` |
| Detector operating curve with a knee and a floor, three topologies, two delay regimes, 8 seeds × 4 policies | `experiments/sweep_full.py` | `results/theta_operating_curve{,_perseed}.csv` |
| Real-flight reference rate 1.625 m/s in hover (not the certified rate), the supremum over 674 post-onset samples; 6.1× spread between median and supremum | `experiments/gamma_campaign.py`, `experiments/gamma_stability.py` | `results/gamma_campaign_{samples,bins,model}.csv`, `results/gamma_stability.csv` |
| Per-flight calibration (benign, jamming, spoofing) | `experiments/whelan_delta_calibration.py` | `results/whelan_delta_calibration.csv` |
| Lipschitz constant L = 1.181 along visited trajectories (1.01 at random states) | `experiments/local_lipschitz.py` | `results/local_lipschitz.csv` |
| Certifiable detector window at the calibrated rate: edge θ*(m) = min{m/(γ_cl e^{LT} H), τ_lin/H}; window [0.178, 0.45] s at a 10 m corridor; cap at 0.9 s; tube 5.5 m at θ = 0.25 s | `experiments/compose_certified.py`, `experiments/make_paper_figures.py` | `results/certifiable_window_edge.csv`, `results/paper_figures/sat_numbers.tex` |
| Closed-loop calibration and held-out validation under the saturating delay attacker: calibrated rate γ_cl = 3.39 m/s over 36 flights; estimate-error bound and certified tube hold on all 97 analysed held-out flights (unseen seeds, airspeeds, route, thresholds) | `experiments/px4_sitl/run_campaign.py --set sat-calibration\|sat-validation`, `experiments/px4_sitl/analyse_sat.py` | `results/px4_sitl/px4_sat_{runs,summary}.csv`, `results/px4_sitl/px4_sat_headline.json`, `results/px4_sitl/px4_sat_excluded_runs.csv` |
| Wind-and-gust stress on the source stack (PX4, airframe A): frozen rate holds in 83/83 attacked flights, largest ratio 3.15 m/s; recalibrated in wind (3.01 m/s), 46/47 held-out flights inside the estimation bound | `experiments/px4_sitl/run_campaign.py --wind`, `experiments/px4_sitl/analyse_sat.py --suffix satW` | `results/px4_sitl/px4_satW_*` |
| Transfer to a second airframe (PX4, 2.5 kg): frozen rate holds in 136/136 attacked flights; own calibration 2.74 m/s | `experiments/px4_sitl/run_campaign.py --airframe b`, `experiments/px4_sitl/analyse_sat.py --suffix satB` | `results/px4_sitl/px4_satB_*` |
| Transfer to a second autopilot (ArduCopter 4.5.7): patched 136/136 inside both bounds; stock completes 21/84 attacked flights | `experiments/ardupilot_sitl/run_campaign_ap.py`, `experiments/px4_sitl/analyse_sat.py --suffix apP\|apS` | `results/px4_sitl/ardupilot_ap{P,S}_*` |
| First campaign (fixed-margin attacker): arrival-time fusion and a freshness check lose the route | `experiments/px4_sitl/run_campaign.py`, `experiments/px4_sitl/analyse_campaign.py` | `results/px4_sitl/px4_delay_{runs,summary,gamma}.csv`, `results/px4_sitl/px4_delay_headline.json` |
| `measured_same_platform` pairings from both campaigns (simulated) | `experiments/px4_sitl/analyse_campaign.py`, `experiments/px4_sitl/analyse_sat.py` | `results/px4_sitl/px4_{delay,sat}_{windows,pairings}.jsonl` |
| Rate that would push θ = 0.25 s out of the window: γ_req = 6.14 m/s at 10 m | `experiments/compose_certified.py` | `results/delta_mapping_sensitivity.csv` |
| Composed floor exceeds the autonomy-only floor at all 13 θ (Wilcoxon, Holm, 192 paired runs per point) | `experiments/compose_certified.py` | `results/composition_perseed.csv`, `results/stats_wilcoxon.csv` |
| Navigation anchor: MCR 0.938 at J/S = 20 dB over 93,600 flights | `experiments/ewbench_anchor.py` | `results/ewbench_mcr_anchor.csv`, `results/ewbench_margins.csv` |
| Sensitivity to the mission distribution | `experiments/mission_distribution.py` | `results/mission_distribution.csv` |
| Provenance of the corpus and of the pairings | `experiments/provenance_ledger.py` | `results/provenance_distribution.csv` |
| Ingest volumes per source; HCRL attack classes derived from the frames | `experiments/ingest_stats.py`, `experiments/hcrl_type_signatures.py` | `results/ingest_stats.csv`, `results/hcrl_type_signatures.csv` |
| Amplification constant of the tube (Gronwall) | `certificates/engine.py` | printed; the engine also implements complementary certificates (smoothing, MWU) that the paper no longer uses |

The schema is `schema/uavsec_schema.json` (JSON Schema 2020-12), with its rationale in
`docs/SCHEMA.md`. Each adapter in `ingest/` writes events and windows that
`python3 ingest/validate.py <events.jsonl> <windows.jsonl>` checks against it.

## 3. Re-running the detector harness (under a minute)

The detector is the third-party DATAMUt replay in `third_party/datamut/`, included unmodified.
The threshold sweep needs the threshold to be configurable, which we apply as a patch to a copy:

```bash
mkdir -p build && cp third_party/datamut/* build/ && cd build
patch -p0 < ../patches/datamut_epsilon.patch
g++ -O2 -std=c++17 datamut_paper_exact_demo.cc -o datamut_demo && cd ..
python3 experiments/sweep_full.py            # 3 topologies x 2 regimes x 13 thresholds x 8 seeds
python3 experiments/tuned_attacker.py        # threshold-aware attacker on the same grid
python3 experiments/compose_certified.py
python3 experiments/make_paper_figures.py
```

The replay is deterministic per seed, so the regenerated `results/hop_ledger.csv` and the files
derived from it should match the committed ones.

## 4. Full reproduction from the raw corpus

The scripts that read raw data (`gamma_campaign.py`, `whelan_delta_calibration.py`,
`ewbench_anchor.py`, `hcrl_type_signatures.py`, `local_lipschitz.py`, `mission_distribution.py`
and the adapters in `ingest/`) need the source datasets staged under `data/raw/`. The layout
each adapter expects is in `docs/data_staging_layout.md`, and `docs/KAGGLE_DATASET_DESCRIPTIONS.md`
describes the sources.

The aggregated mirror that `data/fetch_kaggle.py` downloads is withheld during review, because
its address identifies the authors. The five sources are public under their own licences and are
cited in the paper. Their outputs are committed in `results/`, so the offline check above does
not need them. `experiments/run_real_corpus.sh` runs the full pipeline and reports any stage
whose inputs are absent as skipped.

## 5. Scope and known limitations

These points are stated in the paper; they are repeated here so that the artifact is not read
as claiming more.

- **No `measured_same_platform` pairings from real hardware are released.** The UAV Attack Dataset observes a
  network or RF event and the resulting flight on one airframe, but its release has no
  machine-readable attack intervals. It is used only to calibrate γ. Every pairing built from the public sources is
  `physics_model` or `synthetic_alignment`; the closed-loop campaigns add simulated
  same-platform pairings. Each record carries its `pairing_basis` flag.
- **The certified rate is calibrated in simulation.** γ_cl is the largest interface ratio over
  36 closed-loop PX4 SITL flights of one airframe model. Applied unchanged, it also holds on
  the same stack in a 6 m/s wind with 2 m/s gusts (83 of 83 attacked flights), on a
  second airframe (136 of 136 attacked flights) and on ArduCopter 4.5.7 with a three-change
  patch that fuses each report at its generation time (136 of 136). Stock ArduCopter does not
  meet that condition: 63 of its 84 attacked flights end in a failsafe landing and the estimate
  bound holds in 3. All of these flights are simulated. Closed-loop flights do not repeat exactly; a second execution of every campaign on another host (`results/px4_sitl/replication_server/`) keeps all 484 attacked flights inside the tube and 483 inside the estimate bound (one flight on the second airframe reaches 3.81 m/s). Pooled over both executions, 936 attacked flights took no part in choosing the rate: the tube holds in all and the estimate bound in all but one, i.e. in at least 99.7% and 99.5% of such flights at 95% confidence (`results/px4_sitl/pooled_coverage.json`). The real hover flights give a lower rate (1.625 m/s) that
  the closed-loop campaign refutes as a bound; it is reported as a reference only.
- **The linear rate model is calibrated for residual budgets up to 1.8 s** (θ ≤ 0.9 s with two
  malicious hops). Nothing is certified above that.
- **Two attackers are evaluated.** The campaign attacker draws per-hop delays from U[1, 7] s
  or U[1, 10] s whatever θ is, so at θ = 0.25 s every malicious delay is flagged and its
  undetected delay is zero. The threshold-aware attacker (`tuned_attacker.py`) adds the largest
  delay that keeps each hop below θ and realises 0.36 s (median) of the 0.50 s budget. The
  certificate uses the worst-case budget Δ(0.25) ≤ 0.50 s, not either measured value.
- **The paper uses one certificate.** `certificates/engine.py` also implements randomised
  smoothing, a PAC-Bayes bound and an MWU regret bound; the paper no longer relies on them.
- **The Lipschitz constant comes from a reference model** trained on a synthetic corpus. It is
  a model of the receiver-side monitor, not of the airframe.
- **Runs that are not analysed are listed.** `results/px4_sitl/px4_sat_excluded_runs.csv` names
  every run that was flown or attempted and is not in the analysis: a first batch discarded in
  full because the host was overloaded, four launches that never left the ground and were
  re-flown, and five runs that never armed. `px4_satB_excluded_runs.csv` lists the 41 launches
  of the second-airframe campaign that were repeated (36 stalled on the ground or never armed,
  5 had a log cut short by a full disk). `px4_satW_excluded_runs.csv` lists two windy runs that never armed. `experiments/px4_sitl/README.md` gives the rule.
- **Six adapters, five datasets.** `ingest/ingest_uavcas.py` is included, but its release
  file could not be retrieved, so UAV-CAS is not part of the corpus the paper claims. The
  HCRL UAVCAN attack classes are derived from the frames and were not checked against the
  dataset's technical report.

## 6. Layout

```
certificates/      certificate engine (Gronwall tube; complementary certificates not used in the paper)
experiments/       every script that produces a result file or a paper block
experiments/px4_sitl/  closed-loop PX4 SITL delay campaigns (two airframes): harness, runner, analysis, README
experiments/ardupilot_sitl/  the same campaign on ArduCopter 4.5.7 SITL (stock and patched): harness, runner, README
patches/           the two PX4 v1.15.4 patches (aiding, simulator wind) and the ArduCopter 4.5.7 generation-time fusion patch
ingest/            one adapter per source, schema validation, threshold sweep helper
schema/            the two-layer JSON schema
results/           committed result files; paper_figures/ holds the generated paper blocks
paper/             main.tex, refs.bib and figures/ (copies of results/paper_figures/)
third_party/       DATAMUt detector replay, unmodified
patches/           the threshold patch applied to a copy of DATAMUt
data/              fetch script for the corpus (address withheld during review)
docs/              schema rationale, data staging layout, dataset descriptions
```
