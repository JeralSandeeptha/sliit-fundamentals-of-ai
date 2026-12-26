# Alpha Beta Pruning

![Image](../../images/abp-05.png)

The problem with minimax is that the number of game states it has to examine is **expotential** in the number of moves

**Alpha-Beta Pruning** is an optimization technique for the Minimax algorithm.

• It reduces the number of nodes evaluated in a game tree by cutting off ("pruning") branches that cannot possibly affect the final decision.
• It returns the exact same optimal move as standard Minimax, just much faster.

<br/>

## Key Parameters

- **Alpha (α)**: The best (highest) value that the MAX player can guarantee so far along the current path. (Initialized to -∞)

- **Beta (β)**: The best (lowest) value that the MIN player can guarantee so far along the current path. (Initialized to +∞)

<br/>

## Pruning Condition (When to Cut Off)

Stop evaluating remaining child nodes of the current node whenever:

**\(\alpha \ge \beta \)**

- At a MAX node: Update \(\alpha = \max(\alpha, \text{value})\). Prune if α ≥ β (MIN already has a better option elsewhere, so MIN will never let the game reach this node).
- At a MIN node: Update \(\beta = \min(\beta, \text{value})\). Prune if α ≥ β (MAX already has a better option elsewhere, so MAX will never choose this branch).

<br/>

## Example 01

![Image](../../images/abp-01.png)

![Image](../../images/abp-02.png)

![Image](../../images/abp-03.png)

![Image](../../images/abp-04.png)
