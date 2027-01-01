# OS-Simulator
測試的網頁: https://keshiun.github.io/OS-Simulator/
🛠️ 2. 三項任務已實作功能


Task 1: CPU Scheduling（CPU 排程模擬器）

• 演算法支援：
	• FCFS（先到先服務）
	• SJF（短工作優先－非搶先）
	• Priority（優先權排程－非搶先）
	• RR（Round Robin 輪轉排程，支援自訂 Time Quantum）
• 核心功能：
	• 動態甘特圖（Gantt Chart）：即時視覺化呈現時間軸與進程執行區塊。
	• 即時 Ready Queue 狀態顯示：步驟播放時同步呈現排隊佇列與優先順序。
	• OS 決策原因解析：每一個 Time Tick 均提供詳細的排程原因教學說明。
	• 數據連動測驗與分步診斷：自動驗證平均等待時間，並針對個別進程算錯提供提示。

Task 2: Process Synchronization（程序同步模擬器）

• 核心功能：
	• 多 Thread 交錯執行與共享變數（Counter）觀察。
	• 支援 LOAD / ADD / STORE 指令集步驟切換。
	• 提供「無鎖（Race Condition）」與「Mutex 互斥鎖」兩種對比模式。
	• 重現 Lost Update 現象與鎖機制保護。

Task 3: Page Replacement（頁面置換模擬器）

• 核心功能：
	• 自訂 Reference String 存取序列與物理 Frame 數量。
	• 支援 FIFO（先進先出）與 LRU（最近最少使用）演算法。
	• 動態呈現每次 Page Access 後的 Frame 狀態、Hit / Fault 次數與 Page Fault Rate。

🚀 3. 簡要操作方式

1. 進入系統：點擊 GitHub Pages 網址開啟 index.html 首頁。
2. Task 1（CPU 排程）：
	• 於表格中設定或新增進程參數（Arrival、Burst、Priority）。
	• 選擇排程演算法（若選 RR 可設定 Time Quantum）。
	• 點擊 「🚀 自動播放甘特圖」 觀看動畫，或點擊 「🎮 換你當 CPU 排程器！」 開啟手動偵錯模式。
3. Task 2（程序同步）：
	• 切換「無鎖」與「Mutex」模式。
	• 逐步點選執行按鈕，觀察共享變數數值變化。
4. Task 3（頁面置換）：
	• 輸入頁面存取序列與 Frame 數。
	• 點擊開始模擬，觀看 Page Fault 置換過程。

💡 4. 創意設計與視覺化亮點

• 🎮 CPU 排程「互動偵錯挑戰模式」（Task 1）
	• 學生親自扮演 CPU 排程器，當 Tick 推進時手動選擇下一個執行的進程。
	• 若選擇錯誤，系統會給予詳細的 OS 理論觀念診斷提示。
• ⚠️ OS 風險提示標籤（OS Badge）
	• 根據演算法與進程參數自動觸發情境提示（例如：FCFS 的 Convoy Effect 護航效應、Priority 的 Starvation 飢餓問題）。
• ⚔️ 四大演算法對戰比對排行榜（Task 1）
	• 一鍵將現有數據帶入 FCFS、SJF、Priority、RR，進行全演算法模擬與結果比較。
• 🔍 分步數據診斷與驗證機制
	• 學生若算錯平均等待時間，系統會拆解各進程等待時間進行分步檢查，精準指出計算錯誤的位置。

🧪 5. 測試紀錄


🔹 Task 1: CPU Scheduling 測試紀錄


測試案例	輸入參數	預期結果	實際結果
案例 A：FCFS 護航效應驗證
	• P1：Arrival=0, Burst=12, Priority=2
• P2：Arrival=1, Burst=2, Priority=1
• P3：Arrival=2, Burst=2, Priority=3	• P1 先執行 12s
• P2 (WT=11s) 與 P3 (WT=12s) 長時間等待
• 平均 WT = (0+11+12)/3 = 7.67s	• 成功印出甘特圖：P1(0–12) P2(12–14) P3(14–16)
• 顯示警示標籤「⚠️ 護航效應（Convoy Effect）」
• 平均 WT = 7.67s（完全符合）
案例 B：RR 時間片切換與佇列驗證
	• Algo = RR, Quantum = 2
