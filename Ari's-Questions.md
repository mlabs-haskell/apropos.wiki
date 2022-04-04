- ### What is `apropos`? Is it property testing? Does it supercede property testing? Does it supercede unit testing? What work does it do for you? What work do you need to do?**

  Apropos is a tool for meta-programming property tests using logical models. Apropos will solve the model and generate the appropriate tests to verify the model. You need to define the properties, the model of their logical relationships, how to test each of them, some runner for your scripts, and a logical formula for when that runner should succeed.

- ### What does `apropos` give me over ordinary property testing? Is it easier? More comprehensive? Does it write tests for me? What do I need to tell it?

  It's more comprehensive since it will exhaustively enumerate every property test defined by your model. You can be assured that you haven't missed any combination of edge cases as long as you model all of these cases. It effectively writes your tests for you. In return for this you must explain what you want it to test with a detailed model and generator. Writing this model and generator is likely more difficult than writing individual property tests - the trade off is you get to generate lots of tests and can verify your model is internally consistent. The consistency check works since your model logic must be expressed both in the properties and the generator. These co-representations of the model logic must be consistent with each other.

- ### How does `apropos` compare to distortion/mutation testing? Is it similar? What are the advantages?

  The `HasPermutationGenerator` can be thought of as mutation testing. A PermutationGenerator is defined as a set of random Morphisms that "mutate" the underlying type from an inhabitant that has some set of properties to an inhabitant that has a different set of properties. These Morphisms are like dependently typed mutations. When these Morphisms form a strongly connected graph between all of the partitions defined by the logical model for a type we can use them to generate an inhabitant of the type for any partition. 

- ### The README discusses generating and running property tests. My understanding is that `apropos` is implemented built on top of Hedgehog property testing, but is not equivalent to property testing, but rather goes beyond property testing into more comprehensive, quasi-formal verification-type testing. Is this correct? If so, mention of property testing seems misleading.

  Hedgehog is used for generation, shrinking, and emitting a test tree. We could move away from Hedgehog at some point and the Free Monad abstractions go some way toward decoupling with this in mind. We are property testing in that we emit property tests... Whether it is misleading to say that this is property testing I'm not sure - we can do things that are more powerful than plain old property testing using property tests.


- ### What is the role of generators in `apropos`?

  Generators in Apropos are like random generators that you are familiar with. The difference is Apropos cares about being able to generate things that satisfy some set of properties. The `HasParameterisedGenerator` class encapsulates this - we need to build a generator that can - given a set of properties generate an inhabitant of the underlying type that satisfies this set of properties.


- ### My understanding is that `apropos` follows the style of formal verification. Exhaustively checking these models would amount to full formal verification (To the extent of the specification) but this is computationally unfeasible, so `apropos` randomly runs tests to probablistically build confidence in the model and code. Is this correct?

  Apropos is getting into the territory of formal verification. We can even interpret the Generators as enumerations (though this will not be possible in many cases) and exhaustively test things. The weaker form of this is using random generation where we exhaustively enumerate a space of random generators. Even weaker still we can randomly sample from a space of random generators. This control over how exhaustive we want to be is a powerful feature of the Apropos approach. We can have short running tests and longer running tests that explore the space in more depth.

- ### What does it mean for my code to have a logical model? Is it a formalization of something I already have in my head? Do I need to formalize something further? What does such a model look like? How does it compare to a set of property tests? Must it be comprehesive or can it be partial?

  The logical model is an enrichment of a type. It partitions the type into a richer description of the type as something that has properties. It is a formalization of your assumptions about how some code should behave when applied to this type. For example in the `IntProp` example we express a validator that should pass/fail based on some properties of an Integer. This allows us to generate test cases for Integers that do and do not satisfy these properties and test that the validator behaves correctly in each situation. It must be comprehensive in that the properties must encode enough information to express when the validator should pass or fail according to some logical expression. The level of detail above this is optional and may be used to encode edge cases that we want to be sure to test.

- ### The logical model is split over several compoents - the propositions type, the `logic` method of `LogicalModel`, the `satisfiesProperty` method of `HasLogicalModel` and the definition of the generators. What do each of these do? How do they interact? Is there any duplication within these or with the code?
  - The Propositions type is the set of atomic logical expressions that form the basis of the logical model.
  - The LogicalModel constrains the space of legal Propositions that can be made from these atoms. e.g. IsPositive and IsNegative cannot both be true simultaneously so that would be expressed here.
  - `satisfiesProperty` gives these Propositions meaning in terms of the underlying type
  - `HasLogicalModel` is where you define `satisfiesProperty` and associate the logical model with the type.
  
  There isn't any duplication here. We start with atoms, define some internal logic they must obey, and associate this logic with a type. This gives us a type that is enriched with properties - we can now think of the type as being partitioned by the solutions to the `logic` formula. Each solution is a different flavor of the type - e.g. `satisfiesFormula (Var IsSmall :&&: Var IsPositive) 5 ~ True` because `5` is a flavour of Int that is small and positive.
  

