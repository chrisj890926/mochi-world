<div align="center">

# Mochi World ・ Mochi 大世界

[English](#english) ・ [繁體中文](#繁體中文)

<img src="images/mochi-world.webp" width="960" alt="Mochi the cat walks and jumps on the street below Taipei 101, crosses a red bridge by a waterfall in Hualien, then swims with a sea turtle off Xiaoliuqiu">

### [▶ Play now](https://jesuschris.pages.dev/en/games/mochi-world/) ・ [▶ 立即玩](https://jesuschris.pages.dev/games/mochi-world/)

</div>

## English

A small 3D world in your browser. Walk a cat named Mochi around Taipei 101, then travel to Hualien and Xiaoliuqiu. It's free, with nothing to install and no account.

### What you can do

- **Explore Taipei.** Chat with people on the street, ride trains, take a ferry or fly a small plane.
- **Play.** Ride the Ferris wheel, dance, try a bungee jump, or take on six timed challenges.
- **Travel.** Earn paw coins, buy a ticket and enjoy the ride.
  - **Hualien:** walk the gorge, cycle by the sea, skip stones and watch dolphins.
  - **Xiaoliuqiu:** snorkel with sea turtles, explore tide pools and photograph the sunset.
- **Collect stamps.** Each place you visit goes in your passport. Progress is saved on your device.

There's no time limit on exploring. Not sure where to go? Tap **What can I do?** or ask a local guide.

<img src="images/taipei-101.webp" width="960" alt="Mochi on a shopping street with Taipei 101 straight ahead">

| Hualien | Xiaoliuqiu |
| --- | --- |
| <img src="images/hualien.webp" width="470" alt="Mochi on a red suspension bridge in front of a waterfall with a rainbow"> | <img src="images/xiaoliuqiu.webp" width="470" alt="Mochi snorkeling over a coral reef with a sea turtle alongside"> |

### Controls

| | Phone | Computer |
| --- | --- | --- |
| Walk | Push the stick | Arrow keys or WASD |
| Look around | Drag the view | Drag the view |
| Jump | Hold **Jump**, then let go | Hold Space, then let go |
| Talk, ride or start | Tap **Interact** | E |
| Change camera | Tap 🎥 | V |
| What can I do? | Tap **What can I do?** | H |

### Devices

It's made for phones and computers and needs a recent browser with WebGL 2 (3D graphics). It has been tested on a computer at both phone and desktop sizes, and it starts in Safari's browser engine. **It hasn't been tested on a physical iPhone yet.**

<img src="images/phone-en.webp" width="280" alt="Mochi World on a phone-size screen, with a stick on the left and buttons on the right">

### Multiplayer is still in testing

In Taipei, up to 8 people can share a room and see each other walk and jump. There's no chat, and no names are shown. If the connection fails, you play solo. Hualien and Xiaoliuqiu are solo only.

### How it's built

- **JavaScript and Three.js** draw the 3D world. The characters and scenery are built in code, not loaded from 3D model files.
- **Web Audio** creates the sounds in the browser.
- **Cloudflare Pages** hosts the game. **Cloudflare Durable Objects and WebSockets** run the multiplayer rooms.
- Hualien and Xiaoliuqiu download only when you travel there.

### Built with several AI agents

I set the direction, try the game, and approve major updates before they go live. A coordinating agent hands out the work. Claude Code agents wrote most of the game, and Codex agents handled some early releases. New versions go to a preview site first, where agents run automated tests, play through the game in a browser and check the screenshots.

The city and islands are stylized, not accurate maps, and the shops are made up.

---

## 繁體中文

在瀏覽器裡玩的 3D 小世界。帶著貓咪 Mochi 逛台北 101，再搭車、坐船去花蓮和小琉球。免費，不用安裝，也不用註冊。

### 可以做什麼

- **逛台北**：和路人聊天，搭火車、高鐵、渡輪，或開小飛機。
- **玩設施**：坐摩天輪、跳舞、高空彈跳，還有六關限時挑戰。
- **去旅行**：賺貓掌幣、買車票，一路看風景。
  - **花蓮**：走峽谷、沿海騎單車、打水漂、賞海豚。
  - **小琉球**：浮潛看海龜、逛潮間帶、拍夕陽。
- **收集印章**：去過的地方會蓋進護照，進度存在自己的裝置。

散步沒有時間限制。不知道去哪裡，就按「現在可以做什麼？」，或問當地導遊。

### 操作方式

| | 手機 | 電腦 |
| --- | --- | --- |
| 走路 | 推搖桿 | 方向鍵或 WASD |
| 看四周 | 拖曳畫面 | 拖曳畫面 |
| 跳 | 按住「跳」再放開 | 按住空白鍵再放開 |
| 聊天、搭車、開始活動 | 按「互動」 | E |
| 換視角 | 按 🎥 | V |
| 現在可以做什麼？ | 按「現在可以做什麼？」 | H |

### 支援的裝置

為手機和電腦設計，需要支援 WebGL 2（網頁 3D 繪圖）的新版瀏覽器。目前在電腦上測過手機和桌機兩種畫面大小，也確認在 Safari 的瀏覽器引擎能開始遊戲。**還沒有在實體 iPhone 上測過。**

<img src="images/phone-zh.webp" width="280" alt="手機大小的 Mochi 大世界畫面：前方是台北 101，左下是搖桿，右下是互動和跳的按鈕">

### 多人連線還在測試中

在台北，一個房間最多 8 人，看得到彼此走路和跳躍。沒有聊天功能，也不會顯示名字。連不上時會改成單人玩。花蓮和小琉球只能單人玩。

### 使用的技術

- **JavaScript 和 Three.js**：畫出 3D 世界。角色和場景都用程式做出來，沒有載入 3D 模型檔。
- **Web Audio**：直接在瀏覽器裡產生音效。
- **Cloudflare Pages** 放遊戲網頁；**Cloudflare Durable Objects 和 WebSocket**（即時連線）負責多人房間。
- 花蓮和小琉球要出發時才下載。

### 和多個 AI Agent 一起開發

我決定方向、試玩，重大更新上線前由我同意。一個負責協調的 Agent 分派工作。遊戲大部分由 Claude Code Agent 寫成，Codex Agent 負責過幾次早期上線。新版本會先放到預覽網站，由 Agent 跑自動測試、在瀏覽器裡實際玩過，並檢查截圖。

城市和島嶼是示意造型，不是精確地圖；店家都是虛構的。

---

© 2026 Jesus Chris. The source code is not public. 程式碼不公開。
