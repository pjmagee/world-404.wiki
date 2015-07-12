Areas are a collective of `Nodes`. An area denotes a region that contains either nodes or smaller areas. Areas will usually have sibling areas.

Any area that does not have a parent Area, can be considered the edge of the world. 

Areas can contain Tangibles and Intangibles as well as child Areas and child Nodes. Tangibles in an Area are less likely, however it's still possible that a large area may have a few tangibles around. 

```c#
public interface IArea
{
     public IArea Parent { get; }
     public AreaCollection Siblings { get; }
     public AreaCollection Children { get; }
      
     public NodeCollection Nodes { get; }
      
     public TangiblesCollection Tangibles { get; }
     public IntangiblesCollection Intangibles { get; }
}
```