
`OutputCapable` is a Haskell type class developed by our group to abstractly define textual feedback output.
You can check out the code in the [output-blocks repo](https://github.com/fmidue/output-blocks).


## Why `OutputCapable`

The type class allows for writing feedback through an interface of output blocks.
The actual type of the output (some concrete type representing the output and styling), as well as the environment the output is produced in (`IO`, `Maybe`, etc.) are not determined until the feedback needs to be rendered.
This means it is easy to exchange the underlying renderer by simply making it an instance of the type class.
Any output defined through this class' interface can then be rendered by that new instance, without having to change the output at all.
So overall, it lets us decouple the rendering and structure of the feedback from each other.


## Type Signatures

Output expressed through `OutputCapable` needs a constraint of the type class on it.
Additionally, there are two data types used to denote the result of an `OutputCapable` sequence:

  - LangM: Some Output without an additional score
  - Rated: Some Output with a score attached

This culminates in the following general style of type signature for feedback text:

```haskell
myOutput :: OutputCapable m => LangM m

myRatedOutput :: OutputCapable m => Rated m
```

## Writing Sequential Output

Most of the time, you'd want to write more complex feedback consisting of multiple paragraphs, with images in between text or conditional sections.
So, instead of using a single output block, you want to sequentially combine them.
`OutputCapable` is an instance of `Applicative`, so in principle you could sequence blocks using that class' functions:

```haskell
myOutput =
  text "This is displayed first" *>
  text "This afterwards"
```

This is fine, as long as you do not need the output of those individual actions.
But consider this example, where we calculate some partial score in each of the two steps and want to finally calculate a sum of these scores:

```haskell
myOutput =
  (+) <$>
    (text "This is displayed first" *> partialScore1) <*>
    (text "This afterwards" *> partialScore2)
```

This quickly becomes tedious and already looks quite ugly with just two steps to consider.

### `ApplicativeDo` Extension

Enabling the `ApplicativeDo` extension extends the do-notation to `Applicative`, instead of only `Monad`.
We can now write the above examples more neatly, without infix operators or brackets:

```haskell
{-# language ApplicativeDo #-}

myOutput = do
  text "This is displayed first"
  text "This afterwards"
  pure ()
```

> **But wait**, what's the purpose of that redundant `pure ()`?
> Unfortunately, it is required to always end on `pure` when using do-notation with `Applicative`.
> Otherwise, the compiler can't determine if it is supposed to be a `Monad` or `Applicative`.
> But you can still use the do-less style if this bothers you.

For the second example, using `ApplicativeDo` helped us out a lot.
We can do away with the brackets and have all actions on the same indent level.
The *arrow bind* notation is also available here, and we can use the results in the final `pure` call to calculate the sum of partial scores.

```haskell
{-# language ApplicativeDo #-}

myOutput = do
  text "This is displayed first"
  p1 <- partialScore1
  text "This afterwards"
  p2 <- partialScore2
  pure (p1+p2)
```

There are differences between `Applicative` and `Monad` you have to abide to.
In `Applicative`, **you may not make one action rely on the output of a preceding one**.
Only the final `pure` can use any of the intermediate results. This, for example, **would not work**:

```haskell
{-# language ApplicativeDo #-}

myOutput = do
  text "This is displayed first"
  p1 <- partialScore1
  text "This afterwards"
  p2 <- dependentScore p1
  pure p2
```

### Aborts

You can stop the output prematurely by using the `refuse` or `assertion` functions.
This will cut off all output sequenced behind them and not propagate any score (if the output would normally return one).
This should only be used in feedback, not in task descriptions.
Aborting a description generally doesn't make any sense.
See next section for an example.


## Example Output

This example shows some available primitives and explains their usage:

```haskell
example :: OutputCapable m => Rated m
example = do
    paragraph $ do
        translate $ do
          english $ "Some English text"
          german $ "Ein deutscher Text"
        code "Monospaced text"
        pure ()


    image "filepath"

    indent $ latex "f \land g \leftarrow h"

    text "This is the same in all languages."

    itemizeM [text "first bullet", text "second bullet"]

    assertion True $ text "this will abort if Bool argument evaluates to False"

    refuse $ text "this always aborts"

    folded True
      (do english "click to open" >> german "hier klicken")
      (text "Contents of the collapsible")
    pure 0.5
```


[← Previous: How Flex Tasks Work](How-Flex-Tasks-Work) | [Next: TaskSettings →](TaskSettings)
