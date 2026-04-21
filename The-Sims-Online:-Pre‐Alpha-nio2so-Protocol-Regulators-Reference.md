This reference material is generated from [this directory in the repo.](https://github.com/JDrocks450/nio2so/tree/88ca3c67e4b54aca5c0a3f416b45b4941899f906/nio2so.Voltron.PreAlpha.Protocol/Regulator)

# [AvatarProtocol.cs](https://github.com/JDrocks450/nio2so/blob/88ca3c67e4b54aca5c0a3f416b45b4941899f906/nio2so.Voltron.PreAlpha.Protocol/Regulator/AvatarProtocol.cs)

```
    /// <summary>
    /// Handles incoming requests related to the Avatars and their DB operations
    /// </summary>
    [TSORegulator("AvatarProtocol")]
    internal class AvatarProtocol : TSOProtocol
```

Incoming PDU CLSID | Parameter(s) | Associated Action CLSID
-- | -- | --
GetCharByID_Request | TSODBRequestWrapper PDU | GetCharByID_Request
SetCharByID_Request | TSODBRequestWrapper PDU | SetCharByID_Request
GetCharBlobByID_Request | TSODBRequestWrapper PDU | GetCharBlobByID_Request
GetBookmarks_Request | TSODBRequestWrapper PDU | GetBookmarks_Request
SetBookmarks_Request | TSODBRequestWrapper PDU | SetBookmarks_Request
InsertNewCharBlob_Request | TSODBRequestWrapper PDU | InsertNewCharBlob_Request
SetCharBlob_Request | TSODBRequestWrapper PDU | SetCharBlob_Request
DebitCredit_Request | TSODBRequestWrapper PDU | DebitCredit_Request
SetMoneyFields_Request | TSODBRequestWrapper PDU | SetMoneyFields_Request
GetRelationshipsByID_Request | TSODBRequestWrapper PDU | GetRelationshipsByID_Request
GetReversedRelationshipsByID_Request | TSODBRequestWrapper PDU | GetReversedRelationshipsByID_Request