---
drill_id: DR-SC-P-003-FULL
source_atom: SC-P-003
difficulty: beginner
time_box_minutes: 15
modality: drill
application: [COC]
---

# Write Cross-Feature Interaction Tests Before Individual Feature Tests

## Setup

The library in this drill, Stavora, is fictional. The fault is of a kind that real reviews find.

The practitioner receives `offices.py`, a simplified governance engine module of Stavora. It implements two features sharing the same role graph. To run it, put these definitions first in the file, then the two code blocks below:

```python
from dataclasses import dataclass, field


class VacantRoleError(Exception): ...


class UnauthorizedError(Exception): ...


@dataclass
class Role:
    name: str
    is_vacant: bool = False
    clearance_level: int = 1


@dataclass
class Bridge:
    role_a: str
    role_b: str
    status: str
    approvals: set = field(default_factory=set)


@dataclass
class Action:
    role_id: str
    action: str
    executed: bool
```

**Feature A — Vacancy handling:**

```python
class OfficeEngine:
    def __init__(self):
        self.roles = {}          # role_id -> Role(name, is_vacant, clearance_level)
        self.bridges = {}        # bridge_id -> Bridge(role_a, role_b, status)

    def create_role(self, role_id, name, clearance_level=1):
        self.roles[role_id] = Role(name=name, is_vacant=False, clearance_level=clearance_level)

    def vacate_role(self, role_id):
        self.roles[role_id].is_vacant = True

    def fill_role(self, role_id):
        self.roles[role_id].is_vacant = False

    def execute_action(self, role_id, action):
        role = self.roles[role_id]
        if role.is_vacant:
            raise VacantRoleError(f"Role {role_id} is vacant and cannot execute")
        return Action(role_id=role_id, action=action, executed=True)

    def may_read(self, role_id, resource):
        role = self.roles[role_id]
        if role.is_vacant:
            raise VacantRoleError(f"Role {role_id} is vacant")
        return role.clearance_level >= resource.required_clearance
```

**Feature B — Bridge approval** (more methods of the same class):

```python
    def propose_bridge(self, bridge_id, role_a_id, role_b_id):
        self.bridges[bridge_id] = Bridge(
            role_a=role_a_id, role_b=role_b_id, status="proposed"
        )

    def accept_bridge(self, bridge_id, approver_role_id):
        bridge = self.bridges[bridge_id]
        if approver_role_id not in (bridge.role_a, bridge.role_b):
            raise UnauthorizedError("Approver must be a bridge participant")
        bridge.approvals.add(approver_role_id)
        if len(bridge.approvals) == 2:
            bridge.status = "active"
        return bridge

    def refuse_bridge(self, bridge_id, rejector_role_id):
        bridge = self.bridges[bridge_id]
        if rejector_role_id not in (bridge.role_a, bridge.role_b):
            raise UnauthorizedError("Rejector must be a bridge participant")
        bridge.status = "rejected"
        return bridge

    def close_bridge(self, bridge_id, dissolver_role_id):
        bridge = self.bridges[bridge_id]
        if dissolver_role_id not in (bridge.role_a, bridge.role_b):
            raise UnauthorizedError("Dissolver must be a bridge participant")
        bridge.status = "dissolved"
        return bridge
```

**Spec reference** (PACT (spec) §51 — Vacant Roles):

> "A vacant role satisfies the grammatical constraint but cannot execute. Any action taken by a vacant role — including approving, rejecting, or dissolving a bridge — MUST be blocked."

**Existing test suite** (24 tests, all passing):

- `test_vacancy_*.py` — 12 tests covering vacate, fill, execute_action, may_read. All test the vacancy path with dedicated fixtures that never create bridges.
- `test_bridge_*.py` — 12 tests covering propose, approve, reject, dissolve. All test the bridge path with dedicated fixtures where all roles are filled (never vacant).

## Task

1. Read the code for both features. List every piece of shared mutable state between Feature A and Feature B (name the specific data structure, not just "they share state").
2. State the safety invariant for each feature in one sentence. The invariant must be falsifiable — it must be possible to write a test that fails if the invariant is violated.
3. Write one cross-feature interaction test: construct a scenario where Feature A's output (a vacated role) becomes Feature B's input (an approver for a bridge). The test must assert the combined safety property — that the vacancy invariant holds across the bridge approval path.
4. Predict whether the test will pass or fail against the code above. Then run it with `pytest`. If it fails, identify the exact method(s) missing the vacancy guard and write the fix (the added lines of code).

## Model Answer

**Step 1 — Shared mutable state:**

The single shared data structure is `self.roles` (the role graph dictionary). Both features depend on the same roles, but only one of them looks at the `Role` objects:

- Feature A writes `is_vacant` on `Role` objects via `vacate_role()` and `fill_role()`
- Feature B receives role IDs (`approver_role_id`) and compares them with the IDs stored in the bridge. It never opens `self.roles`, so it cannot see `is_vacant`

Secondary shared structure: `self.bridges` is written by Feature B and could be read by Feature A in a more complete implementation, but in the current code Feature A does not reference bridges.

**Step 2 — Safety invariants:**

