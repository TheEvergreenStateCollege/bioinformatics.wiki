## 2024-4 the week of the 8th

Explored further the prospects of suffix trees, I am now very convinced they will be helpful. 
Trying to figure out how to structure large programs in rust so that were not constantly tripping over our own feet as we work. 
Also just, rust in general. No easy feat.

A lot to work out still. Grasp of the paper were working off of still isn't totally clear. Its funny at least (sometimes) but it is very dense. 

## 2024-5 week of the 6th

oof that is a lot of missing notes because we probably all did this like once, except Taylor I bet. 

Anyways. 

We have done a lot. sense then, we have made suffix trees work in rust. I set up a lot of the foundation for that. Spent a few hours with Gavin going over rust in the last couple of weeks. Taylor Cassidy Gavin and myself have spent several hours working together to make the suffix tree work. I would need to think about how long that's been. I found a very simple implementation that we have been converting to rust. Again, no easy feat. 

This week in particular we all sat down Tuesday from 10:00 to 1:00 getting to about 70ish percent completion of suffix trees and it sounds like Gavin and Taylor finished it mostly it up yesterday. 

Still needs some tweaking though. not 100%. seems pretty well covered though so I don't know what were going to do next.

## 2024-5 week of the 13th

been tweaking the find function for the suffix tree. A little hard to do while testing the suffix tree. Currently we don't have a way to check if a letter is in the alphabet easily. I think we should replace the alphabet and lookup table with a simple hash table  and push keys like "letter of alphabet" and a counter for how large the alphabet is. Also going to be a little clearer. Thought not quite as fast as the lookup table I suppose.

The lookup table currently has things set to zero as a place holder and we just "don't call it if the character isn't there" and that's going to be misused. It almost already was. If we set things to none I think that will be better but then it needs a check to see if were looking for something that isn't in the size of the lookup table. So, using a hash table sounds way easier. 

spent a good three hours checking C++ weirdness in Gavin's refactoring to find that nothing was wrong. Fun.

## 2024-5 week of the 20th

