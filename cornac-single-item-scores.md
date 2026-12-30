Title: Fix single-item scores of SKMeans, C2PF and BaselineOnly
Repository: PreferredAI/cornac, into master
Branch: fix/single-item-scores

---

### Description

`score(user_idx, item_idx)` should return the same value as `score(user_idx)[item_idx]`. Rating metrics such as RMSE use it through `rate()`. In three models it doesn't:

- **SKMeans** looks up the item among the *clusters*. The centroid matrix has one row per cluster and one column per item, but the code takes row `item_idx`. That raises an `IndexError` as soon as the item index reaches the number of clusters, and gives a wrong score below that.
- **C2PF** (variants `c2pf` and `tc2pf`) uses the context factors of all items instead of the one item, so it returns an array with one value per item. Rating metrics then stop with an error.
- **BaselineOnly** checks `knows_item` before it adds the *user's* bias. An unknown user with a known item gives an `IndexError`, and a known user with an unknown item loses the user bias. This matters with `exclude_unknowns=False`.

Ranking metrics use the scores for all items and don't change.

**Tests**

- One new test in `test_recommender.py` compares the single scores with the full score vector for the three models. The C2PF factors are set by hand, so it doesn't train C2PF.
- Another checks BaselineOnly with an unknown user and with an unknown item.
- Both fail without the change. The full test suite passes on Python 3.11, 3.13 and 3.15 on Linux.

### Related Issues

None that I found.

### Checklist:

- [x] I have added tests (for changes to data, evaluation methods, metrics or experiments; not needed for a new model).
- [ ] I have updated the documentation accordingly.
- [ ] I have updated `README.md` (if you are adding a new model).
- [ ] I have added an example and updated `examples/README.md` (if you are adding a new model).
- [ ] I have updated `cornac/datasets/README.md` (if you are adding a new dataset).

Assisted by Claude Code