- **Feature A invariant:** "A role with `is_vacant=True` must raise `VacantRoleError` on any execution attempt." (Falsifiable: call `execute_action()` with a vacant role; if no error is raised, the invariant is violated.)
- **Feature B invariant:** "Bridge approval requires bilateral consent from authorized, non-vacant roles." (Falsifiable: approve a bridge with a vacant role; if no error is raised, the invariant is violated.)

**Step 3 — Cross-feature interaction test:**

```python
def test_vacant_role_cannot_accept_bridge():
    engine = OfficeEngine()
    engine.create_role("cfo", "Chief Financial Officer")
    engine.create_role("cto", "Chief Technology Officer")

    # Propose a bridge between CFO and CTO
    engine.propose_bridge("finance-tech", "cfo", "cto")

    # CTO approves (role is filled — should succeed)
    engine.accept_bridge("finance-tech", "cto")

    # Vacate the CFO role
    engine.vacate_role("cfo")

    # Vacant CFO attempts to approve — MUST be blocked per PACT §51
    with pytest.raises(VacantRoleError):
        engine.accept_bridge("finance-tech", "cfo")
```

Two additional interaction tests at the same seam:

```python
def test_vacant_role_cannot_refuse_bridge():
    engine = OfficeEngine()
    engine.create_role("cfo", "CFO")
    engine.create_role("cto", "CTO")
    engine.propose_bridge("b1", "cfo", "cto")
    engine.vacate_role("cfo")

    with pytest.raises(VacantRoleError):
        engine.refuse_bridge("b1", "cfo")

def test_vacant_role_cannot_close_bridge():
    engine = OfficeEngine()
    engine.create_role("cfo", "CFO")
    engine.create_role("cto", "CTO")
    engine.propose_bridge("b1", "cfo", "cto")
    engine.accept_bridge("b1", "cfo")
    engine.accept_bridge("b1", "cto")
    engine.vacate_role("cfo")

    with pytest.raises(VacantRoleError):
        engine.close_bridge("b1", "cfo")
```

**Step 4 — Prediction and fix:**

The test will **fail**. `accept_bridge()`, `refuse_bridge()`, and `close_bridge()` check whether the caller is a bridge participant but never check whether the caller's role is vacant. A vacant role passes the authorization check and successfully approves, rejects, or dissolves the bridge.

The missing guard is a vacancy check in each bridge-action method, before the bridge changes. The fix adds one two-line check per method. It can also stand after the participant check; then an unknown role ID still raises `UnauthorizedError` and not `KeyError`:

```python
def accept_bridge(self, bridge_id, approver_role_id):
    if self.roles[approver_role_id].is_vacant:                    # ADDED
        raise VacantRoleError(f"Role {approver_role_id} is vacant")  # ADDED
    bridge = self.bridges[bridge_id]
    # ... rest unchanged

def refuse_bridge(self, bridge_id, rejector_role_id):
    if self.roles[rejector_role_id].is_vacant:                    # ADDED
        raise VacantRoleError(f"Role {rejector_role_id} is vacant")  # ADDED
    bridge = self.bridges[bridge_id]
    # ... rest unchanged

def close_bridge(self, bridge_id, dissolver_role_id):
    if self.roles[dissolver_role_id].is_vacant:                    # ADDED
        raise VacantRoleError(f"Role {dissolver_role_id} is vacant")  # ADDED
    bridge = self.bridges[bridge_id]
    # ... rest unchanged
```

## Scoring

| Criterion                                                                               | Points |
| --------------------------------------------------------------------------------------- | ------ |
| Shared state identified as `self.roles` (the role graph), not just "they share state"   | 1      |
| Feature A invariant is falsifiable (names VacantRoleError and execution attempt)        | 1      |
| Feature B invariant references vacancy, not just authorization                          | 1      |
| Interaction test constructs the crossing scenario (vacate then approve)                 | 2      |
| Test targets the seam (accept_bridge with a vacant role), not each feature in isolation | 1      |
| Correct prediction that the test fails                                                  | 1      |
| Missing guard identified in all 3 methods (approve, reject, dissolve), not just approve | 1      |
| Fix is the correct code (vacancy check before the bridge changes)                       | 1      |
| Interaction test written before the fix, and not changed to make it pass                | 1      |
| **Total**                                                                               | **10** |

## Extensions

1. **Three-feature interaction.** Add a third feature: `delegate_authority(from_role, to_role, scope)` that transfers execution rights. The new crossing scenario: a vacant role delegates authority, the delegatee approves a bridge using delegated authority from a vacant role. The practitioner must determine whether the delegation itself should be blocked (yes — vacant roles cannot execute) AND whether existing delegations from a now-vacant role should be revoked or honoured.

2. **Temporal ordering.** Modify the scenario so that the role that has ALREADY approved (the CTO) becomes vacant BEFORE the second approval (by the CFO). The practitioner must determine whether a partially-approved bridge should be rolled back when one participant becomes vacant, or whether the existing approval stands. The spec does not address this directly — the practitioner must name the gap.

3. **Fixture contamination audit.** Give the practitioner the full 24-test suite with fixtures. The practitioner must audit every fixture and identify which ones create scenarios that COULD test cross-feature interactions but deliberately avoid them (e.g., bridge test fixtures that call `create_role()` but never call `vacate_role()`). Count the fixture-level isolation points that mask the gap.
