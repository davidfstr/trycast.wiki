## The road to 1.0

* In parallel:
    * Enhance compatibility:
        * [x] Find way to auto-resolve forward references (ForwardRefs) inside types
            * Fix: `TODO: Find way to auto-resolve forward references inside Union types.`
            * Fix: `TODO: Find way to auto-resolve forward references inside collection types.`
    * [ ] Release 0.6.0 version of trycast.
    * –––
    * Enhance compatibility:
        * [ ] Add more typecheckers to CI, especially Pylance (from VS Code)
    * [ ] trycast: Make strict=True the default. **(Breaking change)**
    * [ ] Define `__all__` to disallow unintended leakage of names if a star-import of trycast is made
    * [ ] Release 0.7.0 version of trycast.
    * –––
    * Improve documentation:
        * [ ] Extend README with full set of documentation types: Quickstart/Tutorial, Guide, API Reference
            * Or write Sphinx documentation and post on ReadTheDocs. Link to documentation from pyproject.toml.
        * [ ] Add developer documentation to README:
            * How to checkout, setup local virtualenv, and install dependencies with Poetry.
            * How to test within a virtualenv.
            * How to run tests across all supported Python versions with tox.
    * (?) Beef up test suite further, for certain non-JSON-like types:
        * [ ] Review how `complex` type-conformance is supposed to work in PEP 484. Add tests. Fix issues.
        * [ ] Review remainder of PEP 484, looking for other edge cases to handle.
    * [ ] Release 1.0.0 version of trycast. Upgrade Development Status to 5 - Production/Stable.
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
        * [ ] Release 0.y.0 version of trycast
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
