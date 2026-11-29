# Keyword Co-occurrence Network

IE 6400 Foundations of Data Analytics Engineering, Project 3

## What is this?
This project is a keyword network analysis of 49 journal articles. I turned the
keywords into a weighted network: each keyword is a node, two keywords are
linked if they appear in the same article, and the weight of the link is the
number of articles the two keywords share. With this network, I computed the
degree and strength of every keyword to find out which keywords are the most
central, and which pairs of keywords appear together the most.

## Data
`data/keywords_data.csv`, the dataset provided for the course
([source](https://drive.google.com/file/d/1YJe45YXo0xSkFClGPBhKYLzupFEyGadK/view?usp=sharing)).

The file is 66 rows × 13 columns: a Title column and the columns Keyword 1 to
Keyword 12. When I first printed the data, I noticed three things I had to
handle before building anything:

- **Not every row is an article.** 6 rows are issue dates (like Feb/03) and
  11 rows are blank separators. These 17 rows have no keywords, so I
  skipped them, which leaves 49 articles.
- **Many keyword cells are empty.** 282 keyword cells are empty, because not
  every article uses all 12 keyword columns. I kept only the cells that hold
  a keyword.
- **Keywords are in mixed case**, for example `ORGANIZATIONAL behavior`. I
  changed every keyword to lowercase so the same keyword is always counted as
  one node. After cleaning, there are 248 unique keywords.

## How to run
```
pip install -r requirements.txt
jupyter notebook "YukeZhao_Project 3.ipynb"
```
Then Kernel → Restart & Run All. The notebook reads the data with the relative
path `data/keywords_data.csv`, so it runs the same way from a fresh clone of
this repo.

## Repository structure
```
Project 3/
├── data/
│   └── keywords_data.csv        # the dataset
├── YukeZhao_Project 3.ipynb     # all 7 tasks, with explanations
├── requirements.txt             # libraries to install
├── report.md                    # one-page summary of findings
├── README.md
└── .gitignore
```

## My approach, step by step
For every step, I printed a check right after the code to make sure the result
was what I expected before moving on. The notebook has a markdown explanation
above each task and comments on the reasoning inside the code.

**Task 1: Load the data.** I loaded the CSV with pandas and checked the shape
(66, 13) and the number of empty keyword cells (282). `df.head()` showed the
date rows, blank rows and mixed case described above.

**Task 2: Build the weighted adjacency matrix**, in four steps:
1. *Extract the keywords.* I removed the Title column and turned each row into
   a list. For each row, I kept the keywords that are not missing
   (`pd.notna()`), changed them to lowercase, and skipped rows with no
   keywords. The result, `papers`, is a list of 49 lists, one per article.
2. *Count the pairs.* The `build_adjacency_matrix` function counts every pair
   of keywords in a nested dictionary, `defaultdict(Counter)`, the same
   structure as the bigram model from the Module 10 in-class code. A nested
   loop where `j` always starts after `i` (from the Module 11 lab) visits each
   pair in an article once. Since co-occurrence has no direction, I counted
   each pair both ways, so the matrix comes out symmetric. Pairs that never
   appear together are filled with 0, and the rows and columns are sorted in
   alphabetical order.
3. *Double check the function on the lecture example.* Before using the real
   data, I ran the function on the 7-paper example from the lecture, where the
   answers are already known. It gives the same numbers as the slides:
   ML-DL weight 3, ML strength 7 and ML degree 4.
4. *Build the real matrix.* The matrix for the 49 articles is 248 × 248, and
   it is symmetric (it equals its own transpose).

**Task 3: Turn the matrix into a network.** I used NetworkX to create a graph,
added the 248 keywords as nodes, and then added an edge for every non-zero
cell, with the cell's value as the weight. I read only the upper triangle of
the matrix, because the lower half repeats it and each pair should be added
once. The graph has 248 nodes and 2,141 edges. A pair that appears in several
articles is still one edge: the repeats raise the weight of that edge instead
of adding a new one.

**Task 4: Compute degree and strength.**
- **Degree** is the number of different keywords a keyword is linked to. A new
  partner adds 1, and meeting the same partner again in another article adds
  nothing.
- **Strength** is the sum of the weights of those links, so every article in
  which two keywords appear together adds 1, repeat meetings included.

Since every weight is at least 1, strength is always equal to or higher than
degree. To double check, I compared both numbers with the matrix: every
keyword's degree equals the number of non-zero cells in its row, and every
keyword's strength equals its row sum.

**Task 5: Top 10 keywords.** I sorted the degree and strength table twice,
once by degree and once by strength, and kept the first 10 rows of each.

**Task 6: Top 10 pairs.** I listed every edge with its weight, put the edges in
a DataFrame, sorted it by weight and kept the first 10 rows.

**Task 7: Plot strength against degree.** I made a scatterplot with degree on
the x axis and strength on the y axis, and added a dashed reference line where
strength = degree. This line is the baseline where a keyword meets every
partner only once. No dot can fall below it, and the height of a dot above it
is the number of repeat meetings. The line ends at the maximum degree, 166, so
it reaches the rightmost dot.

## Results
**Most central keywords.** Organizational behavior leads both lists, with
degree 166 and strength 265. The same 10 keywords are in both top 10 lists, and
only the bottom of the lists changes order: corporate governance moves up from
10th by degree to 8th by strength because it meets the same partners in several
articles, and strategic planning drops from 8th to 10th.

**Strongest pairs.** The heaviest pair is organizational behavior and
organizational effectiveness, which appear together in 11 articles, and
organizational behavior is in 9 of the top 10 pairs. The last two spots in the
top 10 have weight 5, the lowest weight in the list.

**Strength vs degree.**
- 170 of the 248 keywords sit exactly on the reference line, so most keywords
  never meet the same partner twice.
- The hubs sit furthest above the line. Organizational behavior is 99 above it
  (265 - 166), which means 99 repeat meetings in different articles.
- Degree and strength are almost perfectly correlated (0.993), so the keywords
  with the most partners also have the most connections overall.

## Limitations
- Keywords are matched exactly as written after lowercasing, so related terms
  such as "management" and "management science" stay separate nodes.
- The data covers 49 articles from six issues, so the results describe this
  sample, not the whole field.
- When pairs have the same weight, their order comes from the sort, so the
  last spots of a top 10 list can change if other pairs share that weight.

## Libraries
pandas, networkx and matplotlib, run in Jupyter (tested with Python 3.13,
pandas 2.2, networkx 3.4 and matplotlib 3.10).
