Unit tests are a way to ensure that changes to code don't break the system in unexpected ways. The idea is that we write a bunch of tests that assert the behavior of the functionality of our code, and then those tests stick around forever. As the system grows more complex, we might accidentally change the behavior of the code -- however, the unit tests will pick that up and we can fix it early on, rather than only learning later through a bug or crash in the game we need to track down.

Suppose we write a class with a method that adds two numbers:

```
class Arith:
    def add(x, y):
        return x+y
```

Now we can write a unit test to ensure the behavior of our function. In our project all tests will go under *tests.py.*

```
def test_arith_add():
    assert Arith.add(1, 2) == 3
```

The `assert` keyword makes the code fail if the expression afterward evaluates to `False`. Now let us suppose later on down the road someone makes a change to `Arith` so it handles string arithmetic instead:

```
class Arith:
    def add(x, y):
        return str(x) + str(y)
```

Now our `test_arith_add()` method will fail, because `'12' == 3` is not true. Our continuous integration, [Travis CI](https://travis-ci.org/), will pick up this failure and alert us automatically when the change to `Arith` is made. Travis will run our unit tests on every push to a remote branch.