---
layout: post
title: "The Many Names of Early Modern Printers: An Algorithmic Approach"
permalink: /printer-names/
image: "assets/2023-03-30-cluster-network/img001.jpg"
excerpt: "How can we identify early modern printers across thousands of variant spellings?"
categories: [machine learning, networks]
tags: [Networks, Digital Humanities, Early English Print]
---

When I founded the [EarlyPrint](https://earlyprint.org/) project, our main focus was making the Early English Books Online – Text Creation Partnership (EEBO-TCP) books - consisting of a vast majority of every text printed in English or in England from 1473 to approximately 1700 - online and searchable. But a crucial part of making this treasure-trove of print history useful was making the metadata searchable in complex ways. This posed major challenges as the EEBO-TCP metadata does not, by and large, parse information into database fields. Instead it is more likely to capture something like the following:

> ¶Imprynted at London, in Flete ſtrete, by Wyllyam Coplande, at the Sygne of the Roſe Garlande.

#### The Problem

This presents two major problems if we are to process this vast amount of data computationally. The immediate one is named entity recognition (NER). Recognizing and tagging names of people, places, and institutions. But a more subtle and persistent challenge remained –  disambiguating the wildly variant early modern spellings presented across the corpus and then resolving them to unique printers.

Suppose we wanted to put together a list of all the books printed by William Caxton. We might start by searching for his name in the bibliographic records of books printed in England in the fifteenth century. But how would we know what to search for? We might find William Caxton, Wyllyam Caxton, or Wylliam Caxston. And what if we wanted to do the same for Wynken de Worde or Richard Pynson? Anyone who has worked with the names of people in the sixteenth and seventeenth centuries will be familiar with the problem. Spelling conventions were sufficiently fluid that even the same person might have his or her name recorded in a bewildering variety of ways. As a fun example, [Shakespeare's name can be found with more than 80 spelling variants](https://www.history.com/articles/10-things-you-didnt-know-about-william-shakespeare).

And spelling variation is only part of the problem. Sometimes we have initials in place of first names. Sometimes we have Latin forms of names, so John might show up as Iohannis. And sometimes the same name was shared by a father and son, both of whom were active in the book trade. In such cases, even if the names are spelled identically, we may need to turn to other clues, such as the dates at which they published books, and, of course, to highly specialized scholarly domain knowledge.

Here, in brief, is the approach I took to the problem. I started with a spreadsheet containing roughly 90,000 names extracted using regular expressions from a large corpus of books printed in England between 1473 and 1700. The task was to identify the unique printers and publishers represented in this list.

What looks like a trivially simple problem actually proves to be extremely complicated. Consider the following very small subset of the names in the spreadsheet.

```text
William Caxton
Wyllyam Caxton
Wylliam Caxston
William Caxton
Wynken de Worde
Winkyn de Word
Wynkin de Word
Richard Pynson
Richard Pinson
Rickard Pinson
```

We can quite easily see that these ten entries refer to three people. But how might we get a computer to do this for 90,000 entries, particularly when we don't know ahead of time how many people are represented in the dataset?

There is another interesting feature to the problem. The clusters we are trying to discover can vary enormously in size. A particularly prolific printer might be represented by many hundreds of entries, while there may be printers who occur only once in the entire corpus. Ideally, we would want an algorithm that can accommodate both.

#### A Little Domain Knowledge

This is where data preprocessing and domain knowledge become very important. Using some techniques I will leave for a later post, I tried to standardize the names as much as possible. Name abbreviations, variants and initials were considered, Latin names were turned into English, and common typographic practices such as using “vv” for “w” were corrected for.

But we are still left with a large number of widely variant names. One fairly natural way to quantify the similarity between two spellings is to use the [Levenshtein distance](https://planetcalc.com/1721/). So, for example, we might say that “round” and “mound” have a distance of 1 because we only need to switch one letter. Similarly, “book” and “back” have a distance of 2. The score is based on the number of substitutions, insertions and deletions required to turn one string into another.

But imagine that we were creating an autocorrect function for typing on a screen. We might want to treat “round” and “found” as more similar than “round” and “mound” because, even though both require the switch of a single letter, “r” and “f” are next to each other on the keyboard while “r” and “m” are rather far apart.

Such algorithms offer a great deal of scope for customization based on the problem we are trying to solve. In our case, we might want to give relatively low costs to substitutions that we know to be common in early modern spelling, such as “u” for “v” and “i” for “j”. I used adjustable weights in the Levenshtein algorithm informed by my earlier study of spelling variation in the period.[^1]

There is, however, a practical problem with computing the distance between every pair of names. Even if we treat the ten names in our little example as a guide to the kind of variation we are dealing with, we can see that we would be doing an enormous amount of unnecessary work comparing, say, William Caxton with Richard Pynson.

With 90,000 entries we would have a distance matrix with well over 8 billion cells and roughly 4 billion distinct pairs of names to compare. Each Levenshtein calculation can be quite time-consuming.

So, I used a fast prescreener to throw out name pairs that weren't viable, reducing the set of pairs requiring a closer look to a few hundred thousand. Only then did I use the more expensive weighted Levenshtein calculation. Thus, a potentially very large number of distance calculations can be avoided by first applying some computationally cheap criteria.

#### Clustering the Names with Networks

One of the difficulties with using an algorithm like K-means for this problem is that we need to specify the number of clusters, K, ahead of time. If we had a bag of M&Ms and knew ahead of time that it consisted only of red, green and blue M&Ms, we could say K = 3 and cluster them. But imagine we have a bag of M&Ms of various colors and we don't know how many colors there are.

Another difficulty is that, while we can compute a distance between any two names, there is no particularly obvious way to represent each name as a vector of features. We could, of course, generate a matrix of pairwise distances and use a clustering algorithm that accepts precomputed distances.

A very simple alternative is to think of the problem in terms of a network. Let each name in our spreadsheet be a node in the network. For any pair of names (p, q) we call an edge generation function e(). This function can use our prescreener and weighted Levenshtein distance to decide whether the two names are sufficiently similar to warrant an edge between them.

Once we have compared the pairs of names, we partition the resulting network into disjoint subnetworks. Each subnetwork gives us a cluster of names.

<figure class="text-center">
  <img src="/assets/2023-03-30-cluster-network/img001.jpg" alt="Three clusters in a network" style="display:block; margin-left:auto; margin-right:auto; max-width:100%;">
  <figcaption class="text-center">Three clusters in a network.</figcaption>
</figure>

The number of subnetworks gives us K, our number of clusters. And since a name need not have an edge to any other name, we can accommodate names that occur only once.

There is an interesting consequence of thinking about the problem this way. Two spellings of a name need not be sufficiently similar to one another by our distance criterion to end up in the same cluster. It is enough that there is a path between them through a series of other spellings. This can be particularly useful when we have a large number of intermediate spelling variants. It also means that a single erroneous edge can bring two otherwise distinct groups of names together, a consideration worth bearing in mind when designing the edge function.

#### The Implementation

The basic algorithm is quite simple.

1. Initialize a graph g with a node for each name in the sample set S.
2. For each pair of names (p, q) in S, call the edge function e(p, q).
3. If e(p, q) is True, add an edge between p and q.
4. Partition the network into connected components.

Let's try it on our ten names using the networkx library in Python.

```python
import networkx as nx

graph = nx.Graph()
graph.add_nodes_from(range(len(samples)))

for i1, s1 in enumerate(samples):
    for i2, s2 in enumerate(samples[:i1]):
        if weighted_levenshtein(s1, s2):
            graph.add_edge(i1, i2)

sub_g = nx.connected_components(graph)

# Let's print out the results
for i, cluster in enumerate(sub_g):
    print(f'Cluster: {i}')
    for item_index in cluster:
        print(f'\t{samples[item_index]}')
```

Here `weighted_levenshtein()` returns True if the pair of names passes our similarity threshold.

This produces the following output.

```text
Cluster: 0
    Wyllyam Caxton
    Wylliam Caxston
    William Caxton
    William Caxton
Cluster: 1
    Winkyn de Word
    Wynkin de Word
    Wynken de Worde
Cluster: 2
    Richard Pinson
    Richard Pynson
    Rickard Pinson
```

The network of ten nodes that is generated has the following structure.

<figure class="text-center">
  <img src="/assets/2023-03-30-cluster-network/cluster.jpg" alt="Network of ten printer names" style="display:block; margin-left:auto; margin-right:auto; max-width:100%;">
  <figcaption class="text-center">The network of ten printer names, grouped into three clusters.</figcaption>
</figure>

Note that even though we are calling the edge function roughly N²/2 times within the loop, the vast majority of these calls can return False very quickly. Only a relatively small number of calls actually have to go through the time-consuming Levenshtein calculation.

If you have some experience with clustering algorithms, you might have noticed that this approach shares a number of characteristics with density based clustering algorithms such as DBSCAN. Neither requires us to specify the number of clusters ahead of time, and both can discover clusters of complex shapes.

A network is, in effect, a representation of a sparse matrix in which non-zero cells indicate edges between nodes. We could therefore construct a sparse matrix of pairwise distances and use an implementation of DBSCAN that accepts precomputed distances. With an appropriate distance threshold and `min_samples` set to 1, we can obtain comparable results.

For my purposes, however, the network representation had the advantage of simplicity. We could build the graph directly as we discovered pairs of sufficiently similar names, with no need to construct a distance matrix.

There are some other useful possibilities here as well. We could record the distance between two spellings as an edge weight, or attach the dates at which the books were printed as properties of the nodes. This might give us a way to return to the problem we encountered at the beginning of the post, where a father and son shared a name and were both active in the book trade.

But more on such possibilities later.

What I find particularly interesting about this little problem is how much of the work of identifying the printers goes into deciding which pairs of names are worth comparing in the first place, and what kinds of spelling differences we should allow for when we compare them. The implementation of the clustering itself is so trivially simple that it could be rewritten without the `networkx` library using Python dictionaries in a few lines of code.

[^1]: Anupam Basu, “‘Ill Shapen Sounds, and False Orthography’: A Computational Approach to Early English Orthographic Variation,” in _New Technologies in Medieval and Renaissance Studies_, ed. Laura Estill, Michael Ullyot, and Dianne Jackaki (Arizona Center for Medieval and Renaissance Studies and Iter, 2016), 167–200.
