# Branch & Bound Visualizer

An interactive, standalone web application for the assigned two-variable integer programming problem. It uses HTML, CSS, and plain JavaScript. No Excel, server, package installation, or external optimization library is required.

## Open locally

Extract the project ZIP if needed and open `index.html` in a modern browser (Safari, Chrome, Firefox or Edge). If the browser shows a preview rather than executing JavaScript, save the file locally and open it from Finder or your file manager.

- **Next step** processes one open node and displays its LP result and decision.
- **Run all** completes the remaining search.
- **Reset** starts a fresh search.
- Click a tree node or the node number in the history table to see its constraints, LP result, bound, explanation and feasible-region graph.
- Use **Fit tree** for the overview or **Full size** for readable labels in a scrollable tree.

## Mathematical formulation

Maximize z = 8x1 + 11x2 subject to 5x1 + 7x2 <= 40, 4x1 + 2x2 <= 24, and nonnegative integer x1 and x2.

The continuous optimum is (44/9, 20/9) with z = 572/9 (approximately 63.5556). The integer optimum is (1, 5) with z = 63. At that point the two constraint left-hand sides are 40 and 14.

## Implementation

The `solveLP` function enumerates intersections of pairs of constraint lines and evaluates the feasible vertices. It solves the continuous LP; it does not enumerate integer points. The `BranchAndBound` class stores open nodes on a stack, processes one at a time, checks feasibility and incumbent bounds, updates the incumbent for integer solutions, and creates new child nodes for fractional solutions. It chooses x1 before x2 if both are fractional, uses depth-first search with the lower branch first, and compares ordinary LP upper bounds without integer rounding. The tree and node history are rendered from actual node data, not predefined nodes. This implementation is intentionally specialized for the assignment's bounded, two-variable LP.

Expected run: 13 explored nodes, 6 branched, 4 closed at integer solutions, 2 pruned infeasible, 1 pruned by bound. There are no open nodes remaining. Node count depends on branching, search order and pruning choices.

## Deploy for submission (GitHub Pages)

1. Sign in to GitHub and create a public repository named `branch-and-bound-visualizer` (public repositories support GitHub Pages on GitHub Free).
2. Upload `index.html` to the root of the repository and commit the change. You can upload `README.md` and `test.js` too if source documentation is desired. Do not upload the ZIP instead of the extracted HTML.
3. Open the repository's Settings, then Pages. Under Build and deployment choose Deploy from a branch.
4. Choose the `main` branch and `/(root)`, then Save. The branch may have a different name if you chose one when creating it.
5. When GitHub reports that deployment succeeded, copy the published URL from Settings > Pages. Open it in a browser and click Run all to confirm the result before submitting the URL in Canvas. A typical project URL is `https://YOUR-USERNAME.github.io/branch-and-bound-visualizer/` (replace the placeholder with the actual account name; use the URL GitHub provides).

Official documentation: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

No live site has been published by the assistant. Hosting requires access to your own account. The screenshot of the assignment did not show a specific submission format, so check Canvas for any additional instructions.

## Verification

Optional: if Node.js is installed, run `node test.js` in this folder. This checks the LP result, dynamic branching, pruning, node count, and independently verifies the integer optimum by exhaustive enumeration (used only in the tests).

The browser interface was also tested in headless Chromium at desktop and mobile viewport sizes: single-step execution, run all, reset, selecting nodes, pruning display, zoom, and complete stepwise execution.
