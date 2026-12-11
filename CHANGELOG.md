## 1.3.54

適用遊戲 1.0.1 系列。修正模組差異太多時清單顯示空白、加入未完成卻長期佔用名額，以及店鋪尚未載入就能提交物品操作的問題。

Updated for game 1.0.1. Large mod mismatches retain useful details. Incomplete joins release their slots after a timeout. Item requests wait for the guest scene to be ready before they can be accepted.

## 1.3.53

繁體中文
• 修正朋友啟用大量模組時，房主可能在比對模組之前就中斷連線。加入時只傳一次模組清單。
• 店鋪同步經 Steam 傳送時改用較小的分塊，讓低速連線可以更早收到資料，降低仍在傳送卻被判定逾時的機會。

English
• Fix valid large mod lists being rejected during join, and remove duplicate mod identifiers from the handshake.
• Send large shop updates in smaller Steam messages so slow connections can deliver data before the receive timeout.

## 1.3.52 — Steam channel cleanup and accurate error history

- A stale Steam channel owner can no longer close a replacement connection to the same peer. Reconnecting disposes the previous owner first; leaving the Steam route clears its accepted host.
- Close only ShopTogether's Steam channel, preserving other mods' channels with that peer.
- Persist each error's event-time version, build, game version, role and UTC time. Previously stored entries without this information are explicitly marked historical/unknown rather than labelled as new-version failures.
- Include missing/extra mods and both versions in mismatch errors. Retain failed-join and host-side peer-disconnect reasons in the existing local report.

### 繁體中文

- 修正舊 Steam 連線物件清理時可能誤關新連線；重建連線會先清掉舊物件，放棄 Steam 路徑後會清除舊的接受對象。
- 斷線只關閉本模組的 Steam 通道，避免一併關掉其他模組使用的通道。
- 錯誤紀錄保留發生時的版本、編譯識別碼、遊戲版本、主客端角色與時間。沒有這些資料的舊紀錄會標示來源版本不明，不再套用目前版本。
- 模組不一致的錯誤附上缺少、多開的模組和雙方版本；加入失敗及房主收到的朋友斷線原因，也會留在原有的本機回報內。

### Verification / 核對範圍

One expanded `issue1328` run passed on both isolated game processes, including a real TLS host/guest join and process restart. Controlled Steam API checks verified stale/replacement ownership, channel-specific cleanup, cleared acceptance, buffered receive progress and genuine error-4 propagation. Native refusal handling preserved mismatch details at EOF. Real mouse clicks on the isolated desktop verified report copy/clear after restart; redaction, deduplication and size limits passed. The production scanner passed, and live preferences, saves and the subscribed DLL were unchanged by testing. The reported external-network disconnect and old Smart Inventory Arrange 3.17.63 exception were not reproduced; this release does not claim all such incidents are fixed.

## 1.3.51 — Smart Arrange shortcuts, feedback and storage pages

- Forward the guest's native Smart Arrange undo shortcut to the host. It refers to that player's retained undo group, so a later arrangement by somebody else cannot be undone accidentally.
- Relay asynchronous sorting refusal, failure and cancellation results to the requesting player, with localized messages.
- Run page occupancy checks in the requested page. Reuse Storage Pages' native item/cell filter during asynchronous sorting and undo; its older Smart Arrange entry point no longer covered the installed sorter.

### 繁體中文

- 朋友的智慧整理復原快捷鍵改由房主執行，只能復原自己的有效整理紀錄；紀錄已失效會回覆原因。
- 整理途中失敗、取消或物品變動時，原因會送回操作的朋友。
- 分頁倉庫的佔用檢查、整理和復原都使用原操作頁面，不受房主目前瀏覽頁面影響。

### Verification / 核對範圍

The final `release1351` run completed on both isolated game processes with Smart Inventory Arrange 3.17.76 and ShopStoragePages 1.2.2. It verified 12 valid second-page items sorted while an item on the first page retained its host lease; only those 12 items entered the native solver. The guest's native `StartLatest` entry restored the exact original layout on the host and replicated it, while a later host arrangement could not be undone by the guest. A controlled native snapshot rejection inside the real async sorting coroutine reached the guest as a localized reason. Production scanning passed. These are same-machine, isolated process tests, not physical keyboard input or real external-network reproduction. Live saves and subscribed Workshop files were unchanged by the test.

## 1.3.50 — Grouped undo ownership

- Follow-up review found that Smart Inventory Arrange can undo multiple containers as one group. Check every affected container and its items before starting and while awaiting the commit; a held item in another container must block the entire undo.
- A refused undo keeps its original undo state, so it can proceed after the other player releases the item.
- Includes all 1.3.49 transport, sorting and refusal-message changes.

### 繁體中文

