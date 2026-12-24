# JavaScript Algorithms

A collection of 250+ algorithms. Written in JavaScript with comments for others to learn from. 

The problems come from Project Euler, *Algorithms* by Robert Sedgewick and Kevin Wayne, *Cracking the Coding Interview* by Gayle Laakmann McDowell, Coderbyte, and LeetCode.

Files generally include the problem statement, my assumptions, my strategy, my notes on time/space complexity, and my solution.

For tested, reusable data structures that you can import via an npm package, see [data-structures-javascript](https://github.com/ganorberg/data-structures-javascript).

I solved these problems between August 2016 and March 2020.

## Contents

| Section | Files | First written |
| --- | ---: | --- |
| [Project Euler](#project-euler) | 50 | Mar 2020 |
| [Arrays and strings](#arrays-and-strings) | 27 | Jul 2017 – Mar 2020 |
| [Bit manipulation](#bit-manipulation) | 9 | Aug 2017 – Jan 2018 |
| [Dynamic programming and recursion](#dynamic-programming-and-recursion) | 27 | Sep 2017 – Feb 2018 |
| [Linked lists](#linked-lists) | 9 | Aug 2017 – Mar 2020 |
| [Math](#math) | 14 | Aug 2017 – Jan 2018 |
| [Searching and sorting](#searching-and-sorting) | 17 | Jul 2017 – Jan 2018 |
| [Stacks and queues](#stacks-and-queues) | 9 | Aug 2017 – Mar 2020 |
| [Trees and graphs](#trees-and-graphs) | 15 | Dec 2017 – Mar 2020 |
| [Coderbyte](#coderbyte) | 79 | Aug 2016 |

Files marked *notes only* (12) describe a strategy but have no code. I decided these were too similar to others to spend time writing code.

To run a file, use Node.js. For example, run `node searching-and-sorting/merge-sort.js` in your terminal. Many files have informal tests you can run by uncommenting that code.

## Project Euler

Solutions to [Project Euler](https://projecteuler.net/) problems 1–50, written in March 2020.

1. [Multiples of 3 or 5](math/project-euler/1.multiples-of-3-or-5.js)
2. [Even Fibonacci numbers](math/project-euler/2.even-fibonacci-numbers.js)
3. [Largest prime factor](math/project-euler/3.largest-prime-factor.js)
4. [Largest palindrome product](math/project-euler/4.largest-palindrome-product.js)
5. [Smallest multiple](math/project-euler/5.smallest-multiple.js)
6. [Sum square difference](math/project-euler/6.sum-square-difference.js)
7. [10001st prime](math/project-euler/7.10001st-prime.js)
8. [Largest product in a series](math/project-euler/8.largest-product-in-a-series.js)
9. [Special Pythagorean triplet](math/project-euler/9.special-pythagorean-triplet.js)
10. [Summation of primes](math/project-euler/10.summation-of-primes.js)
11. [Largest product in a grid](math/project-euler/11.largest-product-in-a-grid.js)
12. [Highly divisible triangular number](math/project-euler/12.highly-divisible-triangular-number.js)
13. [Large sum](math/project-euler/13.large-sum.js)
14. [Longest Collatz sequence](math/project-euler/14.longest-collatz-sequence.js)
15. [Lattice paths](math/project-euler/15.lattice-paths.js)
16. [Power digit sum](math/project-euler/16.power-digit-sum.js)
17. [Number letter counts](math/project-euler/17.number-letter-counts.js)
18. [Maximum path sum 1](math/project-euler/18.maximum-path-sum-1.js)
19. [Counting Sundays](math/project-euler/19.counting-sundays.js)
20. [Factorial digit sum](math/project-euler/20.factorial-digit-sum.js)
21. [Amicable numbers](math/project-euler/21.amicable-numbers.js)
22. [Names scores](math/project-euler/22.names-scores/index.js)
23. [Non-abundant sums](math/project-euler/23.non-abundant-sums.js)
24. [Lexicographic permutations](math/project-euler/24.lexicographic-permutations.js)
25. [1000 digit Fibonacci number](math/project-euler/25.1000-digit-fibonacci-number.js)
26. [Reciprocal cycles](math/project-euler/26.reciprocal-cycles.js)
27. [Quadratic primes](math/project-euler/27.quadratic-primes.js)
28. [Number spiral diagonals](math/project-euler/28.number-spiral-diagonals.js)
29. [Distinct powers](math/project-euler/29.distinct-powers.js)
30. [Digit fifth powers](math/project-euler/30.digit-fifth-powers.js)
31. [Coin sums](math/project-euler/31.coin-sums.js)
32. [Pandigital products](math/project-euler/32.pandigital-products.js)
33. [Digit cancelling fractions](math/project-euler/33.digit-cancelling-fractions.js)
34. [Digit factorials](math/project-euler/34.digit-factorials.js)
35. [Circular primes](math/project-euler/35.circular-primes.js)
36. [Double base palindromes](math/project-euler/36.double-base-palindromes.js)
37. [Truncatable primes](math/project-euler/37.truncatable-primes.js)
38. [Pandigital multiples](math/project-euler/38.pandigital-multiples.js)
39. [Integer right triangles](math/project-euler/39.integer-right-triangles.js)
40. [Champernowne's constant](math/project-euler/40.champernownes-constant.js)
41. [Pandigital prime](math/project-euler/41.pandigital-prime.js)
42. [Coded triangle numbers](math/project-euler/42.coded-triangle-numbers/index.js)
43. [Substring divisibility](math/project-euler/43.substring-divisibility.js)
44. [Pentagon numbers](math/project-euler/44.pentagon-numbers.js)
45. [Triangular, pentagonal and hexagonal](math/project-euler/45.triangular-pentagonal-and-hexagonal.js)
46. [Goldbach's other conjecture](math/project-euler/46.goldbachs-other-conjecture.js)
47. [Distinct prime factors](math/project-euler/47.distinct-prime-factors.js)
48. [Self powers](math/project-euler/48.self-powers.js)
49. [Prime permutations](math/project-euler/49.prime-permutations.js)
50. [Consecutive prime sum](math/project-euler/50.consecutive-prime-sum.js)

## Arrays and strings

- [Check permutation](arrays-and-strings/check-permutation.js)
- [Find rotation](arrays-and-strings/find-rotation.js)
- [Is unique](arrays-and-strings/is-unique.js)
- [Interval scheduling maximization (ISMP)](arrays-and-strings/ISMP.js)
- [Letters and numbers](arrays-and-strings/letters-and-numbers.js)
- [Longest word](arrays-and-strings/longest-word.js)
- [Majority element](arrays-and-strings/majority-element.js)
- [One away](arrays-and-strings/one-away.js)
- [Palindrome permutation](arrays-and-strings/palindrome-permutation.js) (*notes only*)
- [Pattern matching](arrays-and-strings/pattern-matching.js)
- [Reveal cards](arrays-and-strings/reveal-cards.js)
- [String compression](arrays-and-strings/string-compression.js)
- [URLify](arrays-and-strings/URLify.js)
- [Word distance](arrays-and-strings/word-distance.js) (*notes only*)
- [XML encoding](arrays-and-strings/xml-encoding.js)
- [BFS on an adjacency matrix](arrays-and-strings/matrices/BFS-adjacency-matrix.js)
- [DFS on an adjacency matrix](arrays-and-strings/matrices/DFS-adjacency-matrix.js)
- [Matrix multiplication](arrays-and-strings/matrices/matrix-multiplication.js)
- [Pond sizes](arrays-and-strings/matrices/pond-sizes.js)
- [Rotate matrix](arrays-and-strings/matrices/rotate-matrix.js)
- [Sort matrix diagonally](arrays-and-strings/matrices/sort-matrix-diagonally.js)
- [Zero matrix](arrays-and-strings/matrices/zero-matrix.js) (*notes only*)
- [Union-find: first attempt](arrays-and-strings/union-find/first-attempt.js)
- [Union-find: quick find](arrays-and-strings/union-find/quick-find.js)
- [Union-find: quick union with root helper](arrays-and-strings/union-find/quick-union-root.js)
- [Union-find: quick union](arrays-and-strings/union-find/quick-union.js)
- [Union-find: weighted quick union](arrays-and-strings/union-find/weighted-quick-union.js)

## Bit manipulation

- [Add without plus operator](bit-manipulation/add-without-plus-operator.js)
- [Clear bit](bit-manipulation/clear-bit.js)
- [Clear bits from start](bit-manipulation/clear-bits-from-start.js)
- [Clear bits to end](bit-manipulation/clear-bits-to-end.js)
- [Flip bit to win](bit-manipulation/flip-bit-to-win.js) (*notes only*)
- [Get bit](bit-manipulation/get-bit.js)
- [Set bit](bit-manipulation/set-bit.js)
- [Splice bit](bit-manipulation/splice-bit.js)
- [Update bit](bit-manipulation/update-bit.js)

## Dynamic programming and recursion

- [2D matrix: count paths](dynamic-programming-and-recursion/2D-matrix-count-paths.js)
- [2D matrix: min-cost path](dynamic-programming-and-recursion/2D-matrix-min-cost-path.js)
- [Alphanumeric abbreviations](dynamic-programming-and-recursion/alphanumeric-abbreviations.js)
- [Edit distance (Levenshtein)](dynamic-programming-and-recursion/edit-distance-levenshtein.js)
- [0-1 knapsack (bottom-up)](dynamic-programming-and-recursion/knapsack-0-1-no-repetitions-bottom-up.js)
- [0-1 knapsack (recursive)](dynamic-programming-and-recursion/knapsack-0-1-no-repetitions-recursive.js)
- [Longest common subsequence (bottom-up)](dynamic-programming-and-recursion/longest-common-subsequence-bottom-up.js)
- [Longest common subsequence (top-down)](dynamic-programming-and-recursion/longest-common-subsequence-top-down.js)
- [Masseuse appointments](dynamic-programming-and-recursion/masseuse-appointments.js)
- [Minimum coins to sum](dynamic-programming-and-recursion/min-coins-to-sum.js)
- [Minimum steps to one](dynamic-programming-and-recursion/min-steps.js)
- [N-queens](dynamic-programming-and-recursion/N-queens.js)
- [Paint fill](dynamic-programming-and-recursion/paint-fill.js) (*notes only*)
- [Recursive multiply](dynamic-programming-and-recursion/recursive-multiply.js)
- [Robot in a grid](dynamic-programming-and-recursion/robot-in-a-grid.js)
- [Rod cutting](dynamic-programming-and-recursion/rod-cutting.js)
- [Towers of Hanoi](dynamic-programming-and-recursion/towers-of-hanoi.js)
- [Triple steps](dynamic-programming-and-recursion/triple-steps.js)
- [Ways to sum](dynamic-programming-and-recursion/ways-to-sum.js)
- [Diving board](dynamic-programming-and-recursion/combinatorics/diving-board.js)
- [Parentheses combinations](dynamic-programming-and-recursion/combinatorics/parens-combos.js)
- [Permutations with duplicates](dynamic-programming-and-recursion/combinatorics/permutations-with-dups.js)
- [Permutations without duplicates](dynamic-programming-and-recursion/combinatorics/permutations-without-dups.js)
- [Power set](dynamic-programming-and-recursion/combinatorics/power-set.js)
- [Sum all subarrays](dynamic-programming-and-recursion/combinatorics/sum-all-subarrays.js)
- [Sum all subsets](dynamic-programming-and-recursion/combinatorics/sum-all-subsets.js)
- [Ways to make change](dynamic-programming-and-recursion/combinatorics/ways-to-make-change.js)

## Linked lists

- [Build singly linked list](linked-lists/build-singly-linked-list.js)
- [Delete input node](linked-lists/delete-input-node.js)
- [Intersection](linked-lists/intersection.js) (*notes only*)
- [Loop detection](linked-lists/loop-detection.js) (*notes only*)
- [LRU cache](linked-lists/LRU-cache.js)
- [Palindrome](linked-lists/palindrome.js) (*notes only*)
- [Partition](linked-lists/partition.js)
- [Remove duplicates](linked-lists/remove-dups.js)
- [Sum lists](linked-lists/sum-lists.js) (*notes only*)

## Math

- [Bisect squares](math/bisect-squares.js)
- [Count 2s](math/count-2s.js)
- [Factorial zeros](math/factorial-zeros.js)
- [Is jumping number](math/is-jumping-number.js)
- [Jumping numbers](math/jumping-numbers.js)
- [Kth multiple](math/kth-multiple.js)
- [Living people](math/living-people.js) (*notes only*)
- [Operations](math/operations.js)
- [Binary to decimal](math/number-base-conversion/bin-to-dec.js)
- [Binary to hex](math/number-base-conversion/bin-to-hex.js)
- [Decimal to binary](math/number-base-conversion/dec-to-bin.js)
- [Decimal to hex](math/number-base-conversion/dec-to-hex.js)
- [Hex to binary](math/number-base-conversion/hex-to-bin.js)
- [Hex to decimal](math/number-base-conversion/hex-to-dec.js)

## Searching and sorting

- [Insertion sort](searching-and-sorting/insertion-sort.js)
- [Knuth shuffle](searching-and-sorting/knuth-shuffle.js)
- [Median of medians](searching-and-sorting/median-of-medians.js)
- [Merge sort bottom up](searching-and-sorting/merge-sort-bottom-up.js)
- [Merge sort optimized](searching-and-sorting/merge-sort-optimized.js)
- [Merge sort](searching-and-sorting/merge-sort.js)
- [Quick select](searching-and-sorting/quick-select.js)
- [Quick sort (3-way)](searching-and-sorting/quick-sort-3-way.js)
- [Quick sort optimized](searching-and-sorting/quick-sort-optimized.js)
- [Quick sort](searching-and-sorting/quick-sort.js)
- [Selection sort](searching-and-sorting/selection-sort.js)
- [Shell sort](searching-and-sorting/shell-sort.js)
- [Smallest K](searching-and-sorting/smallest-k.js)
- [Binary search clones](searching-and-sorting/binary-search/binary-search-clones.js)
- [Binary search iterative](searching-and-sorting/binary-search/binary-search-iterative.js)
- [Binary search recursive](searching-and-sorting/binary-search/binary-search-recursive.js)
- [Magic index](searching-and-sorting/binary-search/magic-index.js)

## Stacks and queues

- [Animal shelter](stacks-and-queues/animal-shelter.js) (*notes only*)
- [Build circular queue](stacks-and-queues/build-circular-queue.js)
- [Build priority queue](stacks-and-queues/build-priority-queue.js)
- [Build queue](stacks-and-queues/build-queue.js)
- [Build stack](stacks-and-queues/build-stack.js)
- [Queue via stacks](stacks-and-queues/queue-via-stacks.js)
- [Sort stack](stacks-and-queues/sort-stack.js)
- [Stack of plates](stacks-and-queues/stack-of-plates.js)
- [Stack via queues](stacks-and-queues/stack-via-queues.js)

## Trees and graphs

- [BFS on a DOM tree](trees-and-graphs/bfs-dom-tree.js)
- [BST sequences](trees-and-graphs/bst-sequences.js)
- [Build binary search tree](trees-and-graphs/build-binary-search-tree.js)
- [Build order](trees-and-graphs/build-order.js)
- [Build prefix tree](trees-and-graphs/build-prefix-tree.js)
- [Check balanced](trees-and-graphs/check-balanced.js)
- [Check subtree](trees-and-graphs/check-subtree.js)
- [First common ancestor](trees-and-graphs/first-common-ancestor.js)
- [List of depths](trees-and-graphs/list-of-depths.js)
- [Minimal tree](trees-and-graphs/minimal-tree.js)
- [Paths with sum](trees-and-graphs/paths-with-sum.js)
- [Random node](trees-and-graphs/random-node.js) (*notes only*)
- [Route between nodes](trees-and-graphs/route-between-nodes.js)
- [Successor](trees-and-graphs/successor.js)
- [Validate BST](trees-and-graphs/validate-bst.js)

## Coderbyte

Solutions to [Coderbyte](https://coderbyte.com/) challenges, written in August 2016 with small revisions through February 2017. Beginner tips are in the [Coderbyte README](coderbyte/README.md).

### Easy

1. [First reverse](coderbyte/easy/01-first-reverse.js)
2. [First factorial](coderbyte/easy/02-first-factorial.js)
3. [Longest word](coderbyte/easy/03-longest-word.js)
4. [Letter changes](coderbyte/easy/04-letter-changes.js)
5. [Simple adding](coderbyte/easy/05-simple-adding.js)
6. [Letter capitalize](coderbyte/easy/06-letter-capitalize.js)
7. [Simple symbols](coderbyte/easy/07-simple-symbols.js)
8. [Check nums](coderbyte/easy/08-check-nums.js)
9. [Time convert](coderbyte/easy/09-time-convert.js)
10. [Alphabet soup](coderbyte/easy/10-alphabet-soup.js)
11. [AB check](coderbyte/easy/11-ab-check.js)
12. [Vowel count](coderbyte/easy/12-vowel-count.js)
13. [Word count](coderbyte/easy/13-word-count.js)
14. [Ex oh](coderbyte/easy/14-ex-oh.js)
15. [Palindrome](coderbyte/easy/15-palindrome.js)
16. [Arith geo](coderbyte/easy/16-arith-geo.js)
17. [Array addition I](coderbyte/easy/17-array-addition-i.js)
18. [Letter count I](coderbyte/easy/18-letter-count-i.js)
19. [Second great low](coderbyte/easy/19-second-great-low.js)
20. [Division stringified](coderbyte/easy/20-division-stringified.js)
21. [Counting minutes I](coderbyte/easy/21-counting-minutes-i.js)
22. [Mean mode](coderbyte/easy/22-mean-mode.js)
23. [Dash insert](coderbyte/easy/23-dash-insert.js)
24. [Swap case](coderbyte/easy/24-swap-case.js)
25. [Number addition](coderbyte/easy/25-number-addition.js)
26. [Third greatest](coderbyte/easy/26-third-greatest.js)
27. [Powers of two](coderbyte/easy/27-powers-of-two.js)
28. [Additive persistence](coderbyte/easy/28-additive-persistence.js)
29. [Multiplicative persistence](coderbyte/easy/29-multiplicative-persistence.js)
30. [Off line minimum](coderbyte/easy/30-off-line-minimum.js)
31. [Changing sequence](coderbyte/easy/31-changing-sequence.js)
32. [Overlapping ranges](coderbyte/easy/32-overlapping-ranges.js)
33. [Superincreasing](coderbyte/easy/33-superincreasing.js)
34. [Hamming distance](coderbyte/easy/34-hamming-distance.js)
35. [Rectangle area](coderbyte/easy/35-rectangle-area.js)
36. [Bitwise one](coderbyte/easy/36-bitwise-one.js)
37. [Other products](coderbyte/easy/37-other-products.js)
38. [Wave sorting](coderbyte/easy/38-wave-sorting.js)
39. [Array matching](coderbyte/easy/39-array-matching.js)
40. [Binary reversal](coderbyte/easy/40-binary-reversal.js)
41. [Longest increasing sequence](coderbyte/easy/41-longest-increasing-sequence.js)
42. [Even pairs](coderbyte/easy/42-even-pairs.js)
43. [Next palindrome](coderbyte/easy/43-next-palindrome.js)
44. [Largest pair](coderbyte/easy/44-largest-pair.js)
45. [Nonrepeating character](coderbyte/easy/45-nonrepeating-character.js)
46. [Two sum](coderbyte/easy/46-two-sum.js)
47. [Bitwise two](coderbyte/easy/47-bitwise-two.js)
48. [Power set count](coderbyte/easy/48-power-set-count.js)
49. [Product digits](coderbyte/easy/49-product-digits.js)
50. [Palindrome creator](coderbyte/easy/50-palindrome-creator.js)
51. [Basic Roman numerals](coderbyte/easy/51-basic-roman-numerals.js)

### Medium

1. [Prime time](coderbyte/medium/01-prime-time.js)
2. [Run length](coderbyte/medium/02-run-length.js)
3. [Prime mover](coderbyte/medium/03-prime-mover.js)
4. [Palindrome two](coderbyte/medium/04-palindrome-two.js)
5. [Division](coderbyte/medium/05-division.js)
6. [String scramble](coderbyte/medium/06-string-scramble.js)
7. [Arith geo II](coderbyte/medium/07-arith-geo-ii.js)
8. [Array addition](coderbyte/medium/08-array-addition.js)
9. [Binary converter](coderbyte/medium/09-binary-converter.js)
10. [Letter count](coderbyte/medium/10-letter-count.js)
11. [Simple mode](coderbyte/medium/11-simple-mode.js)
12. [Caesar cipher](coderbyte/medium/12-caesar-cipher.js)
13. [Formatted division](coderbyte/medium/13-formatted-division.js)
14. [Consecutive](coderbyte/medium/14-consecutive.js)
15. [Counting minutes](coderbyte/medium/15-counting-minutes.js)
16. [Permutation step](coderbyte/medium/16-permutation-step.js)

<!-- 17 omitted: restart numbering to match filenames -->

18. [Dash insert II](coderbyte/medium/18-dash-insert-ii.js)
19. [Swap II](coderbyte/medium/19-swap-ii.js)
20. [Number search](coderbyte/medium/20-number-search.js)
21. [Triple double](coderbyte/medium/21-triple-double.js)
22. [Bracket matcher](coderbyte/medium/22-bracket-matcher.js)
23. [String reduction](coderbyte/medium/23-string-reduction.js)
24. [Coin determiner](coderbyte/medium/24-coin-determiner.js)
25. [Three five multiples](coderbyte/medium/25-three-five-multiples.js)
26. [Fibonacci checker](coderbyte/medium/26-fibonacci-checker.js)
27. [Multiple brackets](coderbyte/medium/27-multiple-brackets.js)
28. [Most free time](coderbyte/medium/28-most-free-time.js)
29. [Overlapping rectangles](coderbyte/medium/29-overlapping-rectangles.js)

## License

[MIT](LICENSE)
