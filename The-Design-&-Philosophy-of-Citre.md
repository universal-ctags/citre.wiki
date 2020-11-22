# The goal of Citre

Citre tries to become the most advanced ctags frontend for text editor, and I think this is very likely to come true.

Nowdays there are "intelligent" code analyzing tools, and ctags is considered to be an old technology. But as we'll discuss below, ctags actually has many strengths over those modern tools. Citre will be designed to give full play to them.

# Ctags: Intelligence vs. Fuzzy

There are 2 kinds of source code indexing tools. Some tries to be intelligent. They can "understand" the code (e.g. they can get the AST), so they do things accurately (e.g. auto-complete the methods of the correct class). Typical examples include rtags and language servers.

Others are kind of "fuzzy". We are talking about ctags here. It doesn't try to fully understand the code, instead it scans the code and extract definitions based on incomplete rules. Client tools based on ctags could try to be intelligent, but that will never be on par with the first kind.

Since Citre is built on ctags, we want to find out the strengths of ctags over "intelligent" tools, and let Citre give full play to them.

First we have some obvious ones. Since ctags doesn't run a daemon and consistently parse/compile your code, it's much more energy saving and usable for large projects. The fact that ctags doesn't understand the AST can also become useful sometimes, e.g. it's far more tolerant to syntax errors, so it's likely to work on files that's being edited. Another example is you may want to jump into an `#if 0` or `#if DEBUG` block in some C code. A tool that understands the syntax would just ignore them.

But from the perspective of Citre, we are looking for something more fundamental or essential, that decides what should a frontend of a ctags works, and how people should use it. The result of my investigation on this is: ctags is hackable, and ctags works for multi-language projects.

## Ctags is hackable

Ctags could be easily extended to tag definitions in DSL code. One way of doing this is through regex. A "real world" example is in `ctags/Tmain/nested-subparsers.d/event.ctags`:

```
--langdef=Event{base=C}
--kinddef-Event=e,event,events
--regex-Event=/DEFINE_EVENT\((.*)\);/\1/e/)
```

It introduces `event` kind. I don't know this well, but it's a macro in the Linux Kernel. The point is when using `DEFINE_EVENT`, the programmer thinks about define an `event`, rather than what the macro is eventually expanded into. This is even better than intelligent tools because although they know the AST, they have no concept of a kind that only exists in the programmer's mind.

