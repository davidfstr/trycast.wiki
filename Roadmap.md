## The road to 1.0

* Fix outstanding major issues & enhancements in the [v1.0 milestone](https://github.com/davidfstr/trycast/milestone/1):
    * [x] [Support PEP 655: Required[] and NotRequired[] in TypedDict](https://github.com/davidfstr/trycast/issues/11)
        * Support the final version of (Not)Required in typing.py from Python 3.11b1
    * [ ] [typing(_extensions).TypedDict: Fix to treat as open by default](https://github.com/davidfstr/trycast/issues/14)
        * [ ] Verify this behavior with existing type checkers
        * [ ] Implement the fix
* [ ] Release 1.0.0 version of trycast.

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
* Fix outstanding major issues & enhancements in the [v1.1 milestone](https://github.com/davidfstr/trycast/milestone/2):
    * [ ] [checkcast: Add API to provide information as to why a type is not "assignable"](https://github.com/davidfstr/trycast/issues/16)
* Improve documentation:
    * [ ] Automate computation of code coverage % across all supported Python versions. Advertise in README prominently.
* [ ] Release 1.1.0 version of trycast.
* –––
* (?) Add support for additional *common* non-JSON types:
    * [ ] typing.Iterable
    * [ ] typing.Iterator
    * [ ] typing.Generator
    * [ ] typing.ContextManager
    * –––
    * ⎋ Consider special items supported by [typeguard](https://typeguard.readthedocs.io/en/latest/userguide.html#supported-typing-types)
    * ⎋ Consider special items supported by [PEP 585 (Type Hinting Generics In Standard Collections)](https://peps.python.org/pep-0585/)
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
