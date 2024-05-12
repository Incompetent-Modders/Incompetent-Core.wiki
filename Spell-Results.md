# Introduction
By default, Incompetent Core provides multiple Spell Results that can be used in place of a Function.

### List of provided Spell Results
- Do Nothing
- Add Effect
- Raycast

## Do Nothing
This Spell Result does nothing! YIPPEE

## Add Effect
Adds a potion effect to the casting player.
### Parameters
- `effect` Specifies the effect to add by its id.
- `duration` Specifies the duration, in ticks, that the effect should last.
- `amplifier` The amplifier for the effect.

## Raycast
Runs a function at the block position the player is looking at.
### Parameters
- `function` Specifies the function to run by its id.
- `range_bonus` Specifies the extra range to be added to the player's default reach distance.
- `hit_liquids` Specifies whether or not the raycast should end when it hits a fluid.

# Adding your own Spell Result
Spell Results are registered through the Mod Event Bus with the `ModRegistries.SPELL_RESULT_TYPE` custom registry

## Spell Result Class
```java
public class ExampleSpellResult {
    public static final Codec<ExampleSpellResult > DIRECT_CODEC = Codec.lazyInitialized(ModRegistries.SPELL_RESULT_TYPE::byNameCodec)
            .dispatch(ExampleSpellResult ::getType, SpellResultType::codec);
    
    @Override
    public void execute(Player player) {
    }
    
    @Override
    public SpellResultType<ExampleSpellResult> getType() {
        return ModSpellResultTypes.EXAMPLE_SPELL_RESULT.get();
    }
}
```
## Registering Your Spell Result
```java
public static final DeferredRegister<SpellResultType<?>> SPELL_RESULT_TYPES = DeferredRegister.create(ModRegistries.SPELL_RESULT_TYPE, MODID);

public static final DeferredHolder<SpellResultType<?>, SpellResultType<ExampleSpellResult>> EXAMPLE_RESULT = SPELL_RESULT_TYPES.register("example_result", () -> new SpellResultType<>(ExampleSpellResult.CODEC));
```
