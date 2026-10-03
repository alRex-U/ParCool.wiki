# Mod API

- This content is for mod developers.

ParCool provides API for adding support of ParCool.

## Installation

First import ParCool into your project in some way.  
Normally I recommend to use [Curse Maven](https://cursemaven.com/)
or [Modrinth Maven](https://support.modrinth.com/en/articles/8801191-modrinth-maven).

Please read the linked documents for details.

## ParCool API

The classes are in packages `com.alrex.parcool.api.*` is handled as API.

ParCool developer keeps the API classes without breaking changes as possible.

Please feel free to report if you have problems while using them, because some APIs might not be tested enough.

### Registries

Currently, ParCool provides following registry items as API.

- Attributes
- BlockTags
- MobEffects
- Potions
- SoundEvents

### Actions API

Addons developer can add additional actions.

All ParCool movements are implemented as subclasses of `com.alrex.parcool.api.action.Action`.
About how to implement them, please use ParCool internal actions as reference.

All actions are included in an `ActionGroup`. ActionGroup provides group identification name, and included actions.

After preparing them, please register them by using `com.alrex.parcool.api.action.RegisterParCoolActionEvent`.

This event is fired on loading ParCool mod, so you have to register your handler before it's fired.

ParCool also internally use this event for register default actions. Please use them as reference.

### Stamina API

#### Get / Set values

ParCool stamina is available hosted in local client environment,
and synchronized with remote client and server through network.

You can set stamina value only in client and for local player.
It's possible through methods of `com.alrex.parcool.api.stamina.AbstractLocalStamina`.

```java
import com.alrex.parcool.api.stamina.AbstractLocalStamina;

// ----------

public void inYourCode() {
    var stamina = AbstractLocalStamina.get(player);

    stamina.setValue(0);
    stamina.recover(100);
    stamina.consume(100);
}
```

But if what you want to do is just to get value,
it's available also from remote client and server through `com.alrex.parcool.api.stamina.IReadableStamina`.

```java
import com.alrex.parcool.api.stamina.IReadableStamina;

// ----------

public void inYourCode() {
    var stamina = IReadableStamina.get(player);

    var maxValue = stamina.max();
    var value = stamina.value();
    boolean exhausted = stamina.isExhausted();
}
```

#### Register your own stamina adaptor

To register you own stamina type, you can use `com.alrex.parcool.api.stamina.RegisterParCoolStaminaTypeEvent`.

This event is fired on loading ParCool mod, so you have to register your handler before it's fired.

ParCool also internally use this event for register custom stamina for external mod support. Please use them as
reference.

#### Render HUD Event

ParCool provides `RenderParCoolHUDEvent` fired when stamina hud is rendered.
You can cancel it manually to overwrite hud design.