We have more examples. [lw_oopc](https://github.com/Akagi201/lw_oopc) is a set of macros that brings OOP concepts like class and interface to C. [Cello](http://libcello.org/) goes even crazier. In DSL-heavy codes (that based on similar libraries), only ctags (with extensions using rege) could produce not-so-bad indexing. This is more true for Lisp (with real macros) and other languages that have meta-programming ability.

A ctags frontend needs to work well with such usage, and this contradicts with being intelligent. For example, when filling the arguments of a function, we could check it's signature, and only provides variables and functions that has the "right" type for auto-completion, but what if the user wants to put an "event" here (which is some variable with the proper type under the hood)? The signature won't tell you about this usage. Similar difficulties happen more with DSL-heavier codes.

What we need to put in mind is: When a user defines a new kind for some code, they expects to auto-complete it when needed, *without further configuration*, or they will be mad at Citre, like "I've spent my time hacking ctags to tag a new kind, and Citre just throw those tags away?". The same for finding definitions: If we judge the kind of the thing under point, based on its context, we will miss the situation where it's a user-defined kind of thing.

## Ctags works for multi-language projects

This is simple: Most "go to definition" tools using tags files simply search for tags by their names, and don't restrict the language, so for example, you can jump to the implementation of a function in another language. This may be a more common situation than you thought. e.g., don't you want to jump to the definition of a function from the documentation (which is written in some markup language)?

Intelligent tools could hardly do this. Maybe they could take you to the layer of glue code, but no further, since it only understands one language. You have to grep by yourself from here. With Citre, we want to jump directly between languages.

And, this means it's harder (and more meaningless) to provide language specific support. For example, Even if Citre supports C and Python respectively, which means it could (intelligently) filter C tags when in C code, and Python tags when in Python code, it's useless when jumping from Python to C, since you are in the context of Python, you can't filter the C tags based on the context.

I'd like to look into these to understand multi-language programming more:

- [swig](http://www.swig.org)
- [pybind11](https://github.com/pybind/pybind11)
- [ffi](https://en.wikipedia.org/wiki/Foreign_function_interface)
- [Calling C/Fortran functions from Julia](https://docs.julialang.org/en/v1/manual/calling-c-and-fortran-code/)
- [PyCall.jl](https://github.com/JuliaPy/PyCall.jl)
- [Nim Backend Integrationn](https://nim-lang.org/docs/backends.html)
- The HTML/CSS/JavaScript thing.

# The UI design: filter by user is the right way

So basically, we give up understanding the code by context, as it contradicts with the strengths of ctags, which is discussed above. Rather, I want to take this approach, for both auto-completion and finding definitions:

1. Citre filters and sorts the tags by absolute minimum conditions. This means we try to offer good enough results, but it should never contradicts with the 2 strengths of ctags.
2. The user further filters by inputting things. Then there's few left, so the user could pick one.

1 is required by the nature of ctags, and 2 is necessary for offering a small amount of tags to complete with or jump to. In other words, *logically, this is what a "ctags frontend done right" should be*.

## Filtering by Citre

For auto-completion, I think it's safe to restrict the scope of languages. For example, we can filter C/C++ tags when completing C code (since the header files are counted as C++ codes). Multi-language programming shouldn't be a problem since even in this situation, all symbols you need should exist at least in a wrapper written in current language..

As long as we can restrict the languages, we could adopt language specific rules. For example, in C we could complete the symbols that are:

- In the scope of this file.
- In the scope of current function.
- In the headers included.
- In the parameters of current function.

Even with user-defined kinds, the scope rule of a language wouldn't change. So these rules should work well.

For finding definitions, considering the requirement of multi-language programming, I think the only thing we can do is matching the tag name. This won't be too bad since even in languages with namespace and supporting polymorphism, it's not likely that a symbol will be defined for a hundred times. And, don't forget we could sort other than filter. We could make a guess of what the user may want (preferably using the language+scope rules discussed above, to reduce the work amount of supporting a language), but then we just put them on top of the list, rather than deprecate other results.

## Filtering by the user

Then the results could be further filtered by user input. Here's an example I have in mind:

```
kind;^member$ kind;^macro$ input;.c$ something
```

This searches the tags with the kind `member` or `macro`, whose paths end with `.c`, and whose names contain `something`. We use `;` instead of `:` because it's easier to type. We can also offer abbreviate like `k` for `kind`, `p` for `input` (path), `t` for `typeref`, etc.

We could customize the field included for different languages so the user could filter on them, e.g. include mixin related fields for Ruby.

For the UI, we want something like `counsel-company`:

![auto-completion with counsel-company](https://user-images.githubusercontent.com/28714352/73334484-c9277780-42a7-11ea-85da-7378e3501cb3.gif)

The input goes directly into the buffer, and is erased after the user confirms it. I also want to put the field that's now being edited before each candidate, like this:

```
> func kind;f|
kind:function func_01
kind:function func_02
```

## Auto-completion

TBW. I'd like to invent another `citre-complete` command that uses overlay.


## Go to definition

TBW. I'll make `citre-peek` extremely powerful.

## A hackable Citre

Here's something I am thinking of, but am not sure if it's necessary since it's complex and may not have significant benefits.

For auto-completion, we could offer "initial editable filter rule". For example, in C, when after a dot, the user may want struct members, but that may be wrong if the user is writing some "OOP-ish C based on macro magic". But anyway, after calling `citre-complete`, we could offer an initial filter rule in the minibuffer:

```
kind;^member$
```

The user could edit it (which includes deleting it when not wanted), then the rule is applied to the first filtering by Citre. In this way we could serve for situations where "intelligence" is preferred, but it could still go away when not needed.

Users could add their own rules. They could also customize whether a rule: is confimed automatically/asks the user to edit and confirm/ignored, either globally or in a file/directory basis.
