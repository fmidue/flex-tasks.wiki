
The `TaskSettings` module stores configuration constants available to all other modules.
It also defines the `validateSettings` function,
which uses the `OutputCapable` interface to check these settings.
If any settings are invalid,
`validateSettings` should abort with an error; otherwise it should succeed.
For an introduction on `OutputCapable` see [OutputCapable](OutputCapable).


## Example Module

Here’s a minimal `TaskSettings` module you can use as a blueprint for your own tasks.
The settings are focused on configuring the size of a table input form.

```haskell
module TaskSettings where


import Control.OutputCapable.Blocks (
  LangM,
  OutputCapable,
  english,
  german,
  indent,
  refuse,
  translate,
  )
import Global                           (Name)


-- Constants to be used throughout the other modules
emptyColumns, staticColumns, totalColumns, rows :: Int
emptyColumns  = 13
staticColumns = length [minBound .. maxBound :: Name]
totalColumns  = staticColumns + emptyColumns
rows          = 2^staticColumns

tableRequired, showSolution :: Bool
tableRequired = False
showSolution  = True


-- Make sure none of the constants' set values are problematic
validateSettings :: OutputCapable m => LangM m
validateSettings
  | emptyColumns < 5 = refuse $ indent $ translate $ do
      english "Not enough empty columns to cover all hints (needs at least 5)."
      german "Nicht genügend leeren Spalten um alle Hinweise umzusetzen (mindestens 5 benötigt)."
  | totalColumns > 18 = refuse $ indent $ translate $ do
      english $
        "Table contains too many columns to display the input form correctly. " ++
        "The maximum amount of columns is 18."
      german $
        "Die Tabelle enthält zu viele Spalten um das Eingabeformular korrekt anzuzeigen. " ++
        "Es können maximal 18 Spalten eingestellt werden."
  | otherwise = pure ()
```

Most of the structure seen here can be copied for your own `TaskSettings`.
Some things to note:

  - **Constants defined here can be imported** as usual in the other code segments.
    This module is always loaded, just like Global.
  - **Not every constant needs validation**. For example,
    `tableRequired` and `showSolution` are not checked
    because they can’t conflict with anything else.
  - **You can implement `validateSettings` however you like**.
    If there is nothing to check, simply define it as `pure ()` so it always succeeds.

[← Previous: OutputCapable](OutputCapable) | [Next: ??? →](TaskSettings)
