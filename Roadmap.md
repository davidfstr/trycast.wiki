## Beyond 1.0

### v1.2.0

* Fix issues in the [v1.2 milestone](https://github.com/davidfstr/trycast/milestone/4):
    * [x] [checkcast: Add API to provide information as to why a type is not "assignable"](https://github.com/davidfstr/trycast/issues/16)
* [ ] Release

### v1.3.0

* Fix issues in the [v1.3 milestone](https://github.com/davidfstr/trycast/milestone/5):

### Future

To satisfy the §"Statically narrowing" goal mentioned in trycast's [[Philosophy]]:
* Use **TypeForm**, to narrow the caller's argument when passing *a non-Type*
    * Standardize TypeForm:
        * [ ] ▶︎ Draft/shepherd PEP for TypeForm so that it can move to typing module
        * ––
        * [ ] Wait for a Python 3.x to be released with TypeForm in typing
        * [ ] Revise imports of TypeForm to pull from typing module instead of typing_extensions when possible
        * [ ] Release 0.y.1 version of trycast
    * [ ] ❙ ❙ Implement TypeForm support in mypy -- https://github.com/python/mypy/issues/9773
    * [ ] Revise {checkcast, trycast, isassignable} signatures to use TypeForm
* Use **[TypeIs]** instead of TypeGuard, to narrow the caller's argument *in the negative case* (when passing either a Type or a TypeForm)
    * [x] Shepherd/assist in acceptance of related PEP
    * [ ] Revise {checkcast, trycast, isassignable} signatures to use TypeIs

[TypeIs]: https://peps.python.org/pep-0742/

Also:
* Improve documentation:
    * [ ] Automate computation of code coverage % across all supported Python versions. Advertise in README prominently. Resources:
        * [Python Code Coverage Using GitHub Actions and Codecov | Codecov](https://about.codecov.io/blog/python-code-coverage-using-github-actions-and-codecov/)
        * [Combine Coverage for Different Python Versions](https://jugmac00.github.io/blog/combine-coverage-for-different-python-versions/)
        * [Configuring Test Coverage | Code Climate](https://docs.codeclimate.com/docs/configuring-test-coverage)
        * [Merging Reports | Codecov](https://docs.codecov.com/docs/merging-reports)
        * [Features | Codecov](https://about.codecov.io/product/features/)
        * [Codecov GitHub Action](https://github.com/codecov/codecov-action)

Support more types:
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
