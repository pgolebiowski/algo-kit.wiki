## Choice

There is a number of various types of heaps. Which one should you choose? Many data structures are slower in practice than their theoretical complexities would suggest. For example Fibonacci heaps, due to large memory consumption per node and high constant factors on operations, are dominated by pairing heaps across the board — in particular for the `DecreaseKey` operation.

The optimal choice of implementation is strongly input-dependent — as Larkin, Sen, and Tarjan show in *A Back-to-Basics Empirical Study of Priority Queues* (2014). They tested implicit d-ary heaps, pairing heaps, Fibonacci heaps, binomial heaps, explicit d-ary heaps, rank-pairing heaps, quake heaps, violation heaps, rank-relaxed weak heaps, and strict Fibonacci heaps.

AlgoKit features three types of heaps that appeared to be most efficient among those tested:

* **Implicit d-ary heaps** (`ArrayHeap`),
* **Binomial heaps**,
* **Pairing heaps**.

For a relatively small number of elements, you would likely be interested in using implicit heaps, especially quaternary heaps (implicit 4-ary). In case of operating on larger heap sizes, amortized structures like binomial heaps and pairing heaps should perform better.

## References

* Michael L. Fredman, Robert Sedgewick, Daniel D. Sleator, and Robert E. Tarjan (1986), *The pairing heap: A new form of self-adjusting heap*, [Algorithmica 1:111-129](https://www.cs.cmu.edu/~sleator/papers/pairing-heaps.pdf).
* Daniel H. Larkin, Siddhartha Sen, and Robert E. Tarjan (2014), *A back-to-basics empirical study of priority queues*, [arXiv:1403.0252v1 [cs.DS]](https://arxiv.org/abs/1403.0252v1).
