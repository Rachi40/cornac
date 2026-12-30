Title: Average the neighbor vectors per item in TIFUKNN
Repository: PreferredAI/cornac, into master
Branch: fix/tifuknn-neighbours

---

### Description

TIFUKNN mixes the user's own vector with the average vector of the nearest users. `score()` calls `np.mean` on the neighbor vectors without an axis, so it averages over the neighbors *and* the items and gets a single number. Every item receives the same amount, and the neighbors never change the ranking. Items that the user hasn't bought are all tied.

A small example with `alpha=0.5` and two neighbors, where one bought A and the other bought A and B. The user bought A.

| Item | Before | After |
| --- | --- | --- |
| A, in all three | 0.65 | 1.00 |
| B, bought by one neighbor | 0.15 | 0.25 |
| C, bought by nobody here | 0.15 | 0.00 |

Now the neighbor vectors are averaged per item, as in the paper: `alpha * user + (1 - alpha) * mean of the neighbors`. `n_neighbors=1` works too.

Results of TIFUKNN change with this. I couldn't download Ta-Feng, so I haven't rerun `examples/tifuknn_tafeng.py`.

**Checked**

- The scores for one, two and three neighbors match values that I worked out by hand.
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
