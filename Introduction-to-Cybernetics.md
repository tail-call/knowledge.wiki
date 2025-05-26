# Ashby's Introduction to Cybernetics

"An Introduction to Cybernetics" by W. Ross Ashby [1] aims to provide a foundational understanding of cybernetics, focusing on the principles of **mechanism, variety, regulation, and control**, particularly as they apply to biological systems. The author emphasizes that the core ideas are fundamentally simple and can be understood without deep knowledge of electronics or advanced mathematics.

## Approach of Cybernetics

1.  **Functional and Behaviouristic:** Cybernetics is not concerned with the material substance of a system ("what is this thing?") but with its behavior ("what does it do?"). It deals with "all possible machines" and their "ways of behaving."
2.  **Focus on Sets of Possibilities:** Rather than predicting a single action, cybernetics often considers the entire set of possible behaviors a system can produce. This links it closely to information theory.
3.  **Emphasis on "Difference":** The most fundamental concept is "difference," either between two things or a change in one thing over time.
4.  **Discrete Systems:** For clarity and rigor, the book primarily deals with systems that change in discrete steps, though these can approximate continuous systems.
5.  **Treating Complexity:** A core aim is to provide methods for scientifically treating extremely complex systems (like the brain or societies), which traditional methods often struggle with.
6.  **Universality:** The principles are general and apply to electronic, mechanical, neural, or economic systems.

## Main ideas

**Part One: Mechanism**

*   **Chapter 2: Change**
    *   **Operand, Operator, Transform, Transition:** Basic elements describing a change.
    *   **Transformation:** A set of transitions defined on a set of operands.
    *   **Closure:** A property where a transformation on a set of operands produces transforms that are all within the original set.
    *   **Notation:** `n -> n'` or `T(n)` to denote the transform of `n` by transformation `T`.
    *   **Types of Transformations:** `Single-valued`, `one-one`, `many-one`.
    *   **Identical Transformation:** No change occurs (`n' = n`).
    *   **Matrix Representation:** A way to depict transformations.
    *   **Repeated Change:** `Powers` of a transformation (e.g., T², T³).
    *   **Product/Composition:** Applying transformations in sequence (e.g., UT).
    *   **Kinematic Graph:** A visual representation of a transformation, showing states as nodes and transitions as arrows. Includes concepts like `representative point` and `basins`.

*   **Chapter 3: The Determinate Machine**
    *   **Determinate Machine:** Defined as a system that behaves like a closed, single-valued transformation. Its future state is uniquely determined by its present state.
    *   **State:** Any well-defined, recognizable condition of a system.
    *   **Trajectory/Line of Behaviour:** The sequence of states a machine passes through.
    *   **Canonical Representation:** The transformation that describes a machine's behavior.
    *   **Vector:** A compound entity with multiple components, used to describe complex states (e.g., position given by latitude and longitude).
    *   **Phase-Space:** A multi-dimensional space where each point represents a state (vector) of the system. Trajectories are paths in this space.
    *   **Defining a "System":** Emphasized as a list of chosen variables rather than just a physical object, crucial for handling complexity and ensuring determinacy.

*   **Chapter 4: The Machine with Input**
    *   **Parameter/Input:** An external factor that can change which transformation (and thus which behavior) a machine exhibits.
    *   **Transducer/Machine with Input:** A machine whose behavior is a function of its present state *and* the current input/parameter value.
    *   **Transient:** The sequence of states a transducer goes through under constant input before settling or repeating.
    *   **Coupling Systems:** Linking machines so that the output of one becomes the input (parameter) for another.
    *   **Feedback:** A circularity of action where parts of a system mutually affect each other.
    *   **Independence within a Whole:** Analyzing how parts of a system affect each other.
        *   **Diagram of Immediate Effects:** Shows direct, one-step influences between variables.
        *   **Diagram of Ultimate Effects:** Shows overall influence, even if indirect.
    *   **Reducibility:** A system is reducible if it can be broken down into independent, non-interacting parts.
    *   **The Very Large System:** Introduces challenges of scale, `random coupling`, `richness of connexion`.
        *   **Local Properties:** Properties that can exist in one part of a large, loosely coupled system without necessarily affecting distant parts.
        *   **Self-locking Properties:** States that, once entered, are hard or impossible to leave due to the system's dynamics.
        *   **Properties that Breed:** Properties whose presence increases the likelihood of their further occurrence (relates to concepts like autocatalysis, k>1 dynamics).

