# Project 3 Report: Keyword Co-occurrence Network

IE 6400 Foundations of Data Analytics Engineering, Project 3

## Question
The goal of this project is to find out which keywords are the most important
in this set of journal articles, and which keywords are often used together in
the same article.

## Data
The dataset has 66 rows, and each row has an article title and up to 12
keywords. When I first printed the data, I noticed that some rows are issue
dates or blank rows, not articles, and that the keywords are in a mix of
different cases. So I removed those 17 rows and changed all keywords into
lowercase, which left 49 articles and 248 different keywords.

## Method
I turned the keywords into a network. Each keyword is one point in the network,
and two keywords are connected when they appear in the same article. The number
of articles two keywords share is the weight of their connection. Before using
the real data, I double checked my method on the lecture example and verified
that it gives the same answers as the slides.

Then I measured two things for each keyword:
- **Degree:** the number of different keywords it is connected to.
- **Strength:** the total number of times it appears together with other
  keywords, so meeting the same keyword again in a different article also
  counts.

## Results
**1. Organizational behavior is the most central keyword.** It is connected to
166 different keywords, while the second one, organizational effectiveness, is
connected to 104. The other top keywords are also about how organizations work,
which means this set of articles mainly focuses on organizations and
management, and organizational behavior is the keyword that links the other
topics together.

| Keyword | Degree | Strength |
|---|---|---|
| organizational behavior | 166 | 265 |
| organizational effectiveness | 104 | 144 |
| management science | 102 | 136 |
| personnel management | 93 | 126 |
| decision making | 90 | 112 |

**2. Organizational behavior is in almost all of the strongest pairs.** It is
in 9 of the top 10 pairs. It appears together with organizational effectiveness
in 11 articles, with organizational structure in 9 articles, and with personnel
management in 8 articles. This means that when these articles study how people
behave in organizations, they often look at it together with how well the
organization performs and how it is structured.

**3. Most keywords only meet each partner once.** In the strength vs degree
plot, I added a reference line where strength equals degree, which means every
partner is met only once. 170 of the 248 keywords are on the line, so most
keywords never appear with the same keyword twice, and each of their
connections comes from only one article.

**4. The most connected keywords repeat their partners the most.**
Organizational behavior has a strength of 265 but a degree of 166, which means
99 of its connections are repeat meetings in different articles. Degree and
strength are almost perfectly correlated (0.993), which means they go up
together: a keyword with more partners also has more connections in total. This
is also why the same 10 keywords are in both top 10 lists. The only change is
at the bottom: corporate governance moves up from 10th by degree to 8th by
strength, because it meets the same partners in several articles.

## Conclusion
Overall, this set of articles has a clear core topic, organizational behavior,
together with a small group of related management topics such as
organizational effectiveness, organizational structure and personnel
management. These keywords appear together again and again, while most other
keywords only show up with each partner once.

## Limitations
- Similar terms like "management" and "management science" are counted as two
  different keywords, so one topic can be split into two.
- 49 articles from six issues is a small sample, so the results only describe
  this dataset, not the whole field.
- Some pairs have the same weight, so the last spots in the top 10 lists could
  change with a different sort order.
