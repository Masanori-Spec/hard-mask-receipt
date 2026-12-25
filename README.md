# HardMaskReceipt

[配布ZIPをダウンロード](./HardMaskReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


日本語（配布ZIP内: `README.ja.md`）

**Review NumPy MaskedArray assignment refactors without losing the intended
missing-value behavior.** A free offline CLI for NumPy 2.2.4 and 2.3.5's
bounded one-dimensional integer assignment profile.

Compare the raw data, logical mask, visible values, mask storage and shape
failure along a sequence of assignments. Find a minimum number of explicitly
allowed selector/mode/storage changes that reproduces the old trace.
No production input, network, authentication, or arbitrary NumPy program is
executed.

## Motivation: equal positions do not always mean equal assignments

The following is a synthetic example, using an explicitly allocated all-False
destination mask and a hard mask. Test with either supported NumPy version:

    import numpy as np
    a = np.ma.array([10,20], mask=[False,False],
                    hard_mask=True, shrink=False)
    v = np.ma.array([90,91], mask=[True,False], shrink=False)
    a[np.array([True,True])] = v

In the tested implementations the hard-mask Boolean ndarray selector
filters destination positions against the existing mask and writes RHS raw
values; it does not merge the RHS mask. The result is visible [90,91],
mask [False,False]. Reset a and use a[np.array([0,1])] = v instead:
the first position becomes masked and its raw value remains 10, while the
second becomes visible 91. A later unmasked vector can also fail on the
Boolean route when the hard mask leaves too few writable positions.
The sentinel np.ma.masked is a separate branch: it masks the selected cells
even with a hard mask.

Furthermore, the special nomask sentinel and an allocated all-False mask
are logically equivalent but may take different paths on assignment.
A soft assignment can replace masked raw values even when the visible
result appears unchanged. Comparing only the mask, only visible values or
only raw values can miss different classes of changes.

This is why a refactor from one selector representation to another needs a
trace-level review, especially in data-cleaning and missing-value workflows.

## Run

The core planner uses Python 3.10+ standard library only. Native verification
uses trusted installed NumPy 2.2.4 or 2.3.5. No dependency is automatically
installed or downloaded.

    python hard_mask.py plan examples/masked-rhs-boolean/contract.json --output proposal.json
    python hard_mask.py check examples/masked-rhs-boolean/contract.json proposal.json
    python native_check.py examples/masked-rhs-boolean/contract.json proposal.json

plan prints JSON receipt, and creates a new proposal file only for ready
results. check re-runs the complete deterministic optimization and verifies
canonical proposal equality. native_check runs actual numpy.ma assignments
and actual filled/compressed consumers in memory for old/candidate/repair.
Omit the proposal to check only old and candidate, including hold contracts.
The native tool refuses other NumPy versions because the behavior is
implementation-specific.

Exit codes: 0 ready/checked/native match; 1 invalid input or I/O/native
failure; 2 hold, no authorized solution (plan only).
Output path must be new; existing files and symlinks are not overwritten.

## Contract format

See the complete JSON files in examples/. Exact top-level keys:

- profile: numpy-ma-2.2.4-2.3.5-int64-v1
- data: 1–32 signed integer cells, values -1000000..1000000; dtype int64.
- mask: same-length Boolean list (true means masked).
- old_storage / candidate_storage: array (explicit Boolean mask) or nomask
  (NumPy's sentinel, only if all logical mask bits are false).
- storage_choices: allowed candidate initial mask storage, uniquely
  including its current storage. A nomask choice requires all-False input.
- observe: visible, physical or storage.
- steps: 1–16 ordered steps with exactly id, positions, rhs, old,
  candidate, choices.

Example step:

    {
      "id":"s0",
      "positions":[0,1],
      "rhs":{"kind":"masked_vector","data":[90,91],"mask":[true,false]},
      "old":{"route":"indices","hard":true},
      "candidate":{"route":"bool","hard":true},
      "choices":[{"route":"bool","hard":true},
                 {"route":"indices","hard":true}]
    }

Positions are zero-based, strictly increasing, distinct and nonempty.
Valid routes are:

- scalar: integer selector, exactly one position and only scalar or masked
  sentinel RHS.
- slice: contiguous unit-step interval.
- indices: NumPy int64 index ndarray.
- bool: NumPy Boolean ndarray of destination length (not a Python list).

The old/candidate option and each allowed choice specify route plus a Boolean
hard property. Each assignment explicitly sets harden_mask or soften_mask
before performing the operation. Choices are unique option pairs including
the candidate, 1–8 per step.

RHS types:

- {"kind":"masked"}: np.ma.masked sentinel; mask selected cells, leave data.
- {"kind":"scalar","value":42}: an unmasked integer.
- {"kind":"vector","data":[42,43]}: int64 ndarray.
- {"kind":"masked_vector","data":[42,43],"mask":[false,true]}: int64
  masked array with explicit Boolean mask, even if all-False.

Vector length is either 1 (broadcast) or the original selected count.
Mask length is exactly the vector length. Both use the stated numeric/Boolean
bounds. Step IDs are distinct 1–32 ASCII characters matching
[A-Za-z][A-Za-z0-9_-]*. Input JSON UTF-8 <=256,000 bytes, exact fields,
no duplicate keys or nonfinite numbers. The complete permitted grid cannot
exceed 65,536 configurations. The old trace must complete without shape error.

## Evidence and optimization

Each observation has raw (integer data including masked cells), mask
(logical flags), visible (null for masked), and storage (nomask or array).
The comparison includes initial state and every step. Candidate errors end
the trace and subsequent steps are marked unreached. The model's branch
label records the selected route category; the native witness verifies
actual state and status, not instrumented NumPy internals. Each observation
also gets native filled(-1234567) and compressed() evidence; the fill marker
is outside the supported data range.

| Observe | Required equality |
|---|---|
| visible | Visible values and mask (via null positions) |
| physical | Visible, mask and all raw data, including masked values |
| storage | Physical plus the actual mask-storage distinction |

All differences in raw data/storage remain recorded even when the selected
observation policy permits them. Shape errors are never acceptable repairs.
The route and hard flag are explicitly editable settings, not protected
fields themselves.

Cost is one per changed initial storage, one per changed step selector
route, and one per changed step hard flag. No change to initial logical data,
initial logical mask, selected positions, RHS, order or number of operations.
All reachable exact data/mask states are merged during dynamic programming:
once two valid histories reach the same raw vector and mask (including
allocation state), no future declared step can distinguish their histories.
For each exact state retain the count of matching prefixes, minimum cost,
minimum-cost count and lexicographically earliest best prefix. Extend by
every authorized option and discard mismatches or shape errors against
the old step. Summation of disjoint prefixes preserves exact counts.
At completion choose the minimum cost and lexicographically smallest
(storage, then route/hard pairs in step order) path; False sorts before True.
The 16-step state-merge example has 65,536 complete authorized paths but just
32 evaluated state edges; all are feasible and one is optimal.

Receipt records authorized grid size, visited state edges, per-step frontier
and surviving prefix counts, feasible/optimal complete counts and cost.
Edges count state-option transitions, not raw histories. A hold creates no
proposal. The proposal includes the initial storage and option pair for
every step. SHA-256 binds canonical JSON for exact rechecking; it is not
an electronic signature or grant of authority.

To review a refactor, transcribe the actual selected positions and RHS
types/masks, declare explicit current/old modes and authorized settings,
and choose your observation policy. Include the entire sequence that matters.
A ready result is evidence about this modeled trace, not permission to
soften a validation policy or change your application blindly. Inspect
unselected differences too, and validate the real pipeline.

## Boundaries

Single independent 1-D int64 masked array, 1–32 elements, literal bounded
integer values, explicit Boolean mask or nomask, nonempty strictly increasing
positions and the four declared selector forms. No masked selector objects,
negative/repeated/out-of-order indices, multidimensional or structured arrays,
scalar mask objects other than nomask, dtype conversion, source/destination
aliasing, views/shared mask, slicing across axes, arbitrary broadcasting,
empty assignment, direct .data/.mask writes, set fill values, ufuncs or other
array operations. No hardware assumptions, production records or private
payloads. Hidden raw values are printed in receipts; only synthetic or
otherwise appropriate non-sensitive inputs should be used. Do not use
masking as a data-removal guarantee. No claim for other NumPy releases,
other platforms, workflows not covered by the contract, performance in real
pipelines, demand or patentability.

## Primary sources and existing differences

- [NumPy 2.3 masked-array guide](https://numpy.org/doc/2.3/reference/maskedarray.generic.html):
  invalid entries, sentinel versus mask array, assigning to masked entries
  and effects of hard mask.
- [NumPy 2.3 harden_mask](https://numpy.org/doc/2.3/reference/generated/numpy.ma.harden_mask.html):
  hard/soft mode.
- [NumPy 2.3.5 implementation](https://github.com/numpy/numpy/blob/v2.3.5/numpy/ma/core.py)
  and [2.2.4 implementation](https://github.com/numpy/numpy/blob/v2.2.4/numpy/ma/core.py):
  compared MaskedArray.__setitem__, mask_or and make_mask behavior in the
  installed versions. Both source versions distinguish sentinel, nomask,
  soft, hard Boolean ndarray, and other hard-selector branches.
- [NumPy 2.3 filled](https://numpy.org/doc/2.3/reference/generated/numpy.ma.MaskedArray.filled.html)
  and [compressed](https://numpy.org/doc/2.3/reference/generated/numpy.ma.MaskedArray.compressed.html):
  native consumer routes used by the witness.

NumPy already provides direct selection, harden/soften, getmaskarray,
filled and compressed, and ordinary tests are useful. This work adds a
paired multi-step contract, preserves explicit mask-storage distinctions,
and computes a minimum authorized finite setting repair with independently
checked counts. It is not a replacement for NumPy or a generic array editor.
Portfolio screening found MaskTransitReceipt (GDAL GeoTIFF effective binary
band masks) and MaskCycleReceipt (putmask/place replacement indexing); the
new work concerns actual numpy.ma hard/soft assignment with masked RHS and
storage transitions, rather than transport masks or periodic value lists.

No NumPy source is redistributed. Project code is MIT, NumPy has its own
license.

## Verification

The independent cell-list model compares against the application's tuple
state model and dynamic programming. Global Cartesian enumeration verifies
feasible count, minimum cost, number of optimal choices and tie selection
on 155 synthetic contracts. The dense test covers all 1–3-cell Boolean
mask patterns, nomask where legal, nonempty selected sets, RHS lengths,
masked RHS patterns, legal selectors and hard modes. Every dense trace
and every configuration of the seeded contracts is checked through actual
NumPy in both 2.2.4 and 2.3.5, plus the real filled/compressed outputs.
36 evidence examples use command-line plan/check/native operations.

    python -B tests/oracle.py
    python -B tests/oracle.py --pure
    python -B tests/guards.py

To regenerate examples in a fresh extracted copy:

    mv examples examples-original
    python -B tests/fixtures.py
    diff -r examples-original examples

Deterministic outputs under verification/. Tested Linux Python 3.12/NumPy
2.3.5 and Python 3.13/NumPy 2.2.4. Every example is synthetic.