- 交叉檢查發現智慧整理的復原可能包含多個容器，現在會檢查整筆復原涉及的全部物品，避免另一個容器裡被人拿著的東西被搬走。
- 拒絕復原時保留原本的復原資料，放開物品後可以再操作。
- 包含 1.3.49 的連線判斷、智慧整理轉送與拒收提示修正。

### Verification / 核對範圍

The expanded `release1349` suite completed on both isolated game processes with the 1.3.50 build. It covered two actual native Smart Inventory Arrange container transactions grouped for undo: a friend's undo from the first container was refused while the host held an item in the second, then completed after release. Native water-filter refusal and successful guest pure-water sales were checked, along with the earlier controlled Steam progress, failure, queue-capacity and host sorting cases. No host diagnostics occurred. The production scan and GNU RuntimeProbe string exclusion passed. The player's real external-network incident and old Smart Inventory Arrange 3.17.63 remain outside this local verification.

## 1.3.49 — Steam progress and smart-arrange compatibility

- Reliable data already buffered and being consumed now counts as receive progress. Draining a large snapshot no longer immediately triggers the 60-second silence disconnect. Steam route requests from an existing accepted peer are acknowledged without replacing its protocol stream. Real P2P failures still close the connection safely.
- Added host-side forwarding for Smart Inventory Arrange's context-menu arrangement, including keep-container mode. Asynchronous work retains the requesting player's context; occupied inventories are refused, and the host's resulting layout is synchronized to friends. Integration uses the official ModReflect API and an optional `smart_inventory_arrange` prerequisite.
- Water sales now explain the native filter-inside refusal instead of only showing a generic rejection. Purity, customer preferences and game purchase rules remain authoritative.
- Long third-party error headers no longer push the actual primary exception out of the existing short report. Reports remain local until the player chooses to copy them; no automatic upload was added.

### 繁體中文

- 修正大量同步資料仍在處理時，可能被誤判為 60 秒沒收到資料而斷線。Steam 再次要求與已接受的朋友建立路徑時會正常回應；真正的連線失敗仍會中止，不會忽略可能缺包的狀況。
- 智慧整理右鍵操作改由房主執行，再同步排列給朋友；有人拿著其中的物品時會回覆拒絕原因。保留容器模式也使用同一路徑，透過官方允許的介面整合。
- 純水若因瓶內仍有濾芯而被原版客人拒收，現在會提示先拿出濾芯，沒有放寬水質或收購規則。
- 改善過長的其他模組錯誤摘要，優先保留真正的例外原因。沒有新增自動上傳資料。

### Verification / 核對範圍

`release1349` completed on both local game processes on an isolated Windows desktop. Controlled Steam tests covered delayed backlog consumption, real silence, an existing-peer route request, error 4, bounded receive capacity and ordered delivery. Smart Inventory Arrange 3.17.76 from its official Workshop item executed a friend's request on the host, synchronized all twelve item positions, and refused a second request while the host held an item. A native pure-water sale completed on the host and the exact cash/item outcome reached the friend. No host diagnostics were reported. The production game scan passed without `reflection-external`; GNU `strings -a ShopTogether.dll | grep -c RuntimeProbe` returned `0`.

這是本機雙程序與受控 Steam 介面測試，不是兩個帳號的真實外網重現；沒有宣稱找出玩家原先每次斷線的原因。智慧整理實測版本為 3.17.76，玩家回報的舊版 3.17.63 未實測。本輪沒有重跑全部歷史套件或所有模組組合。

## 1.3.48 — Official reflection API migration

- Replaced computed reflection targets with the game-approved `ModReflect` API; ordinary game-type reflection remains explicit and scanner-readable. The production DLL no longer needs `reflection-external`.
- Preserved host-authoritative actions, separate menus/cursors and existing bartender, company, storage-page and overflow integrations. The four optional integration mods are declared as prerequisites to authorize cross-mod access; missing integrations do not stop ShopTogether from loading.
- Fixed a machine-setting bug found during the migration checks: after applying a batch, the host now runs the native shape/state refresh, so a selected chemical recipe becomes active as well as being synchronized.
- Customer movement uses DOTween's public pause API, including on the current stable game where `ModReflect` does not yet allow DOTween.
- Updated the game-version declaration to `1.0.0` as requested by the official API guide. No changes to the transport protocol's permission checks or player save format.

### 繁體中文

- 改用遊戲官方允許的反射介面，正式 DLL 不再需要 `reflection-external`，處理 12 月 10 日更新的拒載風險。
- 保留房主運算、各自選單與游標，以及酒吧、公司、主倉分頁和溢出倉儲的相容功能。四個相容模組列入官方允許存取的前置清單，沒有安裝它們仍可使用多人功能，但遊戲會顯示缺少前置的提醒。
- 修正測試中發現的機台設定問題：房主寫入整批設定後，會更新機台實際使用的狀態，避免化學配方名稱已同步、機台卻仍判定未設定。
- 客人移動改用 DOTween 的公開介面暫停，兼顧目前穩定版遊戲。
- 本次不變更連線操作權限檢查或存檔格式。其他模組本身仍須各自符合遊戲的新安全規則。

