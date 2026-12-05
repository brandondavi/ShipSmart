# CPSC 335 Final Project Report

Export this file as a PDF named `Report_<Theme>_<LastName1>_<LastName2>.pdf` and submit it on Canvas.

## 1. Team and project
- Project option: ShipSmart
- Student A (Parts 1, 2, 3, 7): Brandon Silva
- Student B (Parts 4, 5, 6): Quoc Nguyen
- Why we chose this project (2-3 sentences): We both order packages online all the time and wanted to see how a warehouse decides which orders go on which van and in what order to deliver them. ShipSmart also let us use every algorithm on a problem that is easy to picture, like loading a van with a weight limit or finding the shortest route through the stops. It felt the most practical of the three, since delivery companies solve these same problems every day.

## 2. Links
- Live app (Streamlit Community Cloud): https://TODO
- GitHub repository: https://github.com/brandondavi/ShipSmart

## 3. Self-check result
![check_project.py result: 8 of 8 parts pass, rules check OK](check_project_screenshot.png)

## 4. Big-O table
Here n is the number of items, V and E are the places and road links in the graph, and m is the pattern length.

| Part | Function | Time complexity | One sentence: why |
|---|---|---|---|
| 1 | build_index | O(n) expected | One pass over the records with an O(1) expected dict lookup for each; a repeated key is also checked against the duplicates list, which is short in our data (1 duplicate in 33 orders) but would add O(d) per repeat if there were d different duplicated keys. |
| 2 | merge_sort | O(n log n) | The list is halved until size 1, which gives about log n levels, and merging all the pieces on one level costs O(n). |
| 2 | lower_bound | O(log n) | Each step compares the middle item and throws away half of the remaining range. |
| 3 | MinHeap.push / pop | O(log n) | The entry bubbles up or down one level at a time and the tree has about log n levels (peek is O(1) because the smallest entry is always at index 0). |
| 4 | greedy_select | O(n log n) | Sorting by value per kg with merge_sort is O(n log n) and the walk that takes items is one O(n) pass. |
| 5 | dp_select | O(n * capacity) | The table has (n + 1) rows and (capacity + 1) columns, each cell is filled in O(1), and the walk back is O(n). |
| 6 | bfs_reachable | O(V + E) | Every place enters the queue at most once and every road link is looked at once from each end. |
| 6 | dijkstra | O((V + E) log V) | Each road link can push one entry on the heap, and every push or pop costs O(log V). |
| 6 | mst_kruskal | O(E log E) | Sorting the links by cost is O(E log E); the union-find checks after that are almost O(1) each. |
| 7 | kmp_search | O(n + m) | Building the failure table is O(m), and the scan never moves backwards in the text so it is O(n). |
| 8 | tour_brute_force | O(n! * n) | There are n! orders of the stops and adding up the cost of one tour is O(n). |
| 8 | tour_heuristic | O(n^2) nearest neighbor, O(n^3) per 2-opt pass | Nearest neighbor scans the unvisited stops for each stop; one 2-opt pass tries O(n^2) segment reversals and we recompute the tour cost in O(n) for each one. |

## 5. Doubling test (Speed report tab)

### Test 1: merge_sort (n = number of items)

| n | seconds | ratio vs previous |
|---|---|---|
| 2000 | 0.00224 | |
| 4000 | 0.00424 | 1.89 |
| 8000 | 0.01094 | 2.58 |
| 16000 | 0.02188 | 2.00 |
| 32000 | 0.03954 | 1.81 |

- What ratio do you see when n doubles? Between 1.8 and 2.6, about 2.1 on average.
- Does it match your Big-O? Yes. For O(n log n), doubling n should give a ratio a little above 2 (about 2.2 at these sizes), not 4 like a quadratic sort. The ratios are not all the same because each run only takes a few milliseconds, so small things like other programs running on the laptop change the timing.

### Test 2: dp_select (n = capacity, with 40 items)

| n (capacity) | seconds | ratio vs previous |
|---|---|---|
| 250 | 0.00044 | |
| 500 | 0.00099 | 2.26 |
| 1000 | 0.00202 | 2.04 |
| 2000 | 0.00440 | 2.18 |
| 4000 | 0.01007 | 2.29 |

