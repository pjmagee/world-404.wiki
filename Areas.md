Areas are a collective of `Nodes`. An area denotes a region that contains either nodes or smaller areas. Areas will usually have sibling areas, which are neighbouring areas. An example of this could be the US States, all connected.

Any area that does not have a parent Area, can be considered the edge of the world.

Think about the United Kingdom. England, Scotland & Wales are all Siblings of one another, but they do not have a parent Area (except for the surrounding Water).

Areas can contain Tangibles and Intangibles as well as child Areas and child Nodes. Tangibles in an Area are less likely, however it's still possible that a large area may have a few tangibles around. 

```c#
public interface IArea
{
     Guid ID { get; }
     public IArea Parent { get; }
     public IEnumerable<IArea> Siblings { get; }
     public IEnumerable<Area> Children { get; }
      
     public IEnumerable<INode> Nodes { get; }
      
     public IEnumerable<ITangible> Tangibles { get; }
     public IEnumerable<IIntangible> Intangibles { get; }
}
```