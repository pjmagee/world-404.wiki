Energy is provided to a `Humanic` per tick and provides it power to explore the world and perform commands. If the `Brain` isn't efficient in making it's decisions, then the Energy will be depleted much quicker.

Energy is currently set to be used for the following:
    
* Traversing through `Nodes`. 
* Iterating through `Intangibles`.
* Iterating through `Tangibles`.
* Executing `Commands`

The cost is not yet defined, though most likely will involve a matrix that will be generated per game. This matrix will decide the energy cost depending on the object. Each object can have a generic weighting of the energy that it will cost to interact with.

### Recording energy use.

```c#
public class TangibleCollection : IEnumerable<ITangible>, IEnumerator<ITangible>
{
   private IEnumerator<ITangible> _enumerator; 
   private IEnumerable<ITangible> _tangibles;
 
   public TangibleCollection(IEnumerable<ITangible> tangibles)
   {
   	   _tangibles = tangibles;
   }
  
   public IEnumerator<ITangible> GetEnumerator()
   {
   		return _enumerator ?? (_enumerator = _tangibles.GetEnumerator());
   }
   
    IEnumerator IEnumerable.GetEnumerator()
    {
        return GetEnumerator();
    }
	
	public void Dispose()
    {
        _enumerator.Dispose();
    }
 
   public bool MoveNext()
   {   	   
       /* Energy depleted here */
       return _enumerator.MoveNext();
   }
 
   public void Reset()
   {
       _enumerator = _tangibles.GetEnumerator();
   }
 
   public ITangible Current
   {
       get
       {
           return _enumerator.Current;
       }
   }
 
   object IEnumerator.Current
   {
       get
       {
           return _enumerator.Current;
       }
   }
}

```