- What ratio do you see when n doubles? About 2.0 to 2.3.
- Does it match your Big-O? Yes. The number of items stays at 40 and only the capacity doubles, so O(n * capacity) says the work should double. The ratios are slightly above 2, which is probably because the bigger table takes more memory to create and no longer fits in the CPU cache as well.

## 6. Greedy vs dynamic programming
Setting in the app (Greedy vs DP tab): van weight limit 48 kg, 15 candidates. These are the default sliders.

| | Delivery value | Weight used |
|---|---|---|
| Greedy | 238 | 42 of 48 kg |
| DP | 273 | 48 of 48 kg |

DP is better by 35.

Both methods load the same four orders first: SS-618012 (2 kg, value 37), SS-921057 (5 kg, 57), SS-648395 (8 kg, 60) and SS-570299 (7 kg, 30). That is 22 kg and a value of 184, with 26 kg left.

The next best order by value per kg is SS-474604 (14 kg, value 49, 3.50 per kg), so greedy takes it. After that only 12 kg is left, and the order right behind it, SS-458902 (26 kg, value 89, 3.42 per kg), does not fit anymore. The only thing greedy can still fit is SS-379187 (6 kg, value 5), so it finishes at 238 with 6 kg of the van empty.

DP skips the 14 kg order and takes the 26 kg order instead. It fills the van exactly (22 + 26 = 48 kg) and gets 184 + 89 = 273.

Greedy was worse because it only looks at one order at a time. 3.50 per kg looked better than 3.42 per kg, but taking it blocked a much more valuable order and left space that nothing good could fill. DP compares taking and skipping every order at every capacity, so it finds the combination that uses the space best.

## 7. The NP-hard part
- Up to how many stops does brute force finish in under 5 seconds on your laptop? 10 stops. Times for tour_brute_force on our map: 8 stops 0.03 s, 9 stops 0.34 s, 10 stops 3.3 s, 11 stops 49 s. (The app only runs brute force up to 9 stops.) The heuristic took less than 0.001 s every time, even with all 17 zones.
- In one example, how far was the heuristic from the exact answer? With the stops Downtown Lofts, Harbor Plaza, Lakeview, Eastside Market and Hillcrest, the heuristic route is 96 min and the exact route is 84 min, so the heuristic is 12 min (about 14%) longer. With the 7 default stops both give 94 min.
- In 2-3 sentences: why can't we use brute force for 50 stops? Brute force tries every order, and 50 stops have 50! orders, which is about 3 x 10^64. Our laptop checks about 1 million orders per second (10! orders took 3.3 s), so 50 stops would take around 10^51 years. Each extra stop multiplies the number of orders by the number of stops (going from 10 to 11 stops made it about 15 times slower), so a faster computer does not help, and that is why we use the heuristic for bigger routes.

## 8. Limitations
1. The data is simulated and does not change. There are only 33 orders and 18 places, and the drive times are fixed numbers, so the app does not handle traffic, new orders coming in during the day, or delivery time windows on the route.
2. The planning is simplified. The van loading only looks at weight for one van (not package size or several vans), and for more than 9 stops the route comes from the heuristic, which is fast but not guaranteed to be the shortest (in our example it was 14% longer).

## 9. Contributions
Each student writes 2-3 sentences on what they built and tested.

- Brandon Silva: I wrote parts 1, 2, 3, and 7, which are includes the functions build_index, merge_sort, lower_bound, MinHeap, and the string matching function. I then deployed after the core.py was complete using streamlit.io. I tested the deployed streamlit app to verify the functions worked as intended.
- Quoc Nguyen: I wrote Parts 4, 5 and 6 (greedy_select, dp_select, bfs_reachable, dijkstra and mst_kruskal) and the two tour functions in Part 8, using Brandon's merge_sort and MinHeap inside greedy, Kruskal and Dijkstra. Besides check_project.py, I tested them on random inputs and compared the results with brute-force answers, including empty inputs, unreachable places and ties. I also ran the doubling tests and the greedy vs DP and route comparisons for the report.
