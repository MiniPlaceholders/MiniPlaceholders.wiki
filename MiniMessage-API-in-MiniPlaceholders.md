MiniPlaceholders is a plugin that is completely based on the MiniMessage API. Therefore, to get the placeholders and to create expansions you need to have a basic knowledge.
Here I will try to explain you in the best way how these APIs are related.

# WIKI in progress

# Obtaining Placeholders
```JAVA
final TagResolver resolver = MiniPlaceholders.getGlobalPlaceholders();
```

```JAVA
final MiniMessage miniMessage = MiniMessage.miniMessage();
final Component component = miniMessage.deserialize("some string with placeholders", resolver);
```

# Creating an expansion

## Creating placeholders

### ArgumentQueue

The ArgumentQueue object allows you to get the arguments of the placeholder. The player can enter as many arguments as he wants, but you have the ability to specify whether a specific number of arguments is required.

For example, you have a placeholder that does a sum with all the numbers provided in placeholders:

```JAVA
builder.globalPlaceholder("queue_example", (Context context, ArgumentQueue argumentQueue) -> {
  int sum = 0;
  while (queue.hasNext()) {
    sum += queue.pop().asInt().orElse(0);
  }

  return Tag.preProcessParsed(Integer.toString(sum));
});
```

In this example, it is iterating through all available arguments, and in case they are numbers, they will be added to the count. By using a while, we ensure that we iterate through all the elements, and if there are no arguments, nothing is added.

### Context
The Context object gives you information about the current TagResolvers parse context, so, here you can have access to all the TagResolvers applied in the execution, in case you want to parse by yourself a text according to the current TagResolvers.

For example, note that the user provides an argument with a legacy string (&) that he wants to be converted into a component, but also includes a placeholder with his username.

```JAVA
builder.globalPlaceholder("context_example", (Context context, ArgumentQueue argumentQueue) -> {
  
});
```