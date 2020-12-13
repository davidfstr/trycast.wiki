## The road to 1.0

* [x] Reserve PyPI module name
* In parallel:
    * Beef up test suite:
        * [ ] Support TypedDicts that inherit from another TypedDict
        * [ ] Support TypedDicts that have total=False
    * Enhance to use TypeForm
        * [ ] Implement TypeForm support in mypy
        * [ ] Revise {trycast, matchcast} signatures to use TypeForm
        * [ ] Release 0.1.0 version of trycast
    * Enhance to use TypeGuard
        * [ ] Shepherd TypeGuard PEP to approval, *with* keyword syntax
        * [ ] (?) Volunteer to assist with implementation of TypeGuard in mypy, if would be helpful
        * [ ] Revise {matchcast} signature to use TypeGuard
        * [ ] Release 1.0 version of trycast
    * [ ] Add support for earlier Python 3.x versions back to the earliest supported 3.x (currently 3.6)
    * [ ] Write Sphinx documentation and post on ReadTheDocs

## Beyond 1.0

* (?) Recognize other types and special forms, beyond just the JSON-related ones:
    * [x] Type aliases
    * [ ] NewType -- 💥 The related type information is erased at runtime.
        * Should it match the underlying type? Should it raise an exception?
    * [ ] Callable -- 💥 The type information related to the generic parameters may not be available at runtime, for an function value whose parameter and return types aren't annotated.
        * Callable
        * Callable[[Arg1Type, Arg2Type], ReturnType] -- How should this be handled?
        * Callable[..., ReturnType] -- How should this be handled?
    * [ ] TypeVar
    * [ ] User-defined generic types -- 💥 Do we need to add the ability to register custom matchers for user-defined generic types?
    * [ ] Any -- Matches everything
    * [ ] [Nominal vs structural subtyping](https://docs.python.org/3/library/typing.html#nominal-vs-structural-subtyping): Sized, Iterable
    * [Special typing primitives](https://docs.python.org/3/library/typing.html#special-typing-primitives)
        * [ ] typing.Tuple
            * Tuple[T1, T2]
            * Tuple[int, ...]
        * [ ] typing.NoReturn -- Never matches any provided value.
        * ... (many more)
    * [Generic concrete collections](https://docs.python.org/3/library/typing.html#generic-concrete-collections)
        * [x] typing.Dict
        * [x] typing.List
        * [ ] typing.Set
        * [ ] typing.FrozenSet
        * ... (many more)
    * [Abstract Base Classes](https://docs.python.org/3/library/typing.html#abstract-base-classes)
        * [ ] typing.Mapping
        * [ ] typing.Iterable
        * [ ] typing.Iterator
        * [ ] typing.Generator
        * [ ] typing.ContextManager
        * ... (many more)
    * [ ] [Protocols](https://docs.python.org/3/library/typing.html#protocols)
