# Exercise 1 | Local indexer

Create an local (in memory) retriever by indexing the 'The Little Go Book'.

> Indexing of the whole book might take a while (~1m on old hardware).

> It might be useful to save the store itself to disk (takes up <10MB; ~40 times larger than original book).

Ask the retriever the question:

1.  "do a for loop"

2.  "iterate over array"

<details>
By default indexing will happen per page, meaning results will also show full pages. Is there a way to make more
meaningful text pieces/chunks?
</details>
