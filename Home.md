Each paragraph containing only a **listof-marker** will be replaced by a list of links pointing to all `span` whose `id` is defined in the **listof-marker**

The syntax for **listof-marker** is:

[[images/listof-marker.png]]

where:

* **prefix** is a string composed of a letter followed by any number of letters, digits, dash or dot.  (i.e. `my-prefix`)
* **sectioning** can be either a **numbered-sectioning** or a **wildcard-sectioning**

[[images/sectioning.png]]

If there is no **sectioning** part, the filter creates a list of links of all span whose identifier is prefixed by `prefix:`

Thus

~~~
<span id="exercise:1">**Exercise 1**</span>

This is the first exercise.

<span id="exercise:2">**Exercise 2**</span>

This is the second exercise.

<span id="exercise:3">**Exercise 3**</span>

{exercise}
~~~

will be rendered as

~~~
<span id="exercise:1">**Exercise 1**</span>

This is the first exercise.

<span id="exercise:2">**Exercise 2**</span>

This is the second exercise.

<span id="exercise:3">**Exercise 3**</span>

-   [Exercise 1](#exercise:1)
-   [Exercise 2](#exercise:2)
-   [Exercise 3](#exercise:3)
~~~

A **numbered-sectioning** part is composed of a list of numbers separated by dots

[[images/numbered-sectioning.png]]

If a **numbered-sectioning** part is set, only spans belonging to that sectioning will be listed.

Thus

~~~
List of exercises for the first section
---------------------------------------

{exercise:1}

List of exercises for the second section
---------------------------------------

{exercise:2}

First Section
=============

<span id="exercise:1">**Exercise 1**</span>

This is the first exercise.

Second Section
=============

<span id="exercise:2">**Exercise 2**</span>

This is the second exercise.

<span id="exercise:3">**Exercise 3**</span>
~~~

will be rendered as

~~~
List of exercises for the first section
---------------------------------------

-   [Exercise 1](#exercise:1)

List of exercises for the second section
----------------------------------------

-   [Exercise 2](#exercise:2)
-   [Exercise 3](#exercise:3)

First Section
=============

<span id="exercise:1">**Exercise 1**</span>

This is the first exercise.

Second Section
==============

<span id="exercise:2">**Exercise 2**</span>

This is the second exercise.

<span id="exercise:3">**Exercise 3**</span>
~~~


If the sectioning part is a **numbered-sectio
Demonstration: Using [pandoc-listof-sample.md] as input gives output files in [pdf], [tex], [html], [epub], [md] and
other formats.

~~~
$ cat pandoc-listof-sample.md
% Sample use of automatic creation of lists
% Ch. Demko <chdemko@gmail.com>
% 04/11/2015

This is the first section
=========================

<span id="exercise:1">**Exercise 1**</span>

This is the first exercise.

<span id="theorem:1">**Theorem 1**</span>

This is the first theorem.

<span id="exercise:2">**Exercise 2**</span>

This is the second exercise.

This is the second section
==========================

<span id="exercise:3">**Exercise 3**</span>

This is the third exercise.

<span id="theorem:2">**Theorem 2**</span>

This is the second theorem.

List of exercices
=================

{exercise}

List of theorems
================

{theorem}

Unchanged
=========

{{theorem}
~~~

Converting the `pandoc-listof-sample.md` file will give:

~~~
This is the first section
=========================

<span id="exercise:1">**Exercise 1**</span>

This is the first exercise.

<span id="theorem:1">**Theorem 1**</span>

This is the first theorem.

<span id="exercise:2">**Exercise 2**</span>

This is the second exercise.

This is the second section
==========================

<span id="exercise:3">**Exercise 3**</span>

This is the third exercise.

<span id="theorem:2">**Theorem 2**</span>

This is the second theorem.

List of exercices
=================

-   [Exercise 1](#exercise:1)
-   [Exercise 2](#exercise:2)
-   [Exercise 3](#exercise:3)

List of theorems
================

-   [Theorem 1](#theorem:1)
-   [Theorem 2](#theorem:2)

Unchanged
=========

{theorem}
~~~

This filter can be combined with [pandoc-numbering](https://github.com/chdemko/pandoc-numbering):

~~~
$ cat pandoc-numbering-listof-sample.md
% Sample use of automatic creation of lists
% Ch. Demko <chdemko@gmail.com>
% 04/11/2015

This is the first section
=========================

Exercise #

This is the first exercise.

Theorem #

This is the first theorem.

Exercise #

This is the second exercise.

This is the second section
==========================

Exercise #

This is the third exercise.

Theorem #

This is the second theorem.

List of exercices
=================

{exercise}

List of theorems
================

{theorem}

Unchanged
=========

{{theorem}

Exercise ##
~~~

Converting the `pandoc-numbering-listof-sample.md` file will give:

~~~
$ pandoc \
> --filter pandoc-numbering \
> --filter pandoc-listof \
> pandoc-numbering-listof-sample.md -t markdown
This is the first section
=========================

<span id="exercise:1">**Exercise 1**</span>

This is the first exercise.

<span id="theorem:1">**Theorem 1**</span>

This is the first theorem.

<span id="exercise:2">**Exercise 2**</span>

This is the second exercise.

This is the second section
==========================

<span id="exercise:3">**Exercise 3**</span>

This is the third exercise.

<span id="theorem:2">**Theorem 2**</span>

This is the second theorem.

List of exercices
=================

-   [Exercise 1](#exercise:1)
-   [Exercise 2](#exercise:2)
-   [Exercise 3](#exercise:3)

List of theorems
================

-   [Theorem 1](#theorem:1)
-   [Theorem 2](#theorem:2)

Unchanged
=========

{theorem}

Exercise \#
~~~

This version of pandoc-listof was tested using pandoc 1.15.1 and pandoc 1.16 and is known to work under linux, Mac OS X and Windows.

[pandoc]: http://pandoc.org/
[pandoc-listof-sample.md]: https://raw.githubusercontent.com/chdemko/pandoc-listof/master/pandoc-listof-sample.md

