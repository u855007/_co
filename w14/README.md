# 第 14 週　計算機結構課程總結

這門課讓我能把「程式執行」拆成一連串可以觀察的步驟。前半段，我從 NAND 開始做邏輯閘、加法器、暫存器和 RAM，再把它們接成 Hack 電腦。後半段，我回頭從 Jack 原始碼往下追，理解一行程式怎麼變成機器指令，以及一條指令怎麼改變暫存器、記憶體和畫面。

```text
Jack 原始碼 ──編譯器──→ VM 指令 ←── Jack OS 提供的函式
                           │
                        VM 翻譯器
                           ↓
                      Hack 組合語言
                           │
                         組譯器
                           ↓
                      16 位元機器碼
                           │
                           ↓
                    Hack CPU、記憶體與 I/O
                           │
                           └─ CPU 及 RAM 由暫存器、ALU 等電路組成
                                  └─ 這些電路由邏輯閘和時序元件組成
```

## 1. OS 與 Compiler

在 Jack 語法分析作業裡，我先學會把原始碼切成詞元，再依語法組成語法樹。到了編譯器，我需要用符號表記住變數的種類和索引，才能把區域變數、參數和物件欄位翻譯成正確的 VM 記憶區段。例如，區域變數會對應到 `local`，物件欄位會對應到 `this`。[第 10 章語法分析範例](../10/Square/) · [第 12 週 Jack 編譯器](../w12/README.md)

以 `Seven` 的 `do Output.printInt(1 + (2 * 3));` 為例，編譯器先放入 `1`、`2`、`3`，用 `call Math.multiply 2` 求出 `6`，再用 `add` 得到 `7`。`Output.printInt` 把整數轉成字元和點陣，最後更新螢幕記憶體。我在第 13 週也看到同樣的分工出現在其他地方。`Memory.alloc` 提供物件和陣列所需的空間，`Keyboard` 負責讀取按鍵，`Sys.init` 負責初始化並呼叫 `Main.main`。Jack OS 的這些服務和應用程式共用一套 VM 呼叫規則。[Seven 原始碼](../11/Seven/Main.jack) · [第 13 週 Jack OS](../w13/README.md)

## 2. VM 虛擬機

VM 提供了一套以堆疊為中心的指令。以 `SimpleAdd` 為例，兩個 `push` 把 `7` 和 `8` 放上堆疊，`add` 取出它們，再把 `15` 放回去。堆疊從 `256` 開始，因此執行完後 `RAM[256]` 是 `15`，`SP` 是 `257`。到了函式呼叫，VM 翻譯器還要保存回傳位址和呼叫者的區段指標，讓 `return` 能把結果交回原本的函式。`FibonacciElement` 讓我理解遞迴為什麼需要為每次呼叫保留各自的狀態。[SimpleAdd](../07/StackArithmetic/SimpleAdd/) · [FibonacciElement](../08/FunctionCalls/FibonacciElement/) · [VM 翻譯器](../虛擬機/README.md)

VM Emulator 可以直接執行 `.vm`。走 Hack CPU 的路徑時，VM 翻譯器先把應用程式和需要的 OS 函式翻成 `.asm`，組譯器再解析符號與標籤，將 A 指令和 C 指令編成 16 位元的 `.hack` 機器碼。實作完這兩步，我才看清楚 `push`、`add` 和 `call` 都要靠一串更基本的 Hack 指令完成。[Hack 組譯器](../nand2terris/assembler.py)

## 3. Machine 實體電腦的 CPU、Memory、Disk 與 I/O

CPU 負責取指與執行，主記憶體保存執行時的資料，磁碟或 SSD 持久保存程式和檔案，I/O 則讓電腦和外部裝置交換資料。以一般電腦為例，作業系統會從儲存裝置載入程式，CPU 在執行時從記憶體取得指令。課程的 Hack 模型省略了磁碟和檔案系統，機器碼載入 `ROM32K`，執行中的資料放在 `RAM16K`。[Hack Computer.hdl](../05/Computer.hdl)

