## The road to 1.0

* [x] Reserve PyPI module name
* In parallel:
    * Enhance compatibility:
        * [x] Support earlier Python 3.x versions back to 3.6, and 3.9
        * [x] Support Python 3.6-3.7 **when typing_extensions package is not available**
    * Beef up test suite, for JSON-like types:
        * [x] Support TypedDicts that inherit from another TypedDict
        * [x] Support TypedDicts that have total=False
        * [ ] Release 0.x.0 version of trycast
    * Beef up test suite, for non-JSON-like types:
        * [ ] Review how `complex` type-conformance is supposed to work in PEP 484. Add tests. Fix issues.
        * [ ] Review remainder of PEP 484, looking for other edge cases to handle.
    * Improve documentation:
        * [ ] Write Sphinx documentation and post on ReadTheDocs. Link to documentation from pyproject.toml.
        * [ ] Add developer documentation to README:
            * How to checkout, setup local virtualenv, and install dependencies with Poetry.
            * How to test within a virtualenv.
            * How to run tests across all supported Python versions with tox.
        * [ ] Release 0.x.1 version of trycast. Upgrade Development Status to 4 - Beta.
    * trycast: Enhance to use TypeForm
        * [ ] ▶︎ Implement TypeForm support in mypy -- https://github.com/python/mypy/issues/9773
        * [ ] Revise {trycast, matchcast} signatures to use TypeForm
        * [ ] Release 0.y.0 version of trycast
        * Standardize TypeForm:
            * [ ] Draft/shepherd PEP for TypeForm so that it can move to typing module
            * [ ] Wait for a Python 3.x to be released with TypeForm in typing
            * [ ] Revise imports of TypeForm to pull from typing module instead of mypy_extensions when possible
            * [ ] Release 0.y.1 version of trycast
    * matchcast: Enhance to use TypeGuard
        * [ ] Consider renaming `matchcast` -> ...:
            * `isassignable`, as a more-English version of "is consistent with"
            * `isform`, to be analogous to `isinstance` (i.e. the "subtype" relationship)
            * `isconsistent`, to use the same language as [PEP 483](https://www.python.org/dev/peps/pep-0483/#summary-of-gradual-typing)
        * –––
        * [#] Shepherd TypeGuard PEP to approval, **with keyword syntax**
        * [#] Volunteer to assist with implementation of TypeGuard in mypy, if would be helpful
        * [ ] Revise {matchcast} signature to use TypeGuard
        * [ ] Release 1.0.0 version of trycast. Upgrade Development Status to 5 - Production/Stable.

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
