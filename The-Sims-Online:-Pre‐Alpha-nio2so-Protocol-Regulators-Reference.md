This reference material is generated from [this directory in the repo.](https://github.com/JDrocks450/nio2so/tree/88ca3c67e4b54aca5c0a3f416b45b4941899f906/nio2so.Voltron.PreAlpha.Protocol/Regulator)

# [AvatarProtocol.cs](https://github.com/JDrocks450/nio2so/blob/88ca3c67e4b54aca5c0a3f416b45b4941899f906/nio2so.Voltron.PreAlpha.Protocol/Regulator/AvatarProtocol.cs)

```
    /// <summary>
    /// Handles incoming requests related to the Avatars and their DB operations
    /// </summary>
    [TSORegulator("AvatarProtocol")]
    internal class AvatarProtocol : TSOProtocol
```

## TSOProtocolHandler

Incoming PDU CLSID | Method Name | Parameters
-- | -- | --
FIND_PLAYER_PDU | FIND_PLAYER_PDU | TSOVoltronPacket PDU

## TSOProtocolDatabaseHandler Handler Functions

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

# [LotProtocol.cs](https://github.com/JDrocks450/nio2so/blob/88ca3c67e4b54aca5c0a3f416b45b4941899f906/nio2so.Voltron.PreAlpha.Protocol/Regulator/LotProtocol.cs)

## TSOProtocolHandler

Incoming PDU CLSID | Method Name | Parameters
-- | -- | --
LOAD_HOUSE_PDU | LOAD_HOUSE_PDU | TSOVoltronPacket PDU

## TSOProtocolDatabaseHandler Handler Functions

Incoming PDU CLSID | Method Name | Parameters
-- | -- | --
BuyLotByAvatarID_Request | BuyLotByAvatarID_Request | TSODBRequestWrapper PDU
GetRoommateInfoByLotID_Request | GetRoommateInfoByLotID_Request | TSODBRequestWrapper PDU
GetLotList_Request | GetLotList_Request | TSODBRequestWrapper PDU
GetLotByID_Request | GetLotByID_Request | TSODBRequestWrapper PDU
GetHouseThumbByID_Request | GetHouseThumbByID_Request | TSODBRequestWrapper PDU
SetHouseThumbByID_Request | SetHouseThumbByID_Request | TSODBRequestWrapper PDU
GetHouseBlobByID_Request | GetHouseBlobByID_Request | TSODBRequestWrapper PDU
SetHouseBlobByID_Request | SetHouseBlobByID_Request | TSODBRequestWrapper PDU
SetLotByID_Request | SetLotByID_Request | TSODBRequestWrapper PDU