Starting with MiniPlaceholders v3, Expansion Providers were implemented, a type of independent project that is capable of loading an expansion without the need for a platform initializer. In other words, from now on, expansions should not be created as plugins or mods, but as an Expansion Provider.

## How to create an Expansion Provider

First, you must create a file called `expansion-provider.properties` with the property of your main class name.

```properties
provider-class=io.github.miniplaceholders.expansion.example.ExampleExpansionProvider
```

## How to implement an Expansion Provider

The class you have assigned in the file must implement the ExpansionProvider interface and implement its methods.

```JAVA
package io.github.miniplaceholders.expansion.example;

import io.github.miniplaceholders.api.Expansion;
import io.github.miniplaceholders.api.provider.ExpansionProvider;
import io.github.miniplaceholders.api.provider.LoadRequirement;
import net.kyori.adventure.text.minimessage.tag.Tag;

public final class ExampleExpansionProvider implements ExpansionProvider {

    @Override
    public Expansion provideExpansion() {
        return Expansion.builder("example")
                .author("MiniPlaceholders Contributors")
                .version("1.0.0")
                .globalPlaceholder("some_placeholder", (queue, ctx) -> {
                    return Tag.preProcessParsed("Helloooooooo");
                }).build();
    }

    @Override
    public LoadRequirement loadRequirement() {
        return LoadRequirement.platform(Platform.PAPER);
    }
}

```

In the provideExpansion() method, you must return your Expansion.
In the loadRequirement() method, you must return the requirements that must be met for your Expansion to load. If there are no requirements, you can use LoadRequirement.none(), while if there are multiple requirements, you can join them with LoadRequirement.allOf().

> [!IMPORTANT]  
> Remember **not** to register your expansion before returning it in the provideExpansion method.

For an example of an expansion that has already been created, you can check out the [Template expansion](https://github.com/MiniPlaceholders/Template-Expansion). You can also use it as a base for your next expansion!