*   **Chapter 5: Stability**
    *   **Invariant:** An aspect of a system that remains unchanged despite other changes.
    *   **State of Equilibrium:** A state that, if entered, the system does not leave (T(x)=x).
    *   **Cycle:** A sequence of states that the system repeats.
    *   **Stable Region (Closure):** A set of states such that if the system enters any state within the set, it never leaves the set. Basins and cycles are examples.
    *   **Disturbance:** An external action (itself a transformation) that displaces a system from its current state.
    *   **Stability under Displacement:** An equilibrium state is stable if, after a given disturbance, the system eventually returns to it. `Unstable` and `neutral` equilibrium are contrasting concepts.
    *   **Equilibrium in Part and Whole:** For a coupled system to be in equilibrium, each part must be in equilibrium under the conditions provided by the other parts. This leads to the idea of `power of veto`.
    *   **Homeostat:** Presented as an example of a system that achieves stability.

*   **Chapter 6: The Black Box**
    *   **The Black Box Problem:** Deducing the internal mechanism or behavior of a system solely from observations of its inputs and outputs, without direct access to its internals.
    *   **Protocol:** A record of the sequence of input and output states over time. All knowledge of a Black Box comes from re-coding its protocol.
    *   **Canonical Representation (of the Black Box):** The transformation(s) (input-dependent) deduced from the protocol.
    *   **Inaccessible States:** States that the Black Box can enter but from which it cannot be returned to by any manipulation of the available inputs.
    *   **Isomorphic Machines:** Machines that are "similar in pattern." Their states and transitions can be put into a one-one correspondence such that their canonical representations become identical.
    *   **Homomorphic Machines:** A relationship where a more complex machine can be "simplified" (by a many-one transformation of its states, i.e., by ignoring certain distinctions) to become isomorphic with a simpler machine.
    *   **The Incompletely Observable Box:** Introduces the idea that if some variables of a system are unobservable, the observed part may appear to have properties like "memory" to account for its behavior.

**Part Two: Variety** (This part moves towards information theory concepts)

*   **Chapter 7: Quantity of Variety**
    *   **Variety:** The number of distinguishable elements in a set. Logarithmically, it's measured in `bits` (log₂ of the number of elements).
    *   **Constraint:** Occurs when the variety that exists under one condition is less than the variety that would exist under another (e.g., if components were fully independent). Laws of Nature are seen as constraints. An "object" implies constraint among its parts.
    *   **Degrees of Freedom:** A way to measure remaining variety in a constrained vector system.

*   **Chapter 8: Transmission of Variety**
    *   **Coding and Decoding:** Transformations that change the form of a message (variety) without (ideally) losing it. One-one transformations preserve variety.
    *   **Machine as a Coder:** A transducer processes an input sequence (message) and produces an output sequence (coded message).
    *   **Inverting a Coded Message:** The process (and mechanism) of recovering the original message.
    *   **Transmission from System to System:** The variety in a receiving system (U) after one step cannot increase by more than the variety present in the transmitting system (T).
    *   **Channel:** An intermediate transducer (R) that conveys variety. Its `capacity` limits the rate of transmission.
    *   **Delay:** Variety taking multiple steps to be transmitted.
    *   **Interference:** When multiple messages pass through the same system/channel; can be destructive or non-destructive to the information.

*   **Chapter 9: Incessant Transmission**
    *   **Non-determinate (Stochastic) Transformation:** A transformation where an operand can transition to one of several transforms, each with a specific, constant probability.
    *   **Matrix of Transition Probabilities:** Defines such a transformation.
    *   **Markov Chain:** A sequence of states generated by a stochastic transformation where the probability of the next state depends only on the current state (not on earlier states).
    *   **Equilibrium in a Markov Chain:** A stable distribution of probabilities across states that the system tends towards over time.
    *   **Re-coding to Markov Form:** Systems with dependencies on earlier states can often be re-defined (using vector states representing sequences of past states) to become Markovian.
    *   **Entropy (H):** Shannon's measure for the average variety (or uncertainty) in a set of probabilities or a Markov chain.
    *   **Redundancy:** Present when constraints reduce the actual variety/entropy below the maximum possible for the given number of states/symbols (e.g., in language).
    *   **Equivocation:** A measure of information lost or uncertainty introduced due to noise in a channel.
    *   **Noise:** Unwanted variety that corrupts a message.
    *   **Distortion:** A systematic, potentially correctable, change to a message.
    *   **Error-Free Transmission:** Shannon's theorem stating that reliable communication is possible over a noisy channel up to its capacity, by appropriate coding.

