A command performs an action that has a result which may or may not affect the Humanic which executed the command. Commands will usually have good benefits associated to them but there could be certain commands that if executed could be dangerous. 

The owner of the command will generally be something like a Structure, Creature, Node or other Humanic. As the owner of a command will always be a Tangible.

Sometimes, it will make sense to destroy the owner of the command, it all depends on what the command will do.
For example, if the command is "consume", then the tangible could be deleted from the database since it was "consumed".

If the command was to collect, then the result Tangibles owner will be updated to be Tangible that picked up the item. For example a Humanic may become the new Owner, where that Tangible picked up will now appear in the Humanics inventory.

``` c#
public interface ICommand
{
    Guid ID { get; }
    IEnumerable<IIntangible> Intangibles { get; }
    void Execute();
}