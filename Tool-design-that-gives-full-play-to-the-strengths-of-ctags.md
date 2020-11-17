# Intelligence vs. Fuzzy

There are 2 kinds of source code indexing tools. Some tries to be intelligent. They can "understand" the code (e.g. they can get the AST), so they do things accurately (e.g. auto-complete the methods of the correct class). Typical examples include rtags and language servers.

Others are kind of "fuzzy". We are talking about ctags here. It doesn't try to fully understand the code, instead it scans the code and extract definitions based on incomplete rules. Client tools based on ctags could try to be intelligent, but that will never be on par with the first kind.

Since Citre is built on ctags, we want to find out the strengths of ctags over "intelligent" tools, and let Citre give full play to them.

## Ctags is hackable

Ctags could be easily extended by regex, to tag definitions in DSL code. A "real world" example is in `ctags/Tmain/nested-subparsers.d/event.ctags`:

```
--langdef=Event{base=C}
--kinddef-Event=e,event,events
--regex-Event=/DEFINE_EVENT\((.*)\);/\1/e/)
```

It introduces `event` kind. I don't know this well, but it's a macro in the Linux Kernel. The point is when using `DEFINE_EVENT`, the programmer thinks about define an `event`, rather than what the macro is eventually expanded into. This is even better than those intelligent tools because although they know the AST, they have no concept of a kind that's not exist in the language itself.

We have more examples. [lw_oopc](https://github.com/Akagi201/lw_oopc) is a set of macros that brings OOP concepts like class and interface to C. [Cello](http://libcello.org/) goes even crazier. In DSL-heavy codes that based on similar libraries, only ctags (with extensions using regex) could produce not-so-bad indexing. This is more true for Lisp, with the power of real macros.

Citre needs to work well with such usage, and this contradicts with being intelligent. For example, when filling the arguments of a function, we could check it's signature, and only provides variables and functions that has the "right" type for auto-completion, but what if the user wants to put an "event" here (which is some variable with the proper type under the hood)? The signature won't tell you about this usage. Similar difficulties happen more with DSL-heavier codes.

What we need to put in mind is: When a user defines a new kind for some code, (s)he expects to auto-complete it when needed, *without further configuration*, or (s)he will be disappointed with Citre. The same for finding definitions: If we judge the kind of the thing under point, based on its context, we will miss the situation when it's a user-defined kind of thing.

## Ctags works for multi-language projects

This is simple: Most "go to definition" tools using tags files simply search for tags by their names, and don't restrict the language, so for example, you can jump to the implementation of a function in another language.

Intelligent tools could hardly do this. Maybe they could take you to the layer of glue code, but no further, since it only understands one language. You have to grep by yourself from here. With Citre, we want to jump directly between languages.

And, this means it's harder (and more meaningless) to provide language specific support. For example, Even if Citre supports C and Python respectively, which means it could (intelligently) filter C tags when in C code, and Python tags when in Python code, it's useless when jumping from Python to C, since you are in the context of Python, you can't filter the C tags based on the context.

I'd like to look into these to understand multi-language programming more:

- [swig](https://www.swig.org)
- [pybind11](https://github.com/pybind/pybind11)
- [ffi](https://en.wikipedia.org/wiki/Foreign_function_interface)
- [Calling C/Fortran functions from Julia](https://docs.julialang.org/en/v1/manual/calling-c-and-fortran-code/)
- [PyCall.jl](https://github.com/JuliaPy/PyCall.jl)
- The HTML/CSS/JavaScript thing.

## "Understand the context" vs filtering

So basically, we give up understanding the code by context, as it contradicts with the strengths of ctags, which is discussed above. Rather, I want to take this approach, for both auto-completion and finding definitions:

1. Citre filters the tags by absolute minimum conditions.
2. The user filters more by inputting things.
3. Then there's few left, the user picks one.

### Filtering by Citre

For auto-completion, I think it's safe to restrict the scope of languages. For example, we can filter C/C++ tags when completing C code (since the header files are counted as C++ codes). Multi-language programming shouldn't be a problem since even in this situation, all symbols you need should exist at least in the wrappers.

As long as we can restrict the languages, we could adopt language specific rules. For example, in C we could complete the symbols that are:

- In the scope of this file.
- In the scope of current function.
- In the headers included.
- In the parameters of current function.

Even with user-defined kinds, the scope rule of the language wouldn't change. So these rules should work well.

For finding definitions, considering the requirement of multi-language programming, I think the only thing we can do is matching the tag name. This won't be too bad since even in languages supporting polymorphism, it's not likely that a symbol is defined for a hundred times.

### Filtering by the user

Then the results could be further filtered by user input. Here's an example I have in mind:

```
kind;^member$ kind;^macro$ input;.c$ something
```

This searches the tags with the kind `member` or `macro`, whose paths end with `.c`, and whose names contain `something`. We use `;` instead of `:` because it's easier to type. We can also offer abbreviate like `k` for `kind`, `p` for `input` (path), `t` for `typeref`, etc.

We could customize the field included for different languages so the user could filter on them, e.g. include mixin related fields for Ruby.

For the UI, we could offer a command like `citre-filter` which asks for user input. We want something like `counsel-company`:

![auto-completion with counsel-company](https://user-images.githubusercontent.com/28714352/73334484-c9277780-42a7-11ea-85da-7378e3501cb3.gif)

The input goes directly into the buffer, and is erased after the user confirms it. I also want to put the field that's now being edited before each candidate, like this:

```
> func kind;f|
kind:function func_01
kind:function func_02
```

We could let `citre-peek` support this. For auto-completion, I'd like to invent another `citre-complete` command that uses overlay, and let it work with this.

## A hackable Citre

Here's something I am thinking of, but am not sure if it's necessary since it's complex and may not have significant benefits.

For auto-completion, we could offer "initial editable filter rule". For example, in C, when after a dot, the user may want struct members, but that may be wrong if the user is writing some "OOP-ish C based on macro magic". But anyway, after calling `citre-complete`, we could offer an initial filter rule in the minibuffer:

```
kind;^member$
```

The user could edit it (which includes deleting it when not wanted), then the rule is applied to the first filtering by Citre. In this way we could serve for situations where "intelligence" is preferred, but it could still go away when not needed.

Users could add their own rules. They could also customize whether a rule: is confimed automatically/asks the user to edit and confirm/ignored, either globally or in a file/directory basis.
