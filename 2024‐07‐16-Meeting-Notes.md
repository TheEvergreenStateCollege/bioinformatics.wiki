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