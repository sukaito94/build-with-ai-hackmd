# VLAN 入門教學

## 1. 為什麼需要 VLAN？

假設辦公室電腦、實驗室設備與訪客電腦，都連接在同一台交換器（Switch）上。雖然共用設備與線路很方便，我們仍希望依照用途，將它們分成不同的網路群組。

**VLAN（Virtual Local Area Network，虛擬區域網路）可以在共用的交換器上，劃分出不同的區域網路。**

例如，辦公室電腦使用 VLAN 10，實驗室設備使用 VLAN 20。即使接在同一台交換器上，兩組設備仍有各自的網路範圍。

這樣可以依照用途管理設備、縮小廣播的傳遞範圍，並為不同群組建立網路邊界。不同 VLAN 若需要互通，還需要透過具備路由功能的設備，並可搭配規則管理連線。

## 2. VLAN 如何分組？

交換器上連接網路線的接孔，稱為**連接埠（Port）**。我們可以指定連接埠所屬的 VLAN，讓接上的電腦加入對應群組。

網路中的設備有時需要向同一範圍內的所有設備發出訊息，這稱為**廣播（Broadcast）**。例如，電腦可能透過 ARP（Address Resolution Protocol，位址解析協定）廣播詢問，尋找某個 IP 位址對應的 MAC 位址（MAC Address，也就是區域網路內識別網路介面的位址）。

**交換器會將一般廣播限制在同一個 VLAN 內。**這個廣播可以傳遞的範圍，稱為**廣播域（Broadcast Domain）**。每個 VLAN 都形成各自的廣播域。

下圖比較設定前後，PC-A 發出的一般廣播可以到達哪些設備。兩個狀態的實體接線相同，改變的是連接埠所屬的 VLAN：

![VLAN 設定前後的廣播範圍](https://raw.githubusercontent.com/sukaito94/build-with-ai-hackmd/main/packet-tracer-vlan/images/vlan-broadcast.png)

在本次練習中，PC-A、PC-B 會加入 VLAN 10；PC-C、PC-D 會加入 VLAN 20。同一組內可互相通訊，兩組之間維持分隔。

## 3. 建立練習網路

開啟 Cisco Packet Tracer，加入一台 **2960 交換器**與四台 **PC**，將電腦分別命名為 PC-A、PC-B、PC-C、PC-D。

使用銅質直通線（Copper Straight-Through），將各台 PC 的 `FastEthernet0` 連接到交換器：

| 電腦 | 交換器連接埠 | IP 位址 | 預計所屬 VLAN |
|---|---|---|---|
| PC-A | FastEthernet0/1 | 192.168.1.11 | VLAN 10 |
| PC-B | FastEthernet0/2 | 192.168.1.12 | VLAN 10 |
| PC-C | FastEthernet0/3 | 192.168.1.21 | VLAN 20 |
| PC-D | FastEthernet0/4 | 192.168.1.22 | VLAN 20 |

依照下圖連線。圖中的顏色表示後續要設定的 VLAN 分組；剛接好線時，四個連接埠仍屬於預設的 VLAN 1。

![Packet Tracer 實體接線與預計 VLAN 分組](https://raw.githubusercontent.com/sukaito94/build-with-ai-hackmd/main/packet-tracer-vlan/images/vlan-wiring.png)

`Fa0/1` 是 `FastEthernet0/1` 的縮寫，其他連接埠以此類推。

### 設定電腦的 IP 位址

點選各台 PC，進入 **Desktop → IP Configuration → Static**，填入表中的 IP 位址。

四台電腦的其他設定相同：

```text
Subnet Mask：255.255.255.0
Default Gateway：留空
```

本練習讓四台電腦使用同一個 IP 網段，以便觀察 VLAN 設定造成的變化。實際部署時，不同 VLAN 通常會使用不同的 IP 子網路。

### 觀察設定前的連線

點選 PC-A，進入 **Desktop → Command Prompt**，輸入：

```text
ping 192.168.1.21
```

`ping` 會向指定的 IP 位址發出請求，請對方回覆，用來觀察兩台設備能否進行 IP 通訊。

目前四台電腦都位於交換器預設的 VLAN 1，因此 PC-A 可以收到 PC-C 的回覆。若第一次出現部分逾時，可以等待連線穩定後再執行一次。

## 4. 設定 VLAN

點選交換器，開啟 **CLI（Command-Line Interface，命令列介面）**。若出現初始設定對話詢問，輸入 `no`，再按 Enter。

### 建立兩個 VLAN

依序輸入：

```text
enable
configure terminal

vlan 10
exit

vlan 20
exit
```

`enable` 用來進入特權模式，`configure terminal` 用來進入設定模式。接著，`vlan 10` 與 `vlan 20` 分別建立兩個 VLAN。

VLAN 編號用來識別群組，沒有固定用途。

### 指定連接埠的歸屬

將連接 PC-A、PC-B 的連接埠分配到 VLAN 10：

```text
interface range fastEthernet 0/1 - 2
switchport mode access
switchport access vlan 10
exit
```

將連接 PC-C、PC-D 的連接埠分配到 VLAN 20：

```text
interface range fastEthernet 0/3 - 4
switchport mode access
switchport access vlan 20
exit

end
```

各指令的用途如下：

| 指令 | 說明 |
|---|---|
| `interface range` | 同時選取多個連接埠 |
| `switchport mode access` | 將連接埠設為 Access 模式，一般用來連接電腦 |
| `switchport access vlan` | 指定連接埠所屬的 VLAN |
| `exit` | 離開目前的設定層級 |
| `end` | 結束設定，回到特權模式 |

輸入以下指令，可以查看 VLAN 與連接埠的對應：

```text
show vlan brief
```

## 5. 觀察 VLAN 的分隔效果

回到 PC-A 的 **Command Prompt**，先向 PC-B 發送請求：

```text
ping 192.168.1.12
```

PC-A 與 PC-B 同屬 VLAN 10，可以互相通訊。

接著向 PC-C 發送請求：

```text
ping 192.168.1.21
```

PC-C 屬於 VLAN 20，因此 PC-A 無法收到它的回覆。

| PC-A 傳送的對象 | 設定 VLAN 前 | 設定 VLAN 後 |
|---|---|---|
| PC-B | 可以通訊 | 可以通訊，同屬 VLAN 10 |
| PC-C | 可以通訊 | 無法直接通訊，分屬不同 VLAN |

電腦的 IP 位址與實體線路都維持原樣，通訊範圍卻隨著 VLAN 設定改變。**交換器會依照連接埠的 VLAN 歸屬，將兩組設備的網路分開。**

完成後，使用 **File → Save As**，將練習儲存為 `.pkt` 檔案。