- ### What code is being tested? Taking `IntProp` as an example, is the integer representation? The comparison logic in `satisfiesProperty`? The comparison logic in `HasPureRunner`?

  We can generate consistency tests using `HasParameterisedGenerator`. We can also generate consistency tests with `HasPermutationGenerator`. These are checking that the logic embedded in the generators is consistent with the definition of `satisfiesProperty`.
  With `HasPureRunner` we can check that some Haskell code passes/fails according to a provided formula. For example in `IntProp` we could say that `x == maxBound` satisfies the formula `Var IsPositive :&&: Var IsLarge :&&: Var IsMaxBound`. 

- ### What does it mean to test model consistency?
  The logic of our model is co-represented both in `satisifiesProperty` and in the definition of `HasParameterisedGenerator`. Testing model consistency means verifying that these two instances of the logic are consistent. This is done by testing that when we give a set of properties to the parameterisedGenerator it generates an inhabitant of the type that satisfies those properties. There is a more complex kind of consistency checking happening inside the `PermutationGenerator` that ensures that the morphisms obey their contracts. This is doing a very similar thing.

- ### I know I need to define a set of propositions. What are those propositions? How do I choose them? The proposition type in the integer example is a pure sum type. What would it mean for this type to have a more complex structure e.g. fields?

  This is where you must accept your role as an artist... The propositions are the basis for the modelling so they must be carefully constructed. If you make a model that is too complex for the solver to manage or one that generates too many test cases you will need to express things differently and hide some of the information in submodels.
  Propositions must be `Enumerable` atomic things that can be used in a logical expression. There are no restrictions other than that. It is probably best to stick to atomic things like in the integer example and to use the `Abstraction` mechanisms to embed these into higher order models. Abstractions can result in explosions of complexity however so they must be used with care.

- ### Does the choice of propositions affect the distribution of test cases?
  
  Yes. You could have `data Props = Passes` and use Apropos to write a single property test. The power is in writing things like `data Props = FailsBecauseThis | FailsBecauseThat | ThisPropertyIsFine | ThisOneMightBeBadIfSomeOtherPropertyIsn'tTrue | AnUnremarkableFeature` and expressing expected behaviour in terms of this logic. Your choice of how to describe the type in terms of logic will affect the likelihood of certain failure modes appearing in tests. You may want to think of modelling as describing all of the edge cases that you want to ensure are covered. If there is an edge case you have forgotten then hopefully this will appear as a test failure which will show you the properties and expected failure - it will then be your job to figure out if this is a modelling issue that can be addressed by fixing the model or a bug in the code that can be addressed by fixing the code.

- ### How does `apropos` devise negative test cases? How can I be confident these are exhaustive enough?

  These negative cases are things that you want to express in the model. Properties might be a list of reasons for failure and features that should be handled appropriately. Exhaustive enough is to be determined by the authors and auditors - do you believe you have covered every possible interaction in the model? Something that could aid in quantifying exhaustivity is code coverage - it would be nice to be able to know when all paths through the code have been taken.

- ### What does the graph in `HasPermutationGenerator` represent? How is it used?

  It represents a directed graph of random morphisms between partitions of the underlying type. If this graph is strongly connected we can traverse it to generate a type that satisfies a given set of properties.

- ### In the integer examples, how is the permutation example equivalent to the hand-written one? What is the advantage, or concept being demonstrated? It seems rather more complex.

  This is a simple example so it may seem that the permutation version is more complex. It has advantages when building more complex models since writing parameterised generators is a difficult task. The permutation generator allows you to split up the work into components and gives you detailed compiler like feedback on errors in the generator construction. It is like having a dependently typed DSL for constructing paramaterised generators rather than having to roll them by hand which can become cumbersome.

- ### Is there (or could there be) a way of automatically generating generators, like Hedgehog itself does?

  I don't think this would be possible. It seems to me like it would be a very hard problem.

- ### `apropos` currently works by generating single values. Does it make sense to extend this to multiple function inputs? (You can do this with a product type, but it's not very composable)

  You can compose models with apropos with `Abstraction` and functor embedding of formulae. Alternatively you can hide some of the detail and use `genSatisfying someExpression` to build each input.
