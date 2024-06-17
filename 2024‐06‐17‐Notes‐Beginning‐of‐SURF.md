# 2024-06-17
Research Project Overview and Notes

Monday, Beginning of the Summer Undergraduate Research Fellowship.

## Meeting Times

## SURF Schedule and Deliverables

### Deliverables

* Research poster
* Presentation at SURF Gathering in Fall 2024
* Dates for above

We'll update these as we learn more from the SURF Kickoff.

## Sub-Projects

The following are the major directions of the Smarty Plants project as identified by teammates.

1. Web visualizer (NodeJS, Typescript, Next.js, Postgres)
2. Database and data schema to persist suffix trees (Rust , C++ , Postgres)
3. Read alignment by building a complete suffix tree from transcriptome (Rust)
   3a. Parallelizing read alignments
   3b. Merging suffix trees
4. Validating properties of suffix trees, theory and code (math, C++)
5. Suffix tree compression by linking to duplicate sub-trees (Rust / C++ / Postgres
6. Sequencing from reads (de novo assembly) with graphs and Euler paths (C++)
7. Hello Smarty Plants, a gentle on-boarding tutorial for the curious new researcher (Markdown, Youtube)

## 1. Web Visualizer

Technologies: NodeJS, Typescript, Next.js, React, SVG / Canvas / WebGL

Currently bio-informatics software, especially those that use high-performance computing techniques
like GPU hardware acceleration, run on the command-line and serve as a barrier to collaboration to
biologists with domain expertise to interpret the computation results. The Web Visualizer Sub-Project
aims to provide a publicly hosted graphical interface to two initial audiences:

* developers who want to better understand, debug, and optimize
  * they will want to see intermediate Smarty Plants data structures
* biologists, DSA students, and the Evergreen community at the end of the summer who are curious about Smarty Plants
  * they will want to see more biological results such as number of reads aligned below x% error

The Web Visualizer will use the techniques of web engineering including a client/server architecture
where the API server (server-side) is backed by a Postgres database and formats data for graphical rendering in the user's
web browser (client-side).

To visualize suffix trees we can build upon, with proper credits,
[this suffix tree and Ukkonen's algorithm visualizer](https://github.com/brenden/ukkonen-animation) by Brendan ,
which is also an opportunity to learn Elm.

It depends on Sub-Project #2: The Database and Data Schema.

## 2. Database and Data Schema

Relational databases such as Postgres define a schema in terms of tables with keys that
model relations by indexing into each others row IDs (foreign keys).

An example of modeling the following suffix tree in a data schema is:

<img width="450" alt="image" src="https://github.com/TheEvergreenStateCollege/smarty-plants/assets/148553/c94a9415-e4df-47fe-ab79-61d10d78af9d">

### Table: NodeChildren

| Node Id | Child Id | Edge String |
| ------- | -------- | ----------- |
| 0       | 6        | `$`         |
| 0       | 3        | `a`         |
| 0       | 2        | `bac$`      |
| 0       | 5        | `c$`        |
| 3       | 1        | `bac$`      |
| 3       | 4        | `c$`        |