• P1：Arrival=0, Burst=5
• P2：Arrival=1, Burst=3
• P3：Arrival=2, Burst=8	• Time 0–2：P1 執行 2s，剩餘 3s
• P2 (T=1)、P3 (T=2) 依序到達 Ready Queue
• Time 2：P1 未完成放回隊尾，順序為 [P2, P3, P1]	• Ready Queue 動態呈現 [P2, P3, P1]
• 甘特圖依照時間片正確切割執行區段（完全符合）


🔹 Task 2: Process Synchronization 測試紀錄


測試案例	輸入參數與執行順序	預期結果	實際結果
案例 A：重現 Lost Update（無鎖模式）
	• Initial Counter = 0, Threads = 2 (T1, T2)
• 順序：T1 LOAD ➔ T2 LOAD ➔ T1 ADD ➔ T1 STORE ➔ T2 ADD ➔ T2 STORE	• 因 T2 LOAD 到舊值 0，最終 Counter 為 1
• 發生 Lost Update 現象	• 共享變數顯示為 1
• 成功驗證同步錯誤（完全符合）
案例 B：啟用 Mutex 互斥鎖
	• Initial Counter = 0, Threads = 2, 啟用 Mutex
• 順序：T1 Lock ➔ T1 LOAD/ADD/STORE ➔ T1 Unlock ➔ T2 Lock ...	• T2 必須等待 T1 釋放鎖
• 最終 Counter 為 2	• 成功阻擋臨界區同時存取
• 最終 Counter = 2（完全符合）


🔹 Task 3: Page Replacement 測試紀錄


測試案例	輸入參數	預期結果	實際結果
案例 A：FIFO 頁面置換
	• Reference String = 7, 0, 1, 2, 0, 3, 0, 4
• Frames = 3	• Page Faults = 6 次	• 依序置換最先進入的 Frame
• 總 Faults = 6（完全符合）
案例 B：LRU 頁面置換
	• Reference String = 7, 0, 1, 2, 0, 3, 0, 4
• Frames = 3	• Page Faults = 6 次
• 置換最近最少使用的頁面	• 精確更新 Access Time
• 頁面命中與置換過程正確無誤（完全符合）


🤖 6. AI 工具使用與自我驗證紀錄

• 使用 AI 工具：ChatGPT、Gemini
• 輔助用途：協助生成 CSS 畫面排版、提供演算法邏輯參考程式碼、對錯誤程式提供 Debug 建議。

自行測試、修改與驗證內容

1. Task 1（CPU 排程）舊版程式崩潰除錯與驗證
	• 發現問題：早期測試 Task 1 時，點擊執行會直接報錯或無法顯示甘特圖。
	• 自行驗證與修改：比對發現程式直接對陣列讀取屬性導致 undefined。經調整為 result.procs.some(...) 後，親自手動輸入 3 組不同進程資料測試，確認甘特圖能穩定渲染且不會卡死。
2. Task 2（程序同步）Mutex 鎖邏輯修復
	• 發現問題：切換到「Mutex 鎖模式」時，兩個 Thread 執行後 Counter 依然被覆蓋，代表鎖未正確生效。
	• 自行驗證與修改：檢查程式發現按鈕觸發時未正確判斷 Lock 狀態。自行修正鎖的邏輯判斷後，逐步點擊按鈕驗證，確認開啟 Mutex 時最終 Counter 能正確維持在 2。
3. 輸入防呆機制與邊界條件測試
	• 自行驗證與修改：手動測試時發現若 Arrival Time 填入負數、空值或 PID 重複會導致計算異常，因此自行加入輸入驗證防呆（Alert 警告），確保只有合法數字才能開始模擬。
4. 教學文字與評語精確度修正
	• 自行驗證與修改：對照 OS 教科書內容檢查 AI 產生的演算法評語，將 Round Robin（RR）原本的「響應時間最佳」修正為「能提供良好的響應時間」，確保理論敘述精確。

📚 7. 參考網站及外部程式碼來源

• NITK OS Simulator v2：參考其排程與記憶體置換之教學互動 UI 設計理念。
• Operating System Concepts（Silberschatz et al.）：參考 CPU Scheduling 與 Synchronization 演算法標準定義。
• MDN Web Docs：參考 JavaScript ES6+ DOM 操作與 CSS Flexbox 佈局規範。
• 前端語法與 DOM 操作\*\*：[MDN Web Docs](https://developer.mozilla.org/) (JavaScript Array API、CSS Flexbox 佈局)。
