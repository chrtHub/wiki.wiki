### Interface naming

* IThenTheRestOfTheName

### Where to store interface declarations? Two options:
* If the interface is exported, declare it in an `atoms.tsx` file nearest its first use or its most prominent use, per your judgment
  * Its fine to export the interface and only importing it to one place. In many cases, such as planning ahead for future use, that might be a good idea.
* If the interface is not exported - it’s just being used in the same file where it’s declared - then it’s fine to declare it right above where it’s first used
* Also, try to reuse interfaces when the exact same schema is used for the same purpose, i.e. check the file and the nearby atoms.tsx files for identical interfaces
