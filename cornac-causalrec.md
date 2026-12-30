Title: Keep CausalRec's biases unchanged in score()
Repository: PreferredAI/cornac, into master
Branch: fix/causalrec-score-state

---

### Description

`CausalRec.score()` changes the trained model. It uses `beta_item`, `beta_item_mean` and `visual_bias` directly as the output of `fast_dot`, which adds to that array in place. So each call adds the user's scores to the learned biases, and the next user starts from them.

In an evaluation, the ranking of a user then depends on all users scored before. Calling `score(0)` twice gives different results. A model that is saved after the evaluation keeps the changed biases.

Now `score()` works on copies, so it leaves the model as it was. Measured results of CausalRec change with this, since the evaluation scores all test users in a row.

**Checked**

- With small random factors, I scored user 0, then user 1, then user 0 again. Before, the score of the first item went from -0.17 to 0.41. Now both results are the same.
- The full test suite passes on Python 3.11, 3.13 and 3.15 on Linux.
- I haven't trained CausalRec on the data of its example.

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
