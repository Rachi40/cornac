Title: Use eta_A for the aspect weights in TriRank
Repository: PreferredAI/cornac, into master
Branch: fix/trirank-eta-a

---

### Description

TriRank has three fitting weights: `eta_U` for users, `eta_P` for items and `eta_A` for aspects. In the update of the aspect scores, the user's own aspects are weighted with `eta_P` instead of `eta_A`, while the denominator does contain `eta_A`. So a larger `eta_A` makes the model follow the user's own aspects less, which is the opposite of what it's for, and changing `eta_P` also changes the aspect term.

Now the aspect update uses `eta_A`, as equation 4 of the paper and the other two updates do. With the default weights (all 1) nothing changes.

**Checked**

- I ran TriRank on a small dataset with different weights until it converged. The aspect scores now solve their update equation. Before, two of the three were off, for example 0.18 instead of 0.46.
- The full test suite passes on Python 3.11, 3.13 and 3.15 on Linux.

The model tests were removed from `tests/cornac/models/` in #776, so I haven't added a test file.

### Related Issues

None that I found.

### Checklist:

- [ ] I have added tests (for changes to data, evaluation methods, metrics or experiments; not needed for a new model).
- [ ] I have updated the documentation accordingly.
- [ ] I have updated `README.md` (if you are adding a new model).
- [ ] I have added an example and updated `examples/README.md` (if you are adding a new model).
- [ ] I have updated `cornac/datasets/README.md` (if you are adding a new dataset).

Assisted by Claude Code
