This reference material is generated from [this directory in the repo.](https://github.com/JDrocks450/nio2so/tree/88ca3c67e4b54aca5c0a3f416b45b4941899f906/nio2so.Voltron.PreAlpha.Protocol/Regulator)

# Context

## What is a Protocol-Regulator in nio2so

_These handle incoming PDUs by their PDU Type. They can respond with one, or many PDUs._

When a PDU is received from the client in nio2so, the PDU given to the Protocol-Regulator that has a matching Handler function. These are broken-down into three types:

**All Game-Version Targeting Packs found in nio2so share this system. The code driving this functionality can be found in the Core library.**

### Protocol-Regulators can do some of the following things:
1. Respond to the Client with a PDU it forms
2. Insert a new PDU into the receiving queue (pass messages to another regulator)
3. Append a PDU to the end of the receiving queue
4. Ignore it
5. Run specialized code per-PDU type.
6. Make use of Voltron Server Services (nio2so Data Service, ClientSessionService, etc.)
7. Invoke a function of another Protocol-Regulator registered to this Voltron Server
8. Send Aries Packets (TSOTCPPacket.cs)

These regulators have a connection to the **nio2so Data Service** to supply data to the Client (as stated, is a Server Service)

## Identifying a Protocol-Regulator

```
    /// <summary>
    /// Handles incoming requests related to the Avatars and their DB operations
    /// </summary>
    [TSORegulator("AvatarProtocol")]
    internal class AvatarProtocol : TSOProtocol
```

nio2so Protocol-Regulators have the `TSORegulator` attribute and inherit [**TSOProtocol (TSORegulatorBase)**](https://github.com/JDrocks450/nio2so/blob/88ca3c67e4b54aca5c0a3f416b45b4941899f906/nio2so.TSOTCP.Voltron.Protocol/TSO/Regulator/TSORegulatorBase.cs).

# The Sims Online: Pre-Alpha nio2so Protocol:

The Pre-Alpha protocol has some special functionality not found in other Game-Version Targeting Packs (Protocols)

### Three types of Handler Functions:

1. **TSOProtocolHandler** - These are simple TSOVoltron PDUs, deriving from [**TSOVoltronPacket**](https://github.com/JDrocks450/nio2so/blob/88ca3c67e4b54aca5c0a3f416b45b4941899f906/nio2so.TSOTCP.Voltron.Protocol/TSO/TSOVoltronPacket.cs). They fall into this category if they are not one of the other two.
2. **TSOProtocolDatabaseHandler** - These are Database PDUs, they derive from [**TSODBRequestWrapper.cs**](https://github.com/JDrocks450/nio2so/blob/88ca3c67e4b54aca5c0a3f416b45b4941899f906/nio2so.Voltron.PreAlpha.Protocol/PDU/TSODBRequestWrapper.cs), which in turn derives its logic from TSOVoltronPacket, and therefore is also a TSOVoltron PDU. They have a different structure and format than a normal TSOVoltron PDU and are used primarily in Database operations, hence the name.
3. [**TSOProtocolDatablobHandler**](https://github.com/JDrocks450/nio2so/blob/88ca3c67e4b54aca5c0a3f416b45b4941899f906/nio2so.Voltron.PreAlpha.Protocol/Regulator/TSOProtocol.cs#L29) - These are used specifically in the Simulation of the game. They have [**Broadcast**](https://github.com/JDrocks450/nio2so/blob/88ca3c67e4b54aca5c0a3f416b45b4941899f906/nio2so.Voltron.PreAlpha.Protocol/PDU/Datablob/TSOBroadcastDatablobPDU.cs) and [**Transmit**](https://github.com/JDrocks450/nio2so/blob/88ca3c67e4b54aca5c0a3f416b45b4941899f906/nio2so.Voltron.PreAlpha.Protocol/PDU/Datablob/TSOTransmitDatablobPacket.cs) types of Datablob PDUs.

## Technical Reference Material

# [AvatarProtocol.cs](https://github.com/JDrocks450/nio2so/blob/88ca3c67e4b54aca5c0a3f416b45b4941899f906/nio2so.Voltron.PreAlpha.Protocol/Regulator/AvatarProtocol.cs)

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

<hr data-path-to-node="7" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h3 data-path-to-node="8" style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Implementation Details:</h3><ul data-path-to-node="9" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li><p data-path-to-node="9,0,0"><b data-path-to-node="9,0,0" data-index-in-node="0">Inbox Lifecycle:</b><span class="Apple-converted-space"> </span>The<span class="Apple-converted-space"> </span><code data-path-to-node="9,0,0" data-index-in-node="21">GET_MPS_MESSAGES_PDU</code><span class="Apple-converted-space"> </span>handler follows a "fetch-and-clear" pattern. It downloads all pending messages for the avatar from the data service, transmits them to the client as individual flash packets, and then immediately calls<span class="Apple-converted-space"> </span><code data-path-to-node="9,0,0" data-index-in-node="244">ClearInboxMessages</code><span class="Apple-converted-space"> </span>to empty the server-side queue.</p></li><li><p data-path-to-node="9,1,0"><b data-path-to-node="9,1,0" data-index-in-node="0">Flash Message Routing:</b><span class="Apple-converted-space"> </span>The<span class="Apple-converted-space"> </span><code data-path-to-node="9,1,0" data-index-in-node="27">FLASH_MESSAGE_PDU</code><span class="Apple-converted-space"> </span>logic differentiates between two types of communication:</p><ul data-path-to-node="9,1,1"><li><p data-path-to-node="9,1,1,0,0"><b data-path-to-node="9,1,1,0,0" data-index-in-node="0">SMS:</b><span class="Apple-converted-space"> </span>Attempts a real-time delivery using<span class="Apple-converted-space"> </span><code data-path-to-node="9,1,1,0,0" data-index-in-node="41">TrySendTo</code>. If the recipient is online and the packet sends successfully, it confirms back to the sender.</p></li><li><p data-path-to-node="9,1,1,1,0"><b data-path-to-node="9,1,1,1,0" data-index-in-node="0">Letter:</b><span class="Apple-converted-space"> </span>Persists the message to the database via<span class="Apple-converted-space"> </span><code data-path-to-node="9,1,1,1,0" data-index-in-node="49">SendInboxMessageToAvatar</code><span class="Apple-converted-space"> </span>for later retrieval, acting as an offline mailing system.</p></li></ul></li><li><p data-path-to-node="9,2,0"><b data-path-to-node="9,2,0" data-index-in-node="0">Data Conversion:</b><span class="Apple-converted-space"> </span>The class includes helper methods<span class="Apple-converted-space"> </span><code data-path-to-node="9,2,0" data-index-in-node="51">ToLetter</code><span class="Apple-converted-space"> </span>and<span class="Apple-converted-space"> </span><code data-path-to-node="9,2,0" data-index-in-node="64">FromLetter</code><span class="Apple-converted-space"> </span>to bridge the gap between the network-layer<span class="Apple-converted-space"> </span><code data-path-to-node="9,2,0" data-index-in-node="119">TSOFlashMessagePDU</code><span class="Apple-converted-space"> </span>and the data-service-layer<span class="Apple-converted-space"> </span><code data-path-to-node="9,2,0" data-index-in-node="165">Letter</code><span class="Apple-converted-space"> </span>object.</p></li></ul>

# [SearchProtocol.cs](https://github.com/JDrocks450/nio2so/blob/88ca3c67e4b54aca5c0a3f416b45b4941899f906/nio2so.Voltron.PreAlpha.Protocol/Regulator/SearchProtocol.cs)

## TSOProtocolDatabaseHandler

Incoming PDU CLSID | Method Name | Parameters
-- | -- | --
SearchExactMatch_Request | SearchExactMatch_Request | TSODBRequestWrapper PDU
Search_Request | Search_Request | TSODBRequestWrapper PDU

### Implementation Details:

* **Unified Logic:** Both exact and wildcard searches are routed through `UnifiedSearchHandler`. This method determines the search type by checking the object type (`TSOExactSearchRequest`) and then awaits the results from the data service.

* **Category Mapping:** The search utilizes the `TSO_PreAlpha_Categories` enum, which is converted to a string before being sent to the `nio2soVoltronDataServiceClient`.

* **Search Results:** The results are mapped from the data service IDs and names into `TSOSearchResultStruct` objects before being packaged into either a `TSOExactSearchResponse` or a standard `TSOSearchResponse`.

# [Top100Protocol.cs](https://github.com/JDrocks450/nio2so/blob/88ca3c67e4b54aca5c0a3f416b45b4941899f906/nio2so.Voltron.PreAlpha.Protocol/Regulator/Top100Protocol.cs)

## TSOProtocolDatabaseHandler

Incoming PDU CLSID | Method Name | Parameters
-- | -- | --
GetTopList_Request | GET_TOP_LIST_REQUEST | TSODBRequestWrapper DBPDU
GetTopResultSetByID_Request | GET_TOP_RESULT_SET_BY_ID_REQUEST | TSODBRequestWrapper DBPDU

<hr data-path-to-node="7" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h3 data-path-to-node="8" style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Implementation Details:</h3><ul data-path-to-node="9" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li><p data-path-to-node="9,0,0"><b data-path-to-node="9,0,0" data-index-in-node="0">Dynamic Image Conversion:</b><span class="Apple-converted-space"> </span>The class includes a unique<span class="Apple-converted-space"> </span><code data-path-to-node="9,0,0" data-index-in-node="54">TO_RLE8</code><span class="Apple-converted-space"> </span>method. Since<span class="Apple-converted-space"> </span><i data-path-to-node="9,0,0" data-index-in-node="76">The Sims Online</i><span class="Apple-converted-space"> </span>(Pre-Alpha) requires specific legacy formats, this converts modern images into<span class="Apple-converted-space"> </span><b data-path-to-node="9,0,0" data-index-in-node="171">8-bit Indexed BMPs with RLE (Run-Length Encoding)</b><span class="Apple-converted-space"> </span>compression on the fly.</p></li><li><p data-path-to-node="9,1,0"><b data-path-to-node="9,1,0" data-index-in-node="0">Resource Caching:</b><span class="Apple-converted-space"> </span>It uses a<span class="Apple-converted-space"> </span><code data-path-to-node="9,1,0" data-index-in-node="28">ConcurrentDictionary</code><span class="Apple-converted-space"> </span>to cache these encoded bytes during a single request cycle to avoid redundant processing, though it calls<span class="Apple-converted-space"> </span><code data-path-to-node="9,1,0" data-index-in-node="155">FLUSH_CACHE()</code><span class="Apple-converted-space"> </span>at the end of the<span class="Apple-converted-space"> </span><code data-path-to-node="9,1,0" data-index-in-node="187">GET_TOP_LIST_REQUEST</code><span class="Apple-converted-space"> </span>to prevent memory bloat.</p></li><li><p data-path-to-node="9,2,0"><b data-path-to-node="9,2,0" data-index-in-node="0">Format Constraints:</b><span class="Apple-converted-space"> </span>Images are explicitly cropped and clamped to a maximum size of<span class="Apple-converted-space"> </span><b data-path-to-node="9,2,0" data-index-in-node="83">96x23 pixels</b><span class="Apple-converted-space"> </span>during the conversion process to ensure they fit the UI constraints of the Top 100 list icons.</p></li><li><p data-path-to-node="9,3,0"><b data-path-to-node="9,3,0" data-index-in-node="0">Top 100 Lists:</b><span class="Apple-converted-space"> </span>The logic supports different list types (e.g., "Most Popular Places") by mapping the remote data service results into the<span class="Apple-converted-space"> </span><code data-path-to-node="9,3,0" data-index-in-node="137">TSOTop100List</code><span class="Apple-converted-space"> </span>and<span class="Apple-converted-space"> </span><code data-path-to-node="9,3,0" data-index-in-node="155">TSOTopListResultStruct</code><span class="Apple-converted-space"> </span>formats required by the client.</p></li></ul>

# [VoltronDMSProtocol.cs](https://github.com/JDrocks450/nio2so/blob/88ca3c67e4b54aca5c0a3f416b45b4941899f906/nio2so.Voltron.PreAlpha.Protocol/Regulator/VoltronDMSProtocol.cs)

## TSOProtocolHandler

Incoming PDU CLSID | Method Name | Parameters
-- | -- | --
BYE_PDU | BYE_PDU | TSOVoltronPacket PDU
CLIENT_ONLINE_PDU | CLIENT_ONLINE_PDU | TSOVoltronPacket PDU
BC_VERSION_LIST_PDU | BC_VERSION_LIST_PDU | TSOVoltronPacket PDU

## TSOProtocolDatabaseHandler
This handler manages incoming telemetry and logging from the client.

Incoming PDU CLSID | Method Name | Parameters
-- | -- | --
InsertGenericLog_Request | InsertGenericLog_Request | TSODBRequestWrapper PDU

<hr data-path-to-node="9" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h3 data-path-to-node="10" style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Implementation Details:</h3>

* `UPDATE_PLAYER_PDU` this PDU tells the client "who" the player is, their name and account ID. 

* This Protocol handles when someone disconnects from Voltron, ensuring their session is properly closed: their house they're hosting is taken offline, and they're properly marked as being offline.

* `BC_VERSION_LIST_PDU` is currently unknown what it does.

* `InsertGenericLog_Request` is sent from the Client when it wants to log something important, and it is shown in nio2so as well.