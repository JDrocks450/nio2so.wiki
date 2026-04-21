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

# [RoomProtocol.cs](https://github.com/JDrocks450/nio2so/blob/88ca3c67e4b54aca5c0a3f416b45b4941899f906/nio2so.Voltron.PreAlpha.Protocol/Regulator/RoomProtocol.cs)

## TSOProtocolHandler

Incoming PDU CLSID | Method Name | Parameters
-- | -- | --
LIST_ROOMS_PDU | LIST_ROOMS_PDU | TSOVoltronPacket PDU
LOT_ENTRY_REQUEST_PDU | LOT_ENTRY_REQUEST_PDU | TSOVoltronPacket PDU
DESTROY_ROOM_PDU | DESTROY_ROOM_PDU | TSOVoltronPacket PDU
DETACH_FROM_ROOM_PDU | DETACH_FROM_ROOM_PDU | TSOVoltronPacket PDU
CHAT_MSG_PDU | CHAT_MSG_PDU | TSOVoltronPacket PDU

## TSOProtocolDatabaseHandler

Incoming PDU CLSID | Method Name | Parameters
-- | -- | --
GetHouseLeaderByLotID_Request | GetHouseLeaderByLotID_Request | TSODBRequestWrapper PDU

# [InboxServiceProtocol.cs](https://github.com/JDrocks450/nio2so/blob/88ca3c67e4b54aca5c0a3f416b45b4941899f906/nio2so.Voltron.PreAlpha.Protocol/Regulator/InboxServiceProtocol.cs)

Incoming PDU CLSID | Method Name | Parameters
-- | -- | --
GET_MPS_MESSAGES_PDU | GET_MPS_MESSAGES_PDU | TSOVoltronPacket PDU
FLASH_MSG_PDU | FLASH_MESSAGE_PDU | TSOVoltronPacket PDU

<hr data-path-to-node="7" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h3 data-path-to-node="8" style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Protocol Regulator Logic:</h3><ul data-path-to-node="9" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li><p data-path-to-node="9,0,0"><b data-path-to-node="9,0,0" data-index-in-node="0">Inbox Lifecycle:</b><span class="Apple-converted-space"> </span>The<span class="Apple-converted-space"> </span><code data-path-to-node="9,0,0" data-index-in-node="21">GET_MPS_MESSAGES_PDU</code><span class="Apple-converted-space"> </span>handler follows a "fetch-and-clear" pattern. It downloads all pending messages for the avatar from the data service, transmits them to the client as individual flash packets, and then immediately calls<span class="Apple-converted-space"> </span><code data-path-to-node="9,0,0" data-index-in-node="244">ClearInboxMessages</code><span class="Apple-converted-space"> </span>to empty the server-side queue.</p></li><li><p data-path-to-node="9,1,0"><b data-path-to-node="9,1,0" data-index-in-node="0">Flash Message Routing:</b><span class="Apple-converted-space"> </span>The<span class="Apple-converted-space"> </span><code data-path-to-node="9,1,0" data-index-in-node="27">FLASH_MESSAGE_PDU</code><span class="Apple-converted-space"> </span>logic differentiates between two types of communication:</p><ul data-path-to-node="9,1,1"><li><p data-path-to-node="9,1,1,0,0"><b data-path-to-node="9,1,1,0,0" data-index-in-node="0">SMS:</b><span class="Apple-converted-space"> </span>Attempts a real-time delivery using<span class="Apple-converted-space"> </span><code data-path-to-node="9,1,1,0,0" data-index-in-node="41">TrySendTo</code>. If the recipient is online and the packet sends successfully, it confirms back to the sender.</p></li><li><p data-path-to-node="9,1,1,1,0"><b data-path-to-node="9,1,1,1,0" data-index-in-node="0">Letter:</b><span class="Apple-converted-space"> </span>Persists the message to the database via<span class="Apple-converted-space"> </span><code data-path-to-node="9,1,1,1,0" data-index-in-node="49">SendInboxMessageToAvatar</code><span class="Apple-converted-space"> </span>for later retrieval, acting as an offline mailing system.</p></li></ul></li><li><p data-path-to-node="9,2,0"><b data-path-to-node="9,2,0" data-index-in-node="0">Data Conversion:</b><span class="Apple-converted-space"> </span>The class includes helper methods<span class="Apple-converted-space"> </span><code data-path-to-node="9,2,0" data-index-in-node="51">ToLetter</code><span class="Apple-converted-space"> </span>and<span class="Apple-converted-space"> </span><code data-path-to-node="9,2,0" data-index-in-node="64">FromLetter</code><span class="Apple-converted-space"> </span>to bridge the gap between the network-layer<span class="Apple-converted-space"> </span><code data-path-to-node="9,2,0" data-index-in-node="119">TSOFlashMessagePDU</code><span class="Apple-converted-space"> </span>and the data-service-layer<span class="Apple-converted-space"> </span><code data-path-to-node="9,2,0" data-index-in-node="165">Letter</code><span class="Apple-converted-space"> </span>object.</p></li></ul>

# SearchProtocol.cs

## TSOProtocolDatabaseHandler

Incoming PDU CLSID | Method Name | Parameters
-- | -- | --
SearchExactMatch_Request | SearchExactMatch_Request | TSODBRequestWrapper PDU
Search_Request | Search_Request | TSODBRequestWrapper PDU

## Implementation Details:

* **Unified Logic:** Both exact and wildcard searches are routed through `UnifiedSearchHandler`. This method determines the search type by checking the object type (`TSOExactSearchRequest`) and then awaits the results from the data service.

* **Category Mapping:** The search utilizes the `TSO_PreAlpha_Categories` enum, which is converted to a string before being sent to the `nio2soVoltronDataServiceClient`.

* **Search Results:** The results are mapped from the data service IDs and names into `TSOSearchResultStruct` objects before being packaged into either a `TSOExactSearchResponse` or a standard `TSOSearchResponse`.
