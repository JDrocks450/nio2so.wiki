This reference material is generated from [this directory in the repo.](https://github.com/JDrocks450/nio2so/tree/88ca3c67e4b54aca5c0a3f416b45b4941899f906/nio2so.Voltron.PreAlpha.Protocol/Regulator)

# [AvatarProtocol.cs](https://github.com/JDrocks450/nio2so/blob/88ca3c67e4b54aca5c0a3f416b45b4941899f906/nio2so.Voltron.PreAlpha.Protocol/Regulator/AvatarProtocol.cs)

Handles a <see cref="TSOGetCharByIDRequest"/> PDU and returns the <see cref="TSODBChar"/> data item for this player using the **nio2soVoltronDataServiceClient**
```
[TSOProtocolDatabaseHandler((uint)TSO_PreAlpha_DBActionCLSIDs.GetCharByID_Request)]
public void GetCharByID_Request(TSODBRequestWrapper PDU)
```