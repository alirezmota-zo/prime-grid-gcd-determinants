# A sharp asymptotic transition for GCD determinants
Unrefereed preprint, proposed version 1.0.0 (23 December 2026). This extends the earlier squarefree result, DOI 10.5281/zenodo.25547436, to all distinct positive integers and gives sharp first-order asymptotic laws for three regimes. It is not a general closed-form classification of finite optimal shapes. The prior unpenalized Szegő infimum and threshold are not claimed as novel.

Reproduction, offline:
- Extract the accompanying source-and-checks archive in an empty directory.
- Verify SHA256SUMS.
- Use Lean 4.34.1 and the matching installed Mathlib and dependency objects. Set LEAN_BIN and MATHLIB_ROOT to their existing paths. Verify exact object hashes with python3 -I -B checks/pins.py.
- Run python3 -I -B -u replay.py. This rebuilds the six required PNT source modules and all local proof roots, checks statements/axioms, runs the native checker, and replays the used declarations in an initially empty Lean kernel environment.
- Run python3 -I -B checks/test.py and checks/independent.py for the separate finite exact-arithmetic checks. Run checks/routes.py for the dependency-route review.
- No package installation or executable binaries are distributed. Exact source and original licenses for the two third-party components are in pnt/ and provenance/. See reports/VERIFICATION.md and reports/PRIORITY.md.

Original controlled material is proposed CC BY 4.0; third-party Apache-2.0 source retains its license. Full research and AI contribution disclosure in the manuscript. Not independently human-refereed; historic priority is not certified. Public release requires exact author approval.