**Part Three: Regulation and Control**

*   **Chapter 10: Regulation in Biological Systems**
    *   **Regulation:** The act of maintaining essential variables (E) of a system within desired limits (η) despite disturbances (D).
    *   **Survival:** Corresponds to keeping essential variables within physiological limits (a form of stability).
    *   **The Regulator (F or R):** The mechanism that counteracts disturbances to protect E. Its key function is to *block the flow of variety* from D to E.

*   **Chapter 11: Requisite Variety**
    *   **Law of Requisite Variety:** "Only variety can destroy variety." The variety of actions available to a regulator (R) must be at least as great as the variety of disturbances (D) it needs to counteract if it is to achieve perfect regulation.
    *   **Control:** The act of guiding a system (E) to a desired state or along a desired trajectory (η) by means of a controller (C acting through R), despite disturbances (D). Perfect regulation enables perfect control.

*   **Chapter 12: The Error-Controlled Regulator**
    *   **Sensory and Motor Restriction:** Limitations on the regulator's ability to sense disturbances or affect the system, reducing its effective variety and thus its regulatory capacity.
    *   **Regulation by Error:** The regulator gets its information about the disturbance (D) indirectly, through the actual deviation of the essential variable (E) from its desired state.
    *   **Markovian Machine:** A machine whose transitions are governed by probabilities (not strictly determinate).
    *   **Markovian Regulation ("Hunt and Stick"):** Regulation achieved by a Markovian machine, which appears to search or wander randomly until it finds a state of equilibrium (the goal) and then stays there.
    *   **Power Amplifier (as a regulator):** A device that uses a small input energy/signal to control a larger flow of energy from a reservoir, enabling a "weak" controller to manage "strong" forces.
    *   **Games and Strategies:** Relates regulation to game theory where D and R make alternating "moves."

*   **Chapter 13: Regulating The Very Large System**
    *   The primary difficulty in regulating very large systems is the high **variety of disturbances (D)**, not necessarily the size of the system (T) being regulated.
    *   **Constraints in D** are crucial for making regulation possible with limited regulator capacity.
    *   **Repetitive Disturbance:** Disturbances can be viewed as long vectors (sequences) of simpler disturbances. The regulatory response is also a sequence.
    *   **Designing the Regulator:** This is an act of **selection** from a set of possible machine designs. The "quantity of selection" can be measured by the reduction in variety from potential designs to the chosen one.
    *   **Selection in Stages/Supplementation of Selection:** Complex selections can be broken down or aided by other factors (including random ones).
    *   **Selection by Machine:** One machine can "design" or "select" another by setting its parameters or structure.
    *   **Whence the Regulator?:** Regulators arise either through natural selection or by being designed/selected by other pre-existing regulators.

*   **Chapter 14: Amplifying Regulation**
    *   **Amplifier (general):** A device where a small input produces a large output, typically by the input controlling a flow from a larger reservoir (supplementation).
    *   **Amplifying Regulation:** A process where a regulator with limited capacity (R₁) is used to bring into existence or control another regulator (R₂) of much greater capacity. The overall regulatory power is thus amplified. This often involves stages and supplementation from the environment or other sources of "design."
    *   **Amplification in the Brain:** The gene-pattern (limited variety) leads to the development of a brain which, through interaction with the environment (learning), develops a vastly greater regulatory capacity than could be directly encoded by the genes.
    *   **Amplifying Intelligence:** The idea that intellectual power, if viewed as the "power of appropriate selection," can also be amplified through similar staged, supplementary processes.

## Formulæ

**I. Notations and Basic Definitions (often foundational for later "formulae")**

