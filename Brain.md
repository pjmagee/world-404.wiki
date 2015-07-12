The brain provides logic to the `Humanic`. Decisions on commands executed, previously visited nodes, friendly factions are some things that the Brain could potentially keep information on when making decisions for the next move of the Humanic in the world. 

Certain game modes will allow the brain to be updated on a Humanic. Each Humanic move is represented as a Server tick. This server tick will depend on the game mode. A server tick allows for a number of actions by the Humanic. A Humanic will be given a maximum number of actions per server tick. Actions are limited due to the energy cells on the Humanics.

The brain is provided the Humanic by an `Execute` method. The humanic internally calls this method as part of the Humanics powered on state. When the Humanic has run out of energy, any code being executed will halt and once the Humanic has regained energy the cycle will restart. No items on the Humanic will be lost but the current logic being executed by the Humanic will have to start again.

```c#
public interface IBrain
{
    public void Execute(IHumanic me)
    {
         // TODO: write brain logic...   
    }
}
```