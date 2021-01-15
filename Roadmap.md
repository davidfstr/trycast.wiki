## The road to 1.0

* [x] Reserve PyPI module name
* In parallel:
    * Enhance compatibility:
        * [x] Support earlier Python 3.x versions back to 3.6, and 3.9
        * [x] Support Python 3.6-3.7 when typing_extensions package is not available
    * Beef up test suite, for JSON-like types:
        * [x] Support TypedDicts that inherit from another TypedDict
        * [x] Support TypedDicts that have total=False
        * [x] Release 0.x.0 version of trycast
    * Support more JSON-like types:
        * dict-like types
            * [x] Mapping, Mapping[K, V] / MutableMapping, MutableMapping[K, V]
        * list-like types
            * [x] Sequence, Sequence[T] / MutableSequence, MutableSequence[T]
            * [x] Tuple[T, ...]
            * [x] Tuple[T1], Tuple[T1, T2], ...
        * [ ] Release 0.x.0 version of trycast
    * Improve documentation:
        * [x] Document motivation for using trycast vs other alternatives.
        * –––
        * [ ] Write Sphinx documentation and post on ReadTheDocs. Link to documentation from pyproject.toml.
        * [ ] Add developer documentation to README:
            * How to checkout, setup local virtualenv, and install dependencies with Poetry.
            * How to test within a virtualenv.
            * How to run tests across all supported Python versions with tox.
        * –––
        * [ ] Add CI with GitHub Actions and add badge to README, pointed at master branch.
        * –––
        * [ ] Release 0.x.1 version of trycast. Upgrade Development Status to 4 - Beta.
    * [ ] Add `isassignable` function.
    * trycast: Enhance to use TypeForm
        * [ ] ▶︎ Implement TypeForm support in mypy -- https://github.com/python/mypy/issues/9773
        * [ ] Revise {trycast, isassignable} signatures to use TypeForm
        * [ ] Release 0.y.0 version of trycast
        * Standardize TypeForm:
            * [ ] ▶︎ Draft/shepherd PEP for TypeForm so that it can move to typing module
            * [ ] Wait for a Python 3.x to be released with TypeForm in typing
            * [ ] Revise imports of TypeForm to pull from typing module instead of typing_extensions when possible
            * [ ] Release 0.y.1 version of trycast
    * isassignable: Enhance to use TypeGuard
        * [#] Volunteer to assist with implementation of TypeGuard in mypy, if would be helpful
        * [ ] Revise {isassignable} signature to use TypeGuard
        * [ ] Release 1.0.0 version of trycast. Upgrade Development Status to 5 - Production/Stable.
    * (?) Beef up test suite, for certain non-JSON-like types:
        * [ ] Review how `complex` type-conformance is supposed to work in PEP 484. Add tests. Fix issues.
        * [ ] Review remainder of PEP 484, looking for other edge cases to handle.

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
    * –––
    * [ ] Release 2.0.0 version of trycast.