1.  **Transformation Notation (S.2/3, S.2/6):**
    *   `Operand -> Transform`
    *   `n -> n'`
    *   `T(n)` (transform of `n` by transformation `T`)
    *   `T²(n)` (applying `T` twice to `n`)

2.  **Vector Notation (S.3/5):**
    *   `(a₁, a₂, ..., aₙ)`

3.  **Parameter/Input Notation (S.4/2):**
    *   `Rₐ: n' = n + a` (Transformation `R` depends on parameter `a`)

**II. Formulae and Calculational Methods**

1.  **Calculating Higher Powers of Algebraic Transformations (S.2/13):**
    *   **Principle:** If `n' = f(n)`, then `n'' = f(n') = f(f(n))`.
    *   **Example Proof/Demonstration:**
        *   If `T` is `n' = n + 1`, then `T²` (denoted by `n''`) is `n'' = (n+1) + 1 = n + 2`.
        *   If `T` is `n' = 2n - 3`, then `T²` is `n'' = 2(n') - 3 = 2(2n-3) - 3 = 4n - 9`.

2.  **Condition for Equilibrium (S.5/3):**
    *   For a discrete transformation `T`: `T(x) = x`.
    *   For vector states `(x,y)` and transformation `x' = f(x,y)`, `y' = g(x,y)`:
        `x = f(x,y)`
        `y = g(x,y)`
    *   For continuous systems (differential equations): `dx/dt = 0`, `dy/dt = 0`, etc. for all variables.

3.  **Condition for Stability under Displacement (S.5/6):**
    *   An equilibrium state `a` is stable under displacement `D` if:
        `lim (n→∞) TⁿD(a) = a`

4.  **Logarithmic Measure of Variety (Bits) (S.7/7):**
    *   `Variety = log₂N` (where N is the number of distinguishable elements)

5.  **Logarithm Base Conversion (S.7/7):**
    *   `logьN = (logₐN) / (logₐb)`
    *   Specifically: `log₂N = 3.322 log₁₀N`

6.  **Calculating Equilibrium Populations in a Markov Chain (S.9/6):**
    *   If `dB, dW, dP` are proportions, at equilibrium `dB' = dB`, etc.
    *   Leads to a system of linear equations, e.g.:
        `0 = –3/4 dB + 3/4 dW + 1/8 dP`
        (plus other equations from the transition matrix, and `dB + dW + dP = 1` or `100` if total is fixed).

7.  **Matrix Evolution of Markov Chain Populations (Ex. 9/6/8):**
    *   If `D` is the column vector of populations and `M` is the transition matrix:
        `D' = MD`
        `D⁽ⁿ⁾ = MⁿD`

8.  **Shannon's Entropy (H) (S.9/11):**
    *   `H = – Σ pᵢ log pᵢ` (sum over all states `i`)
        (Base of log determines units, e.g., base 2 for bits)

9.  **Average Entropy of a Markov Chain (S.9/12):**
    *   Calculated as the weighted average of the entropies of each column (or row, depending on matrix convention) in the transition probability matrix, where the weights are the equilibrial probabilities of being in the state corresponding to that column/row.
    *   `H_average = Σ p_j * H_j` (where `p_j` is equilibrial probability of state `j`, and `H_j` is entropy of transitions *from* state `j`).

10. **Equivocation (Noise Measure) (S.9/21):**
    *   `Equivocation = H(x,y) - H(y)`
        Where `H(x,y)` is the entropy of the joint probabilities of symbol `x` sent and symbol `y` received (i.e., `– ΣΣ p(xᵢ,yⱼ) log p(xᵢ,yⱼ)`).
        And `H(y)` is the entropy of the probabilities of symbol `y` received (i.e., `– Σ p(yⱼ) log p(yⱼ)`).

11. **Rate of Information Transmission (Corrected for Noise) (S.9/21):**
    *   `Rate = H(x) - Equivocation`
        (Where `H(x)` is the entropy of the source).

**III. Conceptual Laws and Theorems (with their "proofs" being logical deductions from definitions)**

