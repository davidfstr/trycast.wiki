## Beyond 1.0

### Future

To satisfy the §"Statically narrowing" goal mentioned in trycast's [[Philosophy]]:
* [x] Use **TypeForm**, to narrow the caller's argument when passing *a non-Type*
* [x] Use **TypeIs** instead of TypeGuard, to narrow the caller's argument *in the negative case* (when passing either a Type or a TypeForm)

Reduce: Quirks, Caveats, and Gotchas
* [ ] Change eval=True default to eval=False [(#41)](https://github.com/davidfstr/trycast/issues/41)
    * Need to fix TypedDict value expression handling to strip qualifiers like `Annotated` even when eval=False
* [ ] Consider eliminating strict=False support, which also implies eliminating NewType support.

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