# 更新紀錄 / Changelog

## 1.3.47 — 2026-11-23

- 修正大量同步資料堆積時，客機可能被模組判成連線失敗；現在會等資料消化後再繼續接收。
- 修正物品交換槽位或替換舊物品時，客機可能同步失敗。
- 修正全員出門時，尚未關閉的背包選擇畫面可能讓操作持續被鎖住。
- 修正錄音機、議價面板隨整個介面開關時出現的介面排序錯誤。
- 遊戲正常關閉時，不再把載入器一併關閉記成遊玩中的模組故障；遊戲中真的發生的錯誤仍會記錄。
- 加入遭拒且連線隨即關閉時，保留已收到的拒絕原因；Steam 回報的連線失敗原因也會保留。
- 水純度異常增加實際呼叫來源及水量紀錄。原回報的觸發原因仍未定位，沒有改動水質計算，也不宣稱已修好。

### English

- Wait for the guest to process buffered sync data instead of treating a full local receive queue as a connection failure.
- Fix guest synchronization failures when items swap slots or replace an old occupant.
- Close an outstanding backpack-choice window when the group leaves, releasing its input lock.
- Defer recorder and negotiation panel reordering until parent-interface activation has finished.
- Do not record the native loader's normal application-shutdown message as an in-game mod failure. Actual in-session errors are still reported.
- Preserve an already-received join refusal when the connection closes immediately afterward, and retain Steam's connection-failure reason.
- Add caller and liquid-quantity context to water-classification errors. The original player's trigger remains unlocated; water calculations are unchanged and this is not claimed as a fix.

## 1.3.46 — 2026-11-22

- 修正已過期的物品占用，仍可能被遲到的續期重新延長，讓房主繼續被擋住。
- 房主記住的操作權失效時，現在會重新取得，不再拿舊的操作權搬物品。
- 沒有其他玩家占用、只是操作權失效時，改成提示「操作權已失效，請放開物品再重新操作」。
- 修正房主一次取得多件物品的操作權時，部分失敗卻留下占用，可能持續擋住朋友的問題。

已完成相關本機雙人驗證，包含過期處理、群組放開、背包、重新同步、強制直連斷線及重新加入。玩家回報的所有持續拖不動情況尚未在原環境重現，本次不宣稱全部解決。

### English

- Fixed expired item holds being extended by a late renewal, potentially continuing to block the host.
- The host now reacquires item control when its cached permission is no longer valid.
- An expired permission without another player holding the item now asks you to release it and try again, instead of saying another player is using it.
- Fixed failed multi-item control acquisition leaving earlier holds behind and potentially blocking guests.

Local two-process checks covered expiry, group release, backpacks, resync, forced direct-connection loss and rejoining. Not all reported persistent drag failures have been reproduced in players' environments; this release does not claim to resolve them all.

## 1.3.45 — 2026-11-20

- 修正房主在垃圾場拾荒時，搜尋次數用了，物品卻沒有出現在地上的問題。
- 修正朋友從遊戲選單回主畫面後，模組仍繼續同步店內資料，可能引發錯誤或斷線的問題。
- 機台畫面等待連線及場景準備完成後才更新。
- 修正物品狀態改變、交易尚未結束等操作拒絕，被誤顯示成「其他玩家使用中」；現在保留實際拒絕原因。

### English

- Fixed host scavenging consuming a search without placing the generated items on the ground.
- Stop guest synchronization before returning through the game's main-menu button, avoiding updates to a shop scene that is being unloaded.
- Wait for the connection and shop scene to be ready before refreshing machine panels.
- Stop mislabeling rejected item actions, such as changed item state or pending dialogue, as another player using the item. Show the actual refusal reason.

## 1.3.44 — 2026-11-17

- 修正房主晚上出門時，背包選不到、連垃圾袋選項都不見的問題。
- 修正朋友看到顧客突然出現、突然消失；現在會跟著房主顯示進店與離店的移動。
- 修正對話連續推進時，朋友漏掉前面一兩句的問題；重新同步也不會重播已顯示的同一句。
- 避免顧客移動同步干擾中槍、變色與倒下動畫。
- 維持全員同行，以及雙手槽位、背包和地面物品共用的規則。

### English

- Fixed the host being unable to choose an outing backpack or see the garbage-bag option.
- Guests now see customers moving into and out of the shop instead of appearing or disappearing instantly.
- Preserved dialogue lines when the host advances several lines between updates. Resync does not replay the same displayed line.
- Kept customer movement updates from overriding the local wounded and falling animations.
- Travel remains shared, as do hand slots, the backpack and ground items.
