# Keyword Co-occurrence Network

IE 6400 Foundations of Data Analytics Engineering, Project 3

## What is this?
A keyword network analysis of 49 journal articles. Each keyword is a node, two
keywords are linked when they appear in the same article, and the weight of the
link is the number of articles they share. I used this network to find the most
central keywords and the pairs that appear together the most.

## What data does it use?
`data/keywords_data.csv`, the keyword dataset provided for the course
([source](https://drive.google.com/file/d/1YJe45YXo0xSkFClGPBhKYLzupFEyGadK/view?usp=sharing)).
It has 66 rows and 13 columns: a Title column and Keyword 1 to Keyword 12.

The rows are not clean, so I cleaned them first:
- I dropped the Title column, because only the keywords are needed.
- I skipped the 17 rows with no keywords (issue dates and blank rows), which
  leaves 49 articles.
- I ignored the 282 empty keyword cells. They are empty because each article
  has a different number of keywords.
- I changed every keyword to lowercase, so the same keyword is always one node.

After cleaning, there are 248 unique keywords.

## How do I run it?
```
pip install -r requirements.txt
jupyter notebook "YukeZhao_Project 3.ipynb"
```
Then Kernel → Restart & Run All. The data is read with the relative path
`data/keywords_data.csv`, so it works the same from a fresh clone.

```
Project 3/
├── data/
│   └── keywords_data.csv        # the dataset
├── YukeZhao_Project 3.ipynb     # all 7 tasks, with explanations
├── Task 2 - Figure 1.png        # figure from the course brief, shown in Task 2
├── report.md                    # one-page summary of findings
├── requirements.txt             # libraries to install
├── README.md
└── .gitignore
```

## How it works
1. **Load the data** with pandas and check its shape and empty cells.
2. **Build the weighted adjacency matrix.** In each article, every pair of
   keywords adds 1 to their cell. In Python `(ml, dl)` and `(dl, ml)` are
   different, but co-occurrence has no direction, so I counted each pair both
   ways and the matrix is symmetric (248 × 248). I checked my function on the
   lecture example first, and it matches the slides (ML-DL weight 3). Instead
   of printing the whole matrix, which is mostly 0s, I listed the 2141
   non-zero pairs, each pair once.
3. **Turn the matrix into a network** with NetworkX: 248 nodes and 2141 edges.
4. **Compute degree and strength.** Degree is the number of different partners
   a keyword has. Strength is the sum of its link weights, so meeting the same
   partner again in another article also counts.
5. **Show the top 10 keywords** by degree and by strength.
6. **Show the top 10 pairs** by weight.
7. **Plot strength against degree**, with a reference line where
   strength = degree (every partner met only once).

## What are the results?
- **Organizational behavior is the most central keyword**, with degree 166 and
  strength 265. The same 10 keywords are in both top 10 lists.
- **The strongest pair** is organizational behavior and organizational
  effectiveness, which appear together in 11 articles. Organizational behavior
  is in 9 of the top 10 pairs.
- **Most keywords meet each partner only once:** 170 of the 248 keywords sit
  on the strength = degree line.
- **Degree and strength go up together** (correlation 0.993), so keywords with
  more partners also have more connections in total.

More details are in `report.md`.

## Limitations
- Similar terms like "management" and "management science" are counted as two
  different keywords.
- 49 articles is a small sample, so the results only describe this dataset.
- Some pairs have the same weight, so the last spots in a top 10 list could
  change with a different sort order.

## Libraries
pandas, networkx and matplotlib, run in Jupyter.
