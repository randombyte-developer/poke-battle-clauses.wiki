_This is about the `config/poke-battle-clauses/general.conf` file._

You can activate the `debug` option in the config to get helpful output in the console. This is an example what might be written to the console when a battle is started and the Pokemon selection GUI appears:

```
{Clause 'an_example' debug Bulbasaur} Type 'Grass' allowed: false
{Clause 'an_example' debug Bulbasaur} Type 'Poison' allowed: false
{Clause 'an_example' debug Bulbasaur} --> Type check passed: false
{Clause 'an_example' debug Bulbasaur} Move 'Tackle' allowed: false
{Clause 'an_example' debug Bulbasaur} --> Moves check passed: false
{Clause 'an_example' debug Bulbasaur} Ability 'Overgrow' allowed: true
{Clause 'an_example' debug Bulbasaur} --> Abilities check passed: true
{Clause 'an_example' debug Bulbasaur} Item 'NoItem' allowed: true
{Clause 'an_example' debug Bulbasaur} --> Items check passed: true
{Clause 'an_example' debug Bulbasaur} ==> This pokemon is allowed: false


{Clause 'an_example' debug Pikachu} Type 'Electric' allowed: true
{Clause 'an_example' debug Pikachu} --> Type check passed: true
{Clause 'an_example' debug Pikachu} Move 'Tail Whip' allowed: true
{Clause 'an_example' debug Pikachu} Move 'Growl' allowed: true
{Clause 'an_example' debug Pikachu} Move 'Quick Attack' allowed: true
{Clause 'an_example' debug Pikachu} Move 'Thunder Wave' allowed: true
{Clause 'an_example' debug Pikachu} --> Moves check passed: true
{Clause 'an_example' debug Pikachu} Ability 'Static' allowed: false
{Clause 'an_example' debug Pikachu} --> Abilities check passed: false
{Clause 'an_example' debug Pikachu} Item 'NoItem' allowed: true
{Clause 'an_example' debug Pikachu} --> Items check passed: true
{Clause 'an_example' debug Pikachu} ==> This pokemon is allowed: false
```