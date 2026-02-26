# Combinatorial Event Generation

One key feature of this framework is the ability to automatically generate combinatorial events from single Data Summary Tape (DST) events. This removes the need for users to write specific nested loops, which often complicate analysis code and become a source of hard-to-track errors. 

The need for combinatorics arises when your event topology does not have a clear, unambiguous selection of particles. This typically occurs when:
* There are more candidates for a particular particle type than required by your final state.
* Multiple particles of the exact same species exist in your final state (e.g., multiple photons).
* There is no clear Particle Identification (PID) for a track, and you need to test multiple mass hypotheses.

Instead of rejecting these ambiguous events, the `rad::combinatorics` engine generates all valid combinations of particles that fit your event hypothesis.

---

## Output Format: Structure of Arrays (SoA)

The combinatorial engine outputs a Structure of Arrays designed for fast columnar processing in ROOT's RDataFrame. If an event generates multiple valid combinations, the output will be an `RVec` containing `RVec<int>` columns. Each column corresponds to a particle role in your final state, and the integers are the candidate indices from the DST.

---

## Combinatorics of the First Kind (Multiples)

If there are multiple particles in an event that meet the requirements of a role in your final state topology, a combinatorial event will be made for each candidate via a Cartesian product.

**Examples:**
* Your final state requires 1 electron, but the event has 3 candidates. The engine creates 3 combinations.
* Your final state requires 1 electron and 1 proton, but the event has 3 electrons and 2 protons. The engine creates 6 combinations.

> **Note:** You must subtract false combinations downstream via exclusivity variables, missing mass cuts, or kinematic fitting.

---

## Combinatorics of the Second Kind (Indistinguishable Particles)

![Combinatorial tree diagram for indistinguishable particles](insert_image_link_here)

If there are multiple particles in your final state of the exact same species (e.g., photons), the number of combinations depends on whether the particles came from a common intermediate parent. The engine uses **Symmetry Groups** to enforce index ordering, preventing the algorithm from double-counting the exact same physical event (permutations).

**Examples:**
* **Final state contains 2 photons from a pi0 decay:** This forms one symmetric group. If you have 2 photon candidates, only 1 combinatorial event is produced.
* **Final state contains 3 photons (2 from pi0, 1 from omega decay):** The 2 pi0 photons are grouped, but the third is independent. If you have 3 candidates, 3 combinatorial events are produced.
* **Final state contains 2 pi+ and 2 pi-:** If they share a common parent, they must be grouped to avoid permutation double-counting.

---

## Combinatorics of the Third Kind (Track Hypotheses)

![Track assignment combinatorics diagram](insert_image_link_here)

If you do not have full particle identification for your tracks, you can make assignments based purely on their measured charge. The combinatorial engine applies a **Global Uniqueness Filter** to ensure that the exact same physical detector track is never used for multiple roles in the same combination.

**Example:**
* Your final state requires 1 proton and 1 pi+. 
* The event contains 2 positive tracks. 
* You pass the exact same list of 2 track indices to both the proton and pi+ candidate lists.
* The engine generates 2 valid combinatorial events (Track A as proton/Track B as pi+, and Track B as proton/Track A as pi+). The combinations where Track A is used as *both* the proton and pi+ are automatically rejected.

---

## RDataFrame Usage

The engine is called directly within an RDataFrame `Define` node. 

### Asymmetric Final States
For topologies without indistinguishable identical particles, use `GenerateAllCombinations` and pass your candidate index columns as an initializer list:

```cpp
df.Define("Combinations", "rad::combinatorics::GenerateAllCombinations({ele_idx, prot_idx})");
```

### Symmetric Final States
For topologies with indistinguishable particles, use `GenerateSymmetricCombinations`. Pass the columns as variadic arguments, followed by a final string defining the symmetry groups (0-indexed based on the order of your columns):

```cpp
// Example: pi0 -> gamma gamma (columns 0 and 1)
df.Define("Combinations", "rad::combinatorics::GenerateSymmetricCombinations(gamma1_idx, gamma2_idx, {{0, 1}})");
```