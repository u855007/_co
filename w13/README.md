# 第 13 週 · Nand2Tetris 作業系統（Project 12）

Jack OS 是一組在 Hack 電腦上執行的函式庫。它把讀鍵盤、畫圖和配置記憶體等底層操作包成 Jack 程式可以直接呼叫的 API，也提供乘除法、陣列和字串等語言需要的服務。應用程式和 OS 使用同一套 VM 函式呼叫規則，也共用同一個位址空間。課程聚焦在單一程式的執行環境，檔案系統、多工排程和權限隔離都在範圍之外。[第 12 章講義](https://drive.google.com/file/d/137PiYjt4CAZ3ROWiD0DJ8XMUbMM0_VHR/view)

## 從 Jack 程式到 Hack 硬體

1. **編譯成 VM 指令。** 應用程式可以明確呼叫 `Output.printInt`，編譯器也會替語言操作插入 OS 呼叫。`*` 和 `/` 分別轉成 `Math.multiply` 和 `Math.divide`，建構物件時會呼叫 `Memory.alloc` 配置欄位空間，字串常值則由 `String.new` 和多次 `String.appendChar` 建立。[第 12 週編譯器](../w12/JackCompiler.py)
2. **啟動 OS。** 在 Hack 硬體上，VM 翻譯器產生的啟動程式先將堆疊指標 `SP` 設為 `256`，再呼叫 `Sys.init`。本倉庫隨附的 `Sys.vm` 依序初始化 `Memory`、`Math`、`Screen`、`Output` 和 `Keyboard`，然後呼叫 `Main.main`。先初始化堆積區是因為 `Math.init` 的次方表和 `Output.init` 的字型表都需要配置陣列。`Main.main` 返回後，`Sys.halt` 會進入無窮迴圈。[第 12 章講義，第 141 頁](https://drive.google.com/file/d/137PiYjt4CAZ3ROWiD0DJ8XMUbMM0_VHR/view#page=141) · [隨附的 Sys.vm](../tools/OS/Sys.vm)
3. **執行程式和 OS。** VM Emulator 可以直接跑 `.vm`。要在 Hack CPU 上執行，則把應用程式與 OS 的 `.vm` 一起翻譯成 Hack 組合語言，再組譯成機器碼。兩條路徑使用相同的 Jack API。[Project 8](https://www.nand2tetris.org/project08) · [Project 12](https://www.nand2tetris.org/project12)

## 八個類別如何分工

| 類別 | 負責的工作 | 與其他模組的關係 |
| --- | --- | --- |
| [Memory](https://github.com/ccc115a/co/blob/main/nand2tetris/12/Memory.jack) | 讀寫指定 RAM 位址、配置及回收堆積區 | `alloc`、`deAlloc` 支援陣列與物件的生命週期。 |
| [Array](https://github.com/ccc115a/co/blob/main/nand2tetris/12/Array.jack) | 提供一段連續的記憶體 | `new` 委託 `Memory.alloc`，`dispose` 把區塊交回 `Memory`。`a[i]` 由編譯器轉成對基底位址加上 `i` 的存取。 |
| [Math](https://github.com/ccc115a/co/blob/main/nand2tetris/12/Math.jack) | 整數乘法、除法、平方根、絕對值及大小比較 | 支援編譯器產生的乘除法呼叫，也供字串轉換和繪圖使用。 |
| [String](https://github.com/ccc115a/co/blob/main/nand2tetris/12/String.jack) | 儲存字元、追蹤長度與容量、轉換整數 | 字元放在 `Array` 中。`Keyboard` 用它組合輸入，`Output` 用它處理文字。 |
| [Screen](https://github.com/ccc115a/co/blob/main/nand2tetris/12/Screen.jack) | 清除螢幕及繪製像素、線、矩形、圓 | 將座標轉成螢幕記憶體的位址和位元遮罩。 |
| [Output](https://github.com/ccc115a/co/blob/main/nand2tetris/12/Output.jack) | 管理游標及輸出字元、字串、整數 | 將字型點陣寫入和 `Screen` 共用的螢幕記憶體。 |
| [Keyboard](https://github.com/ccc115a/co/blob/main/nand2tetris/12/Keyboard.jack) | 取得按鍵碼、讀取字元、整行文字和整數 | 輪詢鍵盤映射位址，透過 `Output` 回顯，再以 `String` 儲存或轉換輸入。 |
| [Sys](https://github.com/ccc115a/co/blob/main/nand2tetris/12/Sys.jack) | 初始化、延遲、錯誤回報與停止執行 | `wait` 以迴圈消耗時間，所以延遲會隨執行速度改變。`error` 顯示錯誤碼後呼叫 `halt`。 |

## 記憶體配置與回收

Hack 每個記憶體字有 16 個位元。`Memory.peek(address)` 和 `Memory.poke(address, value)` 透過基底位址為 `0` 的陣列讀寫指定位置，因此同一種陣列定址方式也能存取記憶體映射的裝置。[第 12 章講義，第 47–61 頁](https://drive.google.com/file/d/137PiYjt4CAZ3ROWiD0DJ8XMUbMM0_VHR/view#page=47)

| 位址 | 用途 |
| --- | --- |
| `0–255` | VM 指標、暫存區及靜態變數等低位址區域 |
| `256–2047` | VM 堆疊預留範圍 |
| `2048–16383` | 堆積區（heap），存放物件及陣列 |
| `16384–24575` | 螢幕的 8192 個記憶體字 |
| `24576` | 鍵盤目前的按鍵碼，沒有按鍵時為 `0` |

課程的 `Memory.jack` 將空閒區塊串成鏈結串列。每個空閒區塊的開頭記錄區塊總長度和下一個空閒區塊的位址。`alloc(size)` 使用最佳適配（best fit），從能容納請求的區塊中挑選最小的一個。若剩餘空間足以保留為空閒區塊，就切出所需空間並更新串列。已配置區塊在資料前保留一個字記錄長度，回傳的是資料的起始位址。[課程的 Memory.jack](https://github.com/ccc115a/co/blob/main/nand2tetris/12/Memory.jack)

`deAlloc` 根據資料位址找到區塊標頭，按位址順序將區塊放回空閒串列，並合併緊鄰的空閒區塊。例如，若釋放的區塊正好填補兩段空閒空間之間的缺口，三段就能合成一段較大的連續空間。回收由程式主動呼叫 `dispose` 或 `deAlloc` 觸發。上述區塊格式對應課程的 Jack 原始碼，隨附的 `Memory.vm` 採用兩個字的區塊標頭。[課程的 Memory.jack](https://github.com/ccc115a/co/blob/main/nand2tetris/12/Memory.jack) · [隨附的 Memory.vm](../tools/OS/Memory.vm)

## 乘除法、平方根與字串

- **乘法。** 逐一檢查乘數的 16 個位元。第 `j` 個位元為 `1` 時，就加上被乘數的 `2^j` 倍。每前進一位，將目前的倍數加上自己即可。例如 `6 × 7 = 6 + 12 + 24 = 42`。[課程的 Math.jack](https://github.com/ccc115a/co/blob/main/nand2tetris/12/Math.jack)
- **除法和平方根。** 除法透過倍增除數、遞迴求商，再依餘數決定商的最低位。以正整數 `13 ÷ 3` 為例，先求 `13 ÷ 6` 得到 `2`，回到原問題時得到候選商 `4`，剩餘的 `1` 小於 `3`，所以商就是 `4`。平方根則從高位到低位嘗試加入 `2^j`，只在候選值的平方沒有超過輸入時保留該位。這些運算使用 16 位元整數，實作時需要處理溢位和除以零等邊界情況。[第 12 章講義，第 20–43 頁](https://drive.google.com/file/d/137PiYjt4CAZ3ROWiD0DJ8XMUbMM0_VHR/view#page=20)
- **字串與整數互轉。** `intValue` 先辨識開頭的負號，再依序以 `value × 10 + digit` 累積數值，遇到非數字就停止。`setInt` 反過來以除以 `10` 的商和餘數拆出十進位數字。`Output.printInt` 先用 `setInt` 產生文字，再呼叫 `printString`。[課程的 String.jack](https://github.com/ccc115a/co/blob/main/nand2tetris/12/String.jack) · [課程的 Output.jack](https://github.com/ccc115a/co/blob/main/nand2tetris/12/Output.jack)

## 螢幕和鍵盤如何工作

**圖形。** 螢幕寬 512 像素、高 256 像素，每列用 32 個字儲存。像素 `(x, y)` 對應的 RAM 位址是 `16384 + 32 × y + floor(x / 16)`，在字內的位置由 `x` 除以 `16` 的餘數決定。在本倉庫隨附的 `Screen.vm` 中，座標 `(17, 2)` 位於 `RAM[16449]`，遮罩是 `2`。以 OR 可將該像素設黑，以 AND 搭配反相遮罩可將它設白，兩種操作都保留同一個字中的其他像素。[第 12 章講義，第 64–99 頁](https://drive.google.com/file/d/137PiYjt4CAZ3ROWiD0DJ8XMUbMM0_VHR/view#page=64) · [隨附的 Screen.vm](../tools/OS/Screen.vm)

斜線用整數誤差累積決定下一步的方向。矩形可逐列畫水平線，圓也可以逐列畫。對中心 `(cx, cy)`、半徑 `r` 的圓，離中心列 `dy` 的半寬是 `floor(sqrt(r² - dy²))`，因此只要填滿那一列從 `cx - 半寬` 到 `cx + 半寬` 的範圍。[課程的 Screen.jack](https://github.com/ccc115a/co/blob/main/nand2tetris/12/Screen.jack)

**文字。** `Output` 將畫面分成 23 列、64 欄的字元格，每格寬 8 像素、高 11 像素。印字時依字元碼查表，把每列的點陣寫到游標對應的螢幕位置，再移動游標。每個螢幕字容納一列中的兩個字元格，所以更新其中半個字時需要用遮罩保留另一半。[第 12 章講義，第 103–113 頁](https://drive.google.com/file/d/137PiYjt4CAZ3ROWiD0DJ8XMUbMM0_VHR/view#page=103) · [隨附的 Output.vm](../tools/OS/Output.vm)

**輸入。** `keyPressed` 讀取 `RAM[24576]`。`readChar` 持續檢查該位置，等到按鍵按下又放開才回顯並傳回按鍵碼。`readLine` 重複讀取字元並加入緩衝區，遇到退格碼 `129` 就移除最後一個字元，遇到換行碼 `128` 就回傳這一行。`readInt` 再呼叫 `String.intValue` 解析它。[課程的 Keyboard.jack](https://github.com/ccc115a/co/blob/main/nand2tetris/12/Keyboard.jack)

例如，Jack 程式執行 `do Output.printInt(6 * 7);` 時，編譯器先產生 `call Math.multiply 2`，算出的 `42` 隨即成為 `Output.printInt` 的參數。`Output` 將它轉成字元 `4` 和 `2`，查表取得點陣後寫進螢幕記憶體，畫面就會出現 `42`。[第 12 週編譯器](../w12/JackCompiler.py) · [隨附的 Output.vm](../tools/OS/Output.vm)

## 如何跟著觀察與測試

本倉庫的 [`12/`](../12/) 包含 Project 12 的 Jack 作業骨架和各類別的測試，完整的預編譯 OS 放在 [`tools/OS/`](../tools/OS/)。上面的演算法也對照了課程 GitHub 上的 Jack 原始碼。課程範例的 `Sys.jack` 把 `Memory.init` 排在 `Math.init` 和 `Output.init` 之後，但這兩個初始化流程會先配置陣列。實際的啟動順序可從隨附的 `Sys.vm` 追蹤。[課程的 Sys.jack](https://github.com/ccc115a/co/blob/main/nand2tetris/12/Sys.jack) · [隨附的 Sys.vm](../tools/OS/Sys.vm)

- **單元測試。** 將要測試的 OS 類別與對應目錄中的 `Main.jack` 放在同一個資料夾編譯，再用 VM Emulator 載入。模擬器優先執行載入的 VM 函式，其他 OS 呼叫可由內建實作處理。`ArrayTest`、`MathTest`、`MemoryTest` 可用 `.tst` 與 `.cmp` 比對結果。`StringTest`、`OutputTest` 和 `ScreenTest` 可對照參考畫面，`KeyboardTest` 和 `SysTest` 則需要鍵盤操作。[Project 12 測試說明](https://www.nand2tetris.org/project12)
- **整合測試。** 從倉庫根目錄執行 `python .\w12\verify_project11.py`，既有測試會把 Jack 範例編譯成 VM，再搭配隨附的 OS 執行。其中 Pong 測試會模擬方向鍵，檢查球拍擊球後分數是否變成 `1`。測試程式在暫存目錄縮短 Pong 的延遲，讓測試集中驗證輸入、繪圖、文字輸出與遊戲邏輯的配合。[既有整合測試](../w12/verify_project11.py)

本次以隨附的八個 `.vm` 類別執行 `ArrayTest`、`MathTest` 和 `MemoryTest`，各跑 300 萬個 VM 步驟後，RAM 結果皆符合 `.cmp`。在這個配置下，`MemoryTest` 執行原腳本的 100 萬步時，結果欄位仍為 `0`。上述整合測試的六個範例也全數通過。

## 參考資料

- [課程 GitHub · Project 12 Jack 原始碼與測試](https://github.com/ccc115a/co/tree/main/nand2tetris/12)
- [Nand2Tetris · 第 12 章講義 Operating System](https://drive.google.com/file/d/137PiYjt4CAZ3ROWiD0DJ8XMUbMM0_VHR/view)
- [Nand2Tetris · Project 12 規格與測試流程](https://www.nand2tetris.org/project12)
