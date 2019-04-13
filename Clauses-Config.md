_This is about the `config/poke-battle-clauses/clauses.conf` file._

A config might look like this:

```
clauses {
    "an_example" {
        abilities {
            list=[
                Overgrow
            ]
            list-type=WHITE
        }
        description="An example clause"
        items {
            list=[
                "pixelmon:smoke_ball"
            ]
            list-type=BLACK
        }
        legendary=false
        levels {
            list=[
                "1-20",
                "44",
                "60-63"
            ]
            list-type=WHITE
        }
        moves {
            list=[
                Tackle
            ]
            list-type=BLACK
        }
        types {
            list=[
                electric,
                ground
            ]
            list-type=WHITE
        }
    }
}
```

You can either have a white or black list for the four categories.

__Note: You probably don't want to have an empty whitelist anywhere. This would mean no ability/item/move/type is allowed. The clause will most likely block every Pokemon!__