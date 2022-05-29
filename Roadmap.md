## The road to 1.0

* Improve documentation:
    * [x] Extend README with full set of documentation types: Quickstart/Tutorial, Guide, API Reference
        * Or write Sphinx documentation and post on ReadTheDocs. Link to documentation from pyproject.toml.
    * [x] Add developer documentation to README:
        * How to checkout, setup local virtualenv, and install dependencies with Poetry.
        * How to test within a virtualenv.
        * How to run tests across all supported Python versions with tox. (`make testall`)
    * [x] Link to [[Philosophy]] from README in a prominent position.
    * [x] Consider linking to Typing Summit 2022 talk that surveyed various runtime typechecking libraries.
* Extend tests for certain non-JSON-like types to be even more careful, to ensure their checking is spec-conformant:
    * [x] Review remainder of PEP 484, looking for other edge cases to handle.
    * –––
    * [x] complex: Fix issues:
        * > for [...] type complex, arguments of type float or int are acceptable.
    * [x] NewType: Recognize, and raise NotImplementedError.
    * [x] Callable (bare): Recognize.
    * [x] Callable[...] (generic): Recognize, <s>and raise NotImplementedError</s>.
    * [x] Unions plus Enum: Recognize.
        * See §"Support for singleton types in unions" in PEP 484
    * [x] TypeVar: Recognize, and raise NotImplementedError.
    * –––
    * User-defined generic types:
        * [x] See whether these are already recognized indirectly by isinstance. (Probably not.)
        * [x] Recognize, and raise NotImplementedError.
* Fix outstanding major issues & enhancements:
    * [🛑] [Support PEP 655: Required[] and NotRequired[] in TypedDict](https://github.com/davidfstr/trycast/issues/11)
        * Support the final version of (Not)Required in typing.py from Python 3.11b1
    * [ ] [typing(_extensions).TypedDict: Fix to treat as open by default](https://github.com/davidfstr/trycast/issues/14)
        * [ ] Verify this behavior with existing type checkers
        * [ ] Implement the fix
* [ ] Release 1.0.0 version of trycast.

Maybe also:

* (?) Add support for additional *common* non-JSON types:
    * [x] typing.Set
    * [x] typing.FrozenSet
    * –––
    * [ ] typing.Iterable
    * [ ] typing.Iterator
    * [ ] typing.Generator
    * [ ] typing.ContextManager
    * –––
    * ⎋ Consider special items supported by [typeguard](https://typeguard.readthedocs.io/en/latest/userguide.html#supported-typing-types)
    * ⎋ Consider special items supported by [PEP 585 (Type Hinting Generics In Standard Collections)](https://peps.python.org/pep-0585/)

## Beyond 1.0

* trycast: Enhance to use TypeForm
    * Standardize TypeForm:
        * [ ] ▶︎ Draft/shepherd PEP for TypeForm so that it can move to typing module
        * ––
        * [ ] Wait for a Python 3.x to be released with TypeForm in typing
        * [ ] Revise imports of TypeForm to pull from typing module instead of typing_extensions when possible
        * [ ] Release 0.y.1 version of trycast
    * [ ] ▶︎ Implement TypeForm support in mypy -- https://github.com/python/mypy/issues/9773
    * [ ] Revise {trycast, isassignable} signatures to use TypeForm
* Improve documentation:
    * [ ] Automate computation of code coverage % across all supported Python versions. Advertise in README prominently.
* [ ] Release 1.1.0 version of trycast.
* –––
* (?) Recognize other types and special forms, beyond just the JSON-related ones:
    * [ ] User-defined generic types
        * Typeguard supports these types by allowing users to [write custom matchers as a plugin](https://typeguard.readthedocs.io/en/latest/extending.html)
    * [ ] TypeVar
    * [ ] [Nominal vs structural subtyping](https://docs.python.org/3/library/typing.html#nominal-vs-structural-subtyping): Sized, Iterable
    * [Special typing primitives](https://docs.python.org/3/library/typing.html#special-typing-primitives)
        * ... (many more)
    * [Generic concrete collections](https://docs.python.org/3/library/typing.html#generic-concrete-collections)
        * [ ] typing.Set
        * [ ] typing.FrozenSet
        * ... (many more)
    * [Abstract Base Classes](https://docs.python.org/3/library/typing.html#abstract-base-classes)
        * [ ] typing.Iterable
        * [ ] typing.Iterator
        * [ ] typing.Generator
        * [ ] typing.ContextManager
        * ... (many more)
    * [ ] [Protocols](https://docs.python.org/3/library/typing.html#protocols)
