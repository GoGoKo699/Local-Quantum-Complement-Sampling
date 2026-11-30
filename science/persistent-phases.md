# Decoding local samples with persistent hidden phases

The one-copy [access frontier](access-frontier.md) takes a positive-amplitude sample as input. [Quantum-Complement-Phase-Persistence](https://github.com/GoGoKo699/Quantum-Complement-Phase-Persistence) supplies a way to recover that input from specimens with unknown root phases. Recovery can take place after the compulsory prefix measurement, on the suffix registers that the receiver actually receives.

## The delivered input

Let $`N=2^n`$, $`M=N/2`$, $`D=2^m`$, and $`L=N/D`$. A label is $`(z,a)`$ with measured prefix $`z`$ and retained suffix $`a`$. Write $`S_z`$ for the occupied suffixes in prefix $`z`$ and $`k_z=|S_z|`$. The source assigns each occupied address an unknown $`q`$th root of unity and uses the same table for each known block of $`B`$ calls. Here $`B`$ denotes the number of calls in a phase block and $`L`$ counts prefixes.

Each acquisition delivers a classical $`z`$ with probability $`k_z/M`$ and its conditional suffix state

```math
|\psi_z\rangle=\frac{1}{\sqrt{k_z}}
\sum_{a\in S_z}\omega_q^{\theta_{z,a}}|a\rangle,
\qquad \omega_q=e^{2\pi i/q}.
```

The receiver sees the prefix and suffix. It lacks the phase table, the occupied suffixes, and a source inverse. It must return one label on every run. The acquisition cap includes failed preparations of the repaired state and any calls spent reaching a refresh boundary.

## The state that enters the local decoder

For a small example, take $`q`$ acquisitions in one block. Keep them for recovery only if all measured prefixes agree. Use suffix XOR gates from the first register into each of the others, then measure the other registers and flag success if their values are all zero. This compares suffixes without reading their common value. In prefix $`z`$, the comparison succeeds with probability $`k_z^{1-q}`$. On that outcome the first register has positive amplitudes because each surviving phase was raised to the $`q`$th power. The joint probability of a successful flag and prefix $`z`$ is

```math
\left(\frac{k_z}{M}\right)^q k_z^{1-q}=\frac{k_z}{M^q}.
```

Summing over the nonempty fibers gives total success probability $`M^{1-q}`$. Conditional on success the delivered prefix has its original weight $`k_z/M`$ and the suffix is $`|S_z\rangle`$. This is exactly the positive classical–quantum input of the local decoder. The example charges all $`q`$ acquisitions on failure and illustrates the recovered state. Larger batches supply the improved copy count.

The full grouped extractor uses the [inherited coherent occupation instrument](https://github.com/GoGoKo699/Quantum-Coherent-Collisions/blob/219f590010247124f48feffaf244a60f306335f4/science/coherent_extraction.md). Group registers by their observed prefixes, encode the symmetric suffix occupations within each group, and compute an eligibility flag and a flagged multiplicity rotation. The distinguished suffix remains coherent. Uncompute label-dependent workspace and retain the distinguished prefix classically. For a batch of $`b`$ specimens with prefix counts $`r_z`$, one ordered prefix record contributes a common probability factor $`\prod_z r_z!/b!`$ to each compatible output branch. There are $`b!/\prod_z r_z!`$ such records. These factors cancel in the sum, giving the original extractor's herald probability and the positive hybrid output. The [joint theorem and proof](https://github.com/GoGoKo699/Quantum-Complement-Phase-Persistence/blob/769caa685f767fc5ad9b4b00c7977584844e8995/science/prefix-measurement.md) give the branch operators, acquisition schedule and converse.

## What the local decoder contributes

For $`m\ge2`$, apply $`U_D=2|s_D\rangle\langle s_D|-I_D`$ to a recovered suffix, where $`|s_D\rangle`$ is uniform over all $`D`$ suffixes. Measure in the computational basis and return the result with the recovered prefix. On complete recovery failure, return a uniform address. At a fixed nonempty fiber the diffuser succeeds with probability $`4(k_z/D)(1-k_z/D)`$. Because recovery supplies the correct size-biased prefix distribution, the [one-copy optimum](access-frontier.md#two-or-more-retained-qubits) gives average success $`(N-N/D)/(N-1)\ge3/4`$ conditional on recovery for uniform balanced $`S`$. A cap on the recovery failure probability of $`1/4`$ gives unconditional success at least $`11/16`$.

With $`F_q(N,B)=\min\{N,\max\{N^{1-1/q},(N/B)^{q-1}\}\}`$, the resulting copy orders at target $`2/3`$ are:

| Support and receiver | Optimal hard copy order |
| --- | --- |
| Uniform balanced support, $`m\ge2`$, collective suffix processing | $`\Theta_q(F_q(N,B))`$ |
| Every balanced support, collective suffix processing | $`\Theta_q(\max\{F_q(N,B),L\})`$ |
| Uniform balanced support, two retained qubits, one frozen sign table, each suffix measured on arrival | $`\Theta(\sqrt{N\log N})`$ |

The first row averages over the support and holds uniformly over the allowed phase tables. The second row requires success for each support and table. Its additional $`L`$ cost can be seen by choosing $`S`$ to be a union of half the full fibers and taking all phases positive. Then all retained suffix states are the same known state, and the receiver must find a missing prefix from ordinary prefix samples. For its matching upper bound, the [joint protocol](https://github.com/GoGoKo699/Quantum-Complement-Phase-Persistence/blob/769caa685f767fc5ad9b4b00c7977584844e8995/science/prefix-measurement.md) estimates the densities of a fixed number of prefixes using $`O(L)`$ ordinary reads. It chooses a uniform suffix in a sparse fiber or applies the diffuser to a recovered state in a moderately occupied fiber.

## Access per specimen and memory across arrivals

With two retained input qubits and one long frozen sign block, collective processing attains $`\Theta(\sqrt N)`$ copies at the $`2/3`$ target. If the receiver measures every suffix on arrival and keeps a classical transcript, the optimal order is $`\Theta(\sqrt{N\log N})`$ for the same uniform balanced-support experiment. The lower bound allows adaptive per-arrival measurements. For independent fair signs, one visit to a prefix yields a complement posterior at most $`1/2+O(T/N)`$ under a hard cap of $`T`$ calls. Two visits give at most $`2/3+O(T/N)`$. The probability of seeing no repeated prefix and the probability of any triple visit then control whether the average success can reach $`2/3`$.

The attaining on-arrival protocol uses two stages of single-suffix measurements in different fixed bases. It flags a prefix when each stage gave exactly one outcome in a designated two-address span and that outcome was the selected basis vector. Its output rule uses a fixed prefix order and a uniform fallback. The two-stage count is drawn before acquiring any specimen and capped to fit inside the frozen block. The [joint proof](https://github.com/GoGoKo699/Quantum-Complement-Phase-Persistence/blob/769caa685f767fc5ad9b4b00c7977584844e8995/science/prefix-measurement.md) gives the flag statistics, a hard-cap analysis and the finite checks.

The $`m`$ in the one-copy local frontier counts retained input qubits. The collective protocol may hold suffixes from many calls at once and needs additional coherent apparatus for occupation processing. The on-arrival result compares complete loss of inter-arrival quantum storage with collective storage at a fixed target. The optimal tradeoff for intermediate coherent memory sizes remains open.

## Attribution

The complement task and calibrated global diffuser are due to [Benedetti, Buhrman, and Weggemans](https://doi.org/10.1103/q55v-wm7y). The occupation instrument comes from [Quantum-Coherent-Collisions](https://github.com/GoGoKo699/Quantum-Coherent-Collisions). The unrestricted copy law and converse come from [Quantum-Complement-Phase-Persistence](https://github.com/GoGoKo699/Quantum-Complement-Phase-Persistence), and the local decoder and its exact average payoff come from this repository. The measured-prefix extraction, worst-case prefix cost, and matched on-arrival result are the joint contributions. See the [related-work account](../references/related-work.md#persistent-phases-and-memory-across-arrivals) for the source-level comparison.

[Science overview](README.md) · [Exact access frontier](access-frontier.md) · [Learning route](../learning/README.md)