Hack 把螢幕和鍵盤放在 CPU 的資料位址空間。`Fill.asm` 讀取 `24576` 的按鍵碼，再把值寫入從 `16384` 開始的螢幕區域。寫入 `-1` 會把一個字的 16 個像素全部設黑，寫入 `0` 則全部設白。這個練習讓我看到，鍵盤和螢幕之間的互動可以用一段讀寫記憶體位址的迴圈完成。[Fill.asm](../04/fill/Fill.asm) · [Memory.hdl](../05/Memory.hdl)

## 4. Register、Memory 與 ALU

以 `Add.asm` 裡的 `D=D+A` 為例，前面的指令已經讓 `D` 存著 `2`、`A` 存著 `3`。CPU 解碼後控制 ALU 做加法，並在時脈更新時把 `5` 存回 `D`。接著 `@0` 把 `A` 設為 `0`，`M=D` 就把結果寫到 `RAM[0]`。其中 `M` 代表 `A` 指向的記憶體內容。程式計數器 `PC` 平常指向下一條指令，遇到條件跳躍時，CPU 會根據 ALU 的零值與負值旗標判斷是否改用 `A` 的值。[Add.asm](../06/add/Add.asm) · [ALU.hdl](../02/ALU.hdl) · [PC.hdl](../03/a/PC.hdl)

做 `Bit`、`Register` 和 RAM 時，我學到「算出一個值」和「讓這個值留到下一個時脈」是兩件事。ALU 根據當下的輸入運算。`Bit` 透過 DFF（D 型正反器）保存一個位元，`Register` 把 16 個位元組成一個字，RAM 再用位址來選擇要讀寫的暫存器。[Bit.hdl](../03/a/Bit.hdl) · [Register.hdl](../03/a/Register.hdl) · [RAM8.hdl](../03/a/RAM8.hdl)

## 5. Gates 邏輯閘

在第一章，我先用 NAND 組出 NOT 和 AND，再用基本閘組出 XOR、Mux 和 DMux。Mux 可以依控制訊號在兩個輸入之間選一個。這個選擇電路後來同時用在暫存器的保留或更新，以及 ALU 的運算選擇。加法也是一層層組起來的，先用 XOR 和 AND 做半加器，再讓全加器接收前一位的進位，串成 16 位元加法器。回頭看 `D=D+A`，指令中的控制位元最後就是在決定資料要經過哪條電路，以及結果要寫到哪裡。[邏輯閘實作](../01/) · [HalfAdder.hdl](../02/HalfAdder.hdl) · [Add16.hdl](../02/Add16.hdl)

## 我怎麼確認每一層接得起來

- **Jack 到 VM。** 重跑第 12 週的整合測試，六個範例都通過。`Seven` 顯示 `7`，`Pong` 則驗證了方向鍵輸入和擊球後的分數更新。[第 12 週整合測試](../w12/verify_project11.py)
- **VM 到機器碼。** `SimpleAdd` 翻譯及組譯後，在 CPU Emulator 通過原有的 RAM 結果比對。把 `Seven` 和整套 OS 一起翻譯會超過 Hack 的 32K 指令容量。這次沿著 `Sys.init` 的函式呼叫逐層追蹤，只保留可由啟動程式呼叫到的函式再組譯，就能放進 ROM。CPU Emulator 執行後，螢幕記憶體的點陣符合數字 `7`，`PC` 也進入 `Sys.halt` 的迴圈。[SimpleAdd 測試](../07/StackArithmetic/SimpleAdd/SimpleAdd.tst) · [Jack OS](../tools/OS/)
- **電路測試。** `And`、`ALU` 和 `Register` 分別通過 Hardware Simulator 的比對。第 5 章 `CPU.hdl` 接到 ALU 的腳位名稱與第 2 章的介面有出入，`CPU-external.tst` 在載入時就停止。上面的機器碼結果來自 CPU Emulator，HDL 這一層則有各元件的獨立測試結果。[CPU.hdl](../05/CPU.hdl) · [ALU.hdl](../02/ALU.hdl)

以前看到程式印出 `7`，我只會想到算式和輸出函式。現在我可以沿著 VM 堆疊、機器指令、暫存器和螢幕位址，一步步解釋它怎麼出現在畫面上。我也學到怎麼找出問題在哪一層。可以先看編譯器產生的 VM 指令，再看 CPU 模擬器的 RAM 內容，最後用 HDL 測試查控制訊號或時脈更新。這是這門課裡我最想保留下來的能力。
