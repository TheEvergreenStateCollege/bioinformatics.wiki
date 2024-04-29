# Taylor Dev Diary

## Week 5
What I want to do: Continue in helping the team with understand and implement Ukkonen's Algorithm for the Suffix Tree Constructor.

My goal this week is to put 12 hours into Smarty Plants (Outside of meetings/pair programming)




***

***
 
## Week 4
What I want to do: Help the team with understanding and implementing Ukkonen's Algorithm for the Suffix Tree Constructor.

My goal this week is to put 12 hours into Smarty Plants (Outside of meetings/pair programming)

4/22 (4hr)

4/23 (1hr)

4/24 (3hr)

4/25 (4hr)

***

***

## Week 3
What I want to do: Since we're moving to read-alignment it seems, I'll look further into long read alignment algorithms and help with figuring that out. I think the immediate next step specifically is working on getting a suffix tree constructor programmed so we can have an idea of how it'll implement with our read alignment algorithm.

My goal this week is to put 12 hours into Smarty Plants (Outside of meetings/pair programming)

### 4/18 (8hr)

Started working at like 9:30 and stopping as I write this at 5:30. Went to the library and saw Dominic and Gavin and we discussed the papers for Ukkonen's further. 

### 4/17 (5hr)

Spent about 2 hours in the morning then 3 in the afternoon reading the thesis linked below. Also just working to understand both. I think I have a decent understanding of both so far so now just looking at edge case differences between Ukkonen's and McCreight's and seeing if there's any big plus or con to using either.

[Implementation of Suffix Trees Using Two Linear Time Algorithms And Their Application To String Matching](https://favtutor.com/blogs/ukkonen-algorithm-suffix-tree)




### 4/16 (4hr)

Had a good meeting today, I think the plan is to meetup soon (perhaps before Friday?) And we can all pair program with myself focusing on explaining and helping implement the algorithm the best I can. 

Got home from a long day and studied the algorithm further (Ukkonen's), I think it's slowly making more sense. 

I'm mainly using this as my reference in case anyone else is interested.
[Ukkonen's Suffix Tree Algorithm](https://www.baeldung.com/cs/ukkonens-suffix-tree-algorithm)




### 4/15 (4hr)

Spent a lot of time considering our options with Suffix Trees specifically. My understanding so far is that in read alignment the suffix tree will only need to be constructed for the reference genome, given its length is often very large this is where the indexing becomes an important tool. I believe this means also that it’s probably best for us to get a working “Tree constructor” up and running ASAP in Rust so we can know exactly how we’ll use it with our chosen read alignment algorithm.

The most common algorithms seem to be Ukkonen’s and McCreights. The former seems to offer more efficient construction. So, I lean towards that but it’s also substantially more complicated. Additionally I would choose to go with Ukkonen’s as there’s a far larger collection of resources for understanding it compared to McCreight’s. I can spend most of my time this week on learning/implementing this with Dom so that by Friday or in the next week we can have a working suffix tree constructor?

### 4/14 (1hr)

Spent about an hour today reading specifically on suffix trees and posted some questions and comments in the discord along with resources.




***

***


## Week 2
What I want to do: I want to keep studying Rust as I have no background in it. I think I've become the designated maths person, so I want to spend a lot time ensuring I have a solid understanding of De Bruijn graphs to help the team.

My goal this week is to put 12 hours into Smarty Plants.


### 4/5 (3hr)


I spent 3 hours reading up on De Bruijn Graphs as that seems to be what the paper suggests, and sent some ideas to Cassidy and Gavin. This will take some time to implement.

### 4/6 (1hr)

Spent an hour reading the Smarty Plants repo and responding to an issue.

### 4/7 (1hr)

Spent an hour studying Rust 

### 4/8 (4hr)

Spent four hours studying De Bruijn Graphs and Rust.

### 4/10 (4hr)

Spent 2 hours this morning, first looking over graph.rs and what we have so far. I also noted in the discord that we should make sure we can record adjacency matrix for digraphs properly which led to a question regarding if we need to have knowledge of previous nodes. I believe since it's a digraph we only need knowledge of the next node at least for construction. I sent a video in the discord. 

I also reorganized the resources page and added headers for ease of use when navigating. I also added some resources I think the group will find helpful.

Spent 2 additional hours this afternoon continuing my studying and work.

### 4/11 (1hr)

Spent an hour this morning looking into what might be needed from the reads so like I/O. Realized that the FATSFA file has a read id with read={id}. Posted a message in the discord.

### 4/12 (2hr)

I think we had a good meeting this morning. 

Also spent about two hours this afternoon reading about read alignment and suffix trees. I also posed a question to the discord regarding our read lengths and had a small conversation with Dom and Gavin about that. It seems in using read alignment that certain algorithms work better with certain read lengths but I think given our goal to build a more general program it’s perhaps best to just be indifferent towards read lengths and have for now an algorithm that’s decent for either short or long reads so I’ll look more into that this weekend and as a group as we can decide the best path forward with the algorithm.