With our new memory concerns I have spent time implimenting a smaller vector so that we can try and save on memory space. Sense our Alphabet wont be larger then 4, (8 if you include uppercase, ( if you include N and 10 if lowercase N could mean anything) 4 bytes is all thats needed for size and len of a vector. rusts smallest is u8 (obvi because smaller then a byte wont work for x86) Currently working on impl two u8 but I want to eventually use the top half of one u8 for capacity, and the bottom for size sense a max value of 15 is enough for us. 

This will effect our test cases though. But as it stands. a full u8 is sufficient for a normal alpha numeric alphabet. 

Its about half way done. 

To elaborate on the memory issue. We made it about 8ish % through our transcriptom before Gavin ran out of memory on his computer. This I think is due to us identifying suffix links but not removing redundant nodes. 

![image](https://github.com/TheEvergreenStateCollege/smarty-plants/assets/55217680/6c7e4611-fa5c-4676-b45f-b828928af50c)
Here we see that any time we have a repeating string more then 4, we should only need 3 nodes for that section. But it will create n-3 more nodes then needed where n is the amount of a repeating character.

If we cant identify the correct way to resolve this I think we can add a bit more data to handle information for an allowed amount of self referencing. But I am unsure yet. I'm tempted to email this Esko dude to see if he can shine a light on when suffix links should be getting deleted. As his email does just.. exist, on the internet. 

To speak more on suffix links, I think the following snippet from the ukkonens visualizer has a good bredth of test cases
![image](https://github.com/TheEvergreenStateCollege/smarty-plants/assets/55217680/86d9c308-cf71-48c0-9aa8-b8396d52a45f)
I think this enphisizes that we point up the tree, across and down, across and up. I don't think we ever would have a case for just pointing down the tree, that wouldn't make sense. This test case also shows that they can chain. 

That test case was actually I typo I meant to type ecaaaabdcaaaabpcaaaab not ecaaabdcaaabpcaaaaab But both are worth looking at I think. 
![image](https://github.com/TheEvergreenStateCollege/smarty-plants/assets/55217680/e685f6ea-0727-4e90-9c2c-6999d2539f8d)



Worth noting that the visualizer while good, we are unsure how correct this is. 

## 2024-5 week of the 27th

I helped Cassidy work out the logic for edit distance a bit. But that's not a huge deal. I ended up Emailing Esko Ukkonen himself and was able to gleam that our suffix tree is building correctly. That suffix links are just for creation. I still think theirs some good stuff to be done with them in reducing repeating characters. But, we will see. 

I think now its just a matter of managing our memory.

## 2024-8 week of the 2nd

Been a bit. 

So, I started doing some work on getting a C++ slice of the project cut out. Used my old Makefile template. Needs work but it will do the job. I want to start thinking of how to do good testing integration within make. like "make tests" would be really neat. and maybe good to figure out sooner rather then later. So I think I want to put some brain power into that. Might be what I do today (Friday). 

I want to explore the possibility of using godot to visualize the suffix tree as with game objects and a really loose renderer we can probably use neat tech like LOD to be able to have a good demonstration of data AND be able to have it load memory effectively. I am sure React can do some cool things but I wouldn't know. I see that this is maybe a "everything is a nail" because I have a hammer but sense godot can output WASM that could be a very effective way of doing this. That's Rain territory and I don't wanna step on toes so Ill pitch it and move on.

add gdb to makefile?

I still feel like it would be worth our time to try to migrate code to C++ entirely just for the memory ~~errors~~ shenanigan. But sense were doing some outsourcing through bug bounties and HOPEFULLY we can get a skilled rust programmers to give us some help... I am thinking I can write a c++ data structure that someone can convert to rust and edit the existing rust impl. 

It has been months now and we have yet to get rust to interact with a database meaningfully. Frankly, I am unsure how to make it work with the rust impl being held in an array with indexing and not raw pointers. That array cannot shrink and you can't place other things in that slot. Maybe we could add a node id and have a look up table to manage indexing and memory loading. 


Doms time Tracker:
+1 Thursday 
+3 friday

* *Paul: and +2 hours on Tuesday for Smarty Plants meeting and screenshare.*
* *6 hours for week of Saturday 7/27 to Friday 8/2*
* *Thank you for your help with Smarty Plants*

## 2024-8 week of the 12th

Ok not much got done last week so lets get something done this week. I'm going to start implementing the linking abstraction so we can reuse memory without garbaling the suffix tree by adding a unique identifier. 

I also think its worthy of my time to try and trim redundant and useless branches. So I might bring that up in the meeting today. 
I know there are lingering branches from me that should probably go away so. At the very least I can do that. 

Spent a good two hours talking to ricards and I think that will now go on OK. So that's great. set up some discreet tasks and that should help. 

Starting loader. I think it makes the most sense to be able to drop it in place of the vector and do things that way with generics. I think that can work with minimal change to the existing rust code as that is probably a good thing. Starting to write it generic in case nodes change, or if we need a u32.. and now im wondering if I can change out the functions they call for loading and unloading the same way, generically. So I am going to go read up on function pointers in rust and see what I can work out. 

The suffix tree re write includes a mechanism for reusing nodes instead of deallocating them. This probably causes a wrinkle with my plans as that means nodes are not strictly self contained. *sigh*. Also the code inst commented well. So. I am going to go through and see whats happening. `empty_node_indicies` is the culprit in question. 

Well. the function, `fn delete_children(&mut self, node: usize)` is the only place where things get pushed onto `empty_node_indicies` isn't used. SO. this is dead code and thus a non problem that is simply taking up cycles.. We should strip that out. 

Closures are NOT even KINDA lambdas. because rust and its borrow checker. yay..

what does that mean? it means the loader cannot accept two functions it needs to be one object. I think. Which is sad. Because function pointers are awesome. Rust just makes them less so. So now we need to add a new trait to force the implementation for loading and unloading. that way the borrow checker is ok and we only have one owner of this thing. But now... I think the thing Paul is working on gets more complicated. Because it needs to be initialized somewhere, and used here. Thus needs to be an object. But I think that can be handled ok if this is the only borrow? Its so hard to tell with rust.

Doms time tracker:
Monday: +3 
Friday +4

## 2024-8 week of the 19th

Worked out some rust quirks Always fun. Made a list of functions that suffix_tree uses in vectors. I am curious to see how I end up doing iterators. But I think It should be fairly manageable. I worked out some better naming convention because it was a little sloppy before. I feel better about that. Now I'm making a test Store (the trait for load and unload). Its difficult to identify how the suffix tree uses the container. I am unsure I have identified all places the index becomes id. I think its done purely through `nodes.len()` but I am unsure. Not easy to parse. Juggling rust is tricky.

I don't know a good way to keep access time to know what to offload. It doesn't need to be super precise. So we don't want real time. A counter would need top increase every time something is accessed which is going to get big at this kind of scale. With this many elements, its not insignificant data. Which leaves me with thinking we want some sort of rotery queue type of system. I am going to start by looking at Least recently used (LRU) and see if I can make something that makes sense. The issue is that we probably want it to be sections of the tree that occur later. as early portions are dis-proportionally accessed more.

also I need to change the interface to allow for singular nodes and an array of them. That's a pretty obvious change to make. 

Tuesday: I don't know when the meeting stopped but I am now stopping at 6pm

**From Paul, about Dom's hours for 2024-08-17 to 2024-08-23:
* +1 hours on Tuesday for Smarty Plants meeting and screenshare, ended at 11am. If you worked continuously after that, it's another 7 hours.
* +1.5 hours on Friday
* +8.5 hours total recorded to Gusto.
* Thank you for your help with Smarty Plants


## 2024-8 week of the 26th

Spent a good 2 hours trying to figure out why Ricards repo is copying the data file in git lfs and its not doing that. SO. That is fun. lfs is used correctly. I do not know what occurred live in the meeting Tuesday. 

* *From Paul: 2h here, 0.75h Tuesday meeting, 1.5h Friday meeting = 4.25h total*
* *Don't forget to work on your memory store, let's come up with some unit tests for it to firm up the interface*
* Thank you for your help with Smarty Plants

## 2024-9 week of the 2nd

Did a good deal of work on store today. Realized I was doing some stupid things. I wanted to try and abstract the behavior of how to keep track of what data needs to be removed but I couldn't work out a good interface. I'm not giving up on it. I just think that the actual info of what data was used last needs to exist in the loader intrinsically. I thought a double ended queue might work but realized its just going to create way too much overhead. So I am opting for wrapping our data in a structure and letting it deal with what last recently used can mean. 

I also started stylizing the code how I would normally as I think that helps me think. I like using some big ol buffers to try to structure code and comments. We never really established a style guide and I sorta wish we did but that means no one can stop me. Though I should make some that are rust document generation compliant. These are Doxygen, and not used so very well. 

Thinking about the nature of the problem, I suspect that the best way to shave the tree down is going to require access to the tree itself.
You know those sound bar animated things where there are a bunch of bars and as different tones (or something) play it pushed this little tabs upwards and it hangs there for a bit? I think That's how this needs to work.



Thursday + 8 hours.

* *From Paul: I'm going to record 2h here for now, 1h for the last meeting and 1h for work on the memory store*
* 8h is a lot of time to record without pushing any code or documenting what you mean above with diagrams or pseudocode.
* Thank you for your help with Smarty Plants

## 2024-9 week of the 9th

I spent a lot of Monday and Wednesday trying working out how to make this work. I am not going to try to figure out how long because acording to the above it matters not. I feel as though the load container is a bit of a dead end idea. I cannot find a good way to have an array with effective least recently used information for a tree that is not a binary tree. I think our current suffix tree is just larger then it has to be. But I do not know how to make it smaller in rust. I think this absolutely needs to be done with pointers. Working around the borrow checker is killing the project and all progress dramatically. If the suffix tree was done with pointers instead of array index then we don't even need this layer of abstraction to offload memory, we can just delete nodes. Saving us a ton of memory and not cutting down the amount of the tree we can store in memory almost in half. Then we don't need to be fighting the operating systems ability to page. We could create a custom allocator if it was really a problem to allocate nodes one at a time. Which would be a great place for Gavin's idea of recycling nodes to live. The string itself, can be shrunk by a factor of 4 with a proper struct to fit our data. There is still overhead in byte vector that we could get rid of with bit masks but the way rust wants to organize data disallows for that.

Nothing was committed because commits are suppose to be for discrete stages of successful change and attempt after attempt fails to pass the borrow checker. I'm not saying this isn't possible to implement in rust I am sure it is but not without use of advanced features and a deep understanding of the language no one on the project has had. Maybe things will make sense tomorrow. 


* *From Paul: It's not that the time reported doesn't matter, it's just that it should be tied to documentation and code commits.*
  * I'm delaying the time reported to this week, to encourage you to commit and push to a branch and open a pull request.
  * That's what WIP means, "work-in-progress", teammates seeing it will know it is not ready for review.
* This is a good communication to have as our team culture: I don't think code has to compile or build to commit and push *to a feature branch* . It should commit, build, and pass all tests cleanly to be merged to `main`.
* Please commit and push whatever work you have so that we can help as a team.
  * For example, [this branch we worked on for edit distance](https://github.com/TheEvergreenStateCollege/smarty-plants/pull/15) that did not pass tests, but since it was on a branch, was something Cassidy continued to work on and improve.
* Thank you for your contributions Smarty Plants