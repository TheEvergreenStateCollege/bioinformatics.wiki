# 2024-07-16 Tuesday Meeting

Dominic and Paul

Revisit the suffix tree and suffix link compression idea from Taylor and Paul's discussion last time.

From the notes, it still looks possible.

We weren't able to to find a counterexample last time.

Another idea for suffix tree compression
* Construct in memory as far as possible
* [Monitor free system memory ](https://github.com/TheEvergreenStateCollege/smarty-plants/issues/29)
* When it is low, begin selecting *something* to write into db
  * What is this *something*? Suffix linked subtrees?

Updating a suffix tree in DB appear expensive, which is the task as stated in [#31](https://github.com/TheEvergreenStateCollege/smarty-plants/issues/31)

If we separate an "in-memory" and a "in-database" portions of the tree, how do we demarcate the two?

Updating the in-memory tree, we've already been doing.

Can we defer operations to "in-database" part, and apply them in batch if we ever need to query this subtree again in the future?

Like journaled filesystems, ext2, ext3, ext4 .

