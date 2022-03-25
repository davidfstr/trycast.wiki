## The road to 1.0

* In parallel:
    * Enhance compatibility:
        * Add more typecheckers to CI:
            * [x] mypy (reference typechecker implementation)
            * [x] pyright/pylance (enables use in VS Code and at Microsoft)
            * [x] pyre (enables use at Instagram [a very large Python installation] and at Facebook/Meta)
            * [x] pytype (enables use at Google)
    * Finalize initial API:
        * [x] trycast: Make strict=True the default. **(Breaking change)**
            * [x] Add special test coverage for strict=False, since it is now the exception
            * [x] Test how painful the migration is, by trying it with tsk-website
        * [x] Define `__all__` to disallow unintended leakage of names if a star-import of trycast is made
    * [x] Release 0.7.0 version of trycast.
    * –––
    * [x] Upgrade Development Status to 5 - Production/Stable.
    * [x] Add code coverage checking (triggered manually at least)
    * [x] Increase coverage of trycast.py to approach 100%
      (when [unioning coverage across all Python versions](https://stackoverflow.com/a/34684792/604063))
    * [x] Release 0.7.1 version of trycast.
    * –––
    * Improve documentation:
        * [ ] Extend README with full set of documentation types: Quickstart/Tutorial, Guide, API Reference
            * Or write Sphinx documentation and post on ReadTheDocs. Link to documentation from pyproject.toml.
        * [ ] Add developer documentation to README:
            * How to checkout, setup local virtualenv, and install dependencies with Poetry.
            * How to test within a virtualenv.
            * How to run tests across all supported Python versions with tox. (`make testall`)
    * Support *common* non-JSON types:
        * [ ] typing.Set
        * [ ] typing.FrozenSet
        * –––
        * [ ] typing.Iterable
        * [ ] typing.Iterator
        * [ ] typing.Generator
        * [ ] typing.ContextManager
        * –––
        * [ ] Callable - careful; many cases here
    * (?) Beef up test suite further, for certain non-JSON-like types:
        * [ ] Review how `complex` type-conformance is supposed to work in PEP 484. Add tests. Fix issues.
        * [ ] Review remainder of PEP 484, looking for other edge cases to handle.
    * [ ] Release 1.0.0 version of trycast.
    * –––
    * trycast: Enhance to use TypeForm
        * Standardize TypeForm:
            * [ ] ▶︎ Draft/shepherd PEP for TypeForm so that it can move to typing module
            * ––
            * [ ] Wait for a Python 3.x to be released with TypeForm in typing
            * [ ] Revise imports of TypeForm to pull from typing module instead of typing_extensions when possible
            * [ ] Release 0.y.1 version of trycast
        * [ ] ▶︎ Implement TypeForm support in mypy -- https://github.com/python/mypy/issues/9773
        * [ ] Revise {trycast, isassignable} signatures to use TypeForm
    * [ ] Release 1.1.0 version of trycast.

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
    * [x] Any -- Matches everything
    * [ ] [Nominal vs structural subtyping](https://docs.python.org/3/library/typing.html#nominal-vs-structural-subtyping): Sized, Iterable
    * [Special typing primitives](https://docs.python.org/3/library/typing.html#special-typing-primitives)
        * [x] typing.Tuple
            * Tuple[T1, T2]
            * Tuple[int, ...]
        * [x] typing.NoReturn -- Never matches any provided value.
        * ... (many more)
    * [Generic concrete collections](https://docs.python.org/3/library/typing.html#generic-concrete-collections)
        * [x] typing.Dict
        * [x] typing.List
        * [ ] typing.Set
        * [ ] typing.FrozenSet
        * ... (many more)
    * [Abstract Base Classes](https://docs.python.org/3/library/typing.html#abstract-base-classes)
        * [x] typing.Mapping
        * [ ] typing.Iterable
        * [ ] typing.Iterator
        * [ ] typing.Generator
        * [ ] typing.ContextManager
        * ... (many more)
    * [ ] [Protocols](https://docs.python.org/3/library/typing.html#protocols)
    * –––
    * [ ] Release 2.0.0 version of trycast.
