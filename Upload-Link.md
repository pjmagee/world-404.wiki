Each registered user will potentially be able to create many humanics per game, depending on the game mode.

Each Humanic can have their own unique brain. Some humanics may be better optimised at navigation, other humanics may be better at gathering, some better at defence. 

An Upload link represents the link between the brain logic that was uploaded and the Humanic to which that logic should be applied to.

```c#
public interface IUploadLink
{
     IUser User { get; }
     IHumanic Humanic { get; }
     IBrain Brain { get; }
}
```

Each game mode will have different rules about how often a player may re-upload a new version of their brain to the same Humanic, the ability to upload new versions of a brain will generally scale with the difficulty of the game mode.

The upload link denotes the connection between the Humanic and the user by the Satellite network.