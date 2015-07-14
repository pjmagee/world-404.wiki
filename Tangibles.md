A tangible is any object in the world that Humanics or other server AI can interact with. Interactions with physical objects are performed via the tangibles commands collection.

Commands have an energy cost associated to it, depending on the benefits of what the result of the command is.

```c#

public interface ITangible
{
    Guid ID { get; }
    IEnumerable<ICommand> Commands { get; }
}
```

### Examples of Tangibles 

- Buildings
- Creatures
- Humanics
- Resources
- Nodes