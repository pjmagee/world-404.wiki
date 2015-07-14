Nodes in the world represent points which can used to navigate around the world. They can contain Tangibles and Intangibles.

Technically, a node itself is a Tangible, however there will be limitations on what sort of commands can be executed on a node. From a geographical point of view, a node can be described as a point of interest and may be represented as a building, or small area of land.

A `Node` cannot exist without an `Area`. They may or may not have sibling nodes. Sibling nodes are other points of interest that are in the same Area. 

```c#
public interface INode
{
    Guid ID { get; }
    IArea Area { get; }
    IEnumerable<INode> Siblings { get; }
    IEnumerable<ITangible> Tangibles { get; }
    IEnumerable<IIntangible> Intangibles { get; }
}
````

Examples of nodes:

- Police Station
- A Petrol Station
- A Warehouse
- A patch of land
- A park