# Min Max Search

**Minimax** is a backtracking decision-making algorithm used in game theory and artificial intelligence (adversarial search).

It finds the optimal move for a player assuming the opponent also plays optimally.

Primarily used in **two-player**, **turn-based**, **zero-sum games** (e.g., **Chess, Tic-Tac-Toe, Checkers**), where one player's gain is the other player's loss.

<br/>

## Key Roles

- **MAX (Maximizer)**: Aims to get the highest possible score (typically represents the AI/agent).

- **MIN (Minimizer)**: Aims to get the lowest possible score (typically represents the opponent).

<br/>

## How It Works (Step-by-Step)

1. Generate the Game Tree: Build a tree of possible moves down to terminal states (win, lose, draw) or a set depth limit.
2. Evaluate Terminal Nodes: Assign utility scores to end states (e.g., +1 for MAX win, -1 for MIN win, 0 for draw).
3. Backtrack Values Upward:
	• At a MIN level, choose the minimum value among child nodes.
	• At a MAX level, choose the maximum value among child nodes.
4. Select Best Move: At the root node, MAX chooses the move leading to the highest backed-up value.


<br/>

## Example 01

![Image](../../images/mms-01.png)

![Image](../../images/mms-02.png)

In here we started with `MAX` so the convenient path for `MAX` is below one

![Image](../../images/mms-03.png)

<br/>

## Example 02

![Image](../../images/mms-04.png)

![Image](../../images/mms-05.png)

There can be more than one convenient paths

![Image](../../images/mms-06.png)

<br/>

## Example 03

![Image](../../images/mms-07.png)
