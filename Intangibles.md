Intangibles have properties, but are not executable like Tangibles commands.

Intangibles contain meta information about it's owner.

For example a Faction or a temperature in a node. Certain Tangible objects may have descriptive properties like what material they are made out of, they could be displayed via Intangible properties. Certain tangibles could be dangerous, and there may be information that intangible properties can provide.
 
For example an area might contain dense forest, making the nodes difficult navigate through, also meaning the energy cost to navigate between nodes could be higher than what it usually would cost to navigate through nodes in the world.

Any nodes inside an area might have a lot of items, but could contain dangerous creatures, since there is dense forest.

```c#

public interface  ITangible 
{
   ...

   IEnumerable<IIntangible> Intangibles { get; } 

   ...
}

public interface IIntangible
{
     Guid ID { get; }
     string Description { get; }
}
```

Examples of Intangibles:
- Temperature
- Density
- Surface
- Quality 