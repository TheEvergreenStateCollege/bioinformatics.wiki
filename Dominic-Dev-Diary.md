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

We still don't have a good way of looking at the tree. debug print is only so good. I think we should prioritize printing the tree in a useful readable way. 