1.  **Variety in Single-Valued Transformations (S.7/22):**
    *   **Law:** The variety in a set of states, when operated on by a single-valued transformation, cannot increase and usually decreases.
    *   **Proof/Reasoning:** A single-valued transformation can map multiple input states to a single output state (confluence of arrows in a kinematic graph), but cannot map a single input state to multiple output states (divergence is impossible for single-valued). Thus, distinctions can be lost but not created.

2.  **Law of Experience (Decay of Variety with Input) (S.7/25):**
    *   **Law:** A uniform change at the inputs of a set of (identical) transducers tends to drive the set's variety in state down. Or, information put in by change at a parameter tends to destroy and replace information about the system’s initial state.
    *   **Proof/Reasoning:** If an input `P₁` causes states to converge to a small set of equilibria, and then a new input `P₂` is applied, the states from `P₁`'s equilibria will be further transformed by `P₂`, potentially converging further, especially if `P₁`'s equilibria fall into the same basin(s) under `P₂`.

3.  **Fundamental Law of Transmission of Variety (S.8/11):**
    *   **Law:** The variety in a receiving system U after one step of interaction with a transmitting system T cannot increase by more than the variety already present in T (if measured logarithmically, `V_U(final) ≤ V_U(initial) + V_T`).
    *   **Proof/Reasoning:** Each distinct state in U can transition to at most `V_T` new states (since there are `V_T` different transformations in U determined by T's states). Summing over all `V_U(initial)` states gives the maximum possible final variety.

4.  **Channel Capacity Limit (S.8/13):**
    *   **Law:** A transducer (channel) with `r` possible states cannot transmit variety at more than `log₂r` bits per step.
    *   **Corollary:** Given long enough, any transducer (with `r` > 1) can transmit any amount of variety.
    *   **Proof/Reasoning:** This follows from the previous law applied iteratively.

5.  **Feedback and Variety (S.8/16):**
    *   **Law:** In a determinate system, feedback does not lead to a regenerative increase in variety of states (over a set of replicates).
    *   **Proof/Reasoning:** If initial variety is only in T (U parts all same), then for each distinct T-state, the (T,U) system is absolute and follows one trajectory. No new variety can be created.

6.  **Equilibrium in Part and Whole (S.5/12, also for Markovian S.12/14):**
    *   **Law:** A whole system (of coupled parts A and B) is at a state of equilibrium if and only if each part is at a state of equilibrium in the conditions provided by the other part.
    *   **Proof/Reasoning:** If the whole is unchanging, its parts (A's state, B's state, A's input from B, B's input from A) must be unchanging. Conversely, if each part is in equilibrium given the (constant) input from the other, neither will change, so the whole won't change.

7.  **Law of Requisite Variety (S.11/7, S.11/8):**
    *   **Law (Logarithmic):** The minimum variety of outcomes `V₀` is `Vᴅ - Vʀ` (where `Vᴅ` is variety of disturbances, `Vʀ` is variety of regulator's responses). "Only variety can destroy variety."
    *   **Law (Entropy):** The minimum entropy of outcomes `H(E)` is `H(D) - H(R)` (under certain simplifying conditions, like `Hᴅ(R)=0`).
    *   **Proof/Reasoning (Tabular):** Based on the possible arrangements in a D x R outcome table. If R has `c` choices and D has `r` disturbances, R can map at best `c` of D's disturbances to one outcome, the next `c` to another, etc., requiring at least `r/c` distinct outcomes.
    *   **Proof/Reasoning (Entropy):** Based on algebraic identities of entropies, e.g., `H(D) + Hᴅ(R) = H(R) + Hʀ(D) = H(R,D)`, and the condition `Hʀ(E) ≥ Hʀ(D)`.

8.  **Shannon's Theorem 10 (Error-Free Transmission) (S.9/22, S.9/17):**
    *   **Theorem Statement (Conceptual):** If a channel has capacity `C` and a source has entropy `H`, and if `C > H`, then by appropriate coding, messages can be transmitted with an arbitrarily small frequency of errors. Or, if noise introduces equivocation `E`, and channel capacity is increased by at least `E`, errors can be made arbitrarily small.
    *   **Proof:** Ashby refers to Shannon's book for the proof, but explains its implications.

# References

1. Ashby, W. R. (1956). An introduction to cybernetics. Chapman & Hall. Retrieved from http://pcp.vub.ac.be/books/IntroCyb.pdf