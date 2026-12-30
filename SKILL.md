---
name: nnblocking
description: 恩恩的站位與鏡頭角度庫：把電影、劇場、攝影和遊戲講「人站哪裡、離鏡頭多遠、從哪個角度拍、身體朝哪裡」的專業說法，整理成景別、鏡頭角度、身體朝向、恩恩與 Boss 的相對位置、縱深分層、焦段感、構圖位置七個池子，附英文提示詞和抽籤規則。固定規則：恩恩第一次入鏡是側臉特寫，之後角度自由，但身體和視線一定朝向 Boss 的真實位置，Boss 一直留在畫面裡。使用者說「站位」「角度」「鏡頭遠近」「朝向 Boss」「nnblocking」「用 nnblocking」時使用。
---

# nnblocking：恩恩站位與鏡頭角度

給恩恩的 AI 照片和短影音用，負責「誰站在哪、離鏡頭多遠、鏡頭從哪拍、她的身體和眼睛朝哪」。電影和劇場把這件事叫 **blocking（走位／站位）**：每個演員在畫面裡的位置和朝向，都是事先排好的。

為什麼要這份：千足蟲那支，Boss 在畫面右前方的遠處，恩恩卻是側身對著畫面右邊，看起來不是在看 Boss。這份把「Boss 在哪，她就朝哪」寫成能直接貼進提示詞的句子。

## 一、固定規則（每次都要遵守）

1. **第一次入鏡＝側臉特寫**：照片和影片第一次拍到恩恩，一律是側臉特寫，只看得到一隻眼睛，臉朝 Boss 那一側。寫 `close-up side profile, strict side view, only one eye visible, her face turned toward the boss`。
2. **之後角度自由，但身體和視線永遠朝 Boss 的真實位置**（nnreels 硬規則第 12 條）：Boss 在右前方遠處，她就轉身面向畫面深處的右前方；不是側身對著畫面右邊。
3. **Boss 一直在畫面裡**（nnreels 硬規則第 11 條）：每一格都要看得到 Boss，至少在背景或畫面邊緣；兩人一直互相對視。
4. **不越軸**（180 度規則）：把恩恩和 Boss 連成一條線，鏡頭整支都留在這條線的同一邊。第一格 Boss 在她的右邊，之後每一格 Boss 都在她的右邊（或右前方）。要換角度就慢慢繞過去，不要跳到線的另一邊。
5. **視線要對得上**（視線匹配）：她眼睛看的方向，就是 Boss 在畫面裡的位置。寫 `her eyes locked on the boss`，並寫清楚 Boss 在畫面哪個位置。
6. **面前留空間**（引導空間）：她面對的那一側要留比較多空間，Boss 就放在那塊空間裡。
7. **用正面句子寫**：Runway 官方建議用正面描述、少用否定句。寫「她面向右前方」，不要只寫「不要側身」。
8. **一句寫清四件事，順序固定**：鏡頭在哪 → 景別 → 她的身體朝向 → Boss 在畫面哪裡多遠。範例見第十節。

## 二、池子 T1：景別（離鏡頭多遠，8 項）

景別是「人在畫面裡佔多少」。同一個距離，換焦段也會變，所以提示詞直接寫景別，不寫幾公尺。

| 編號 | 中文 | 畫到哪裡 | 英文提示詞 |
|---|---|---|---|
| 1 | 大特寫 | 只有眼睛或臉的一部分 | `extreme close-up of her eye and cheek` |
| 2 | 特寫 | 頭和肩線 | `close-up of her face and shoulders` |
| 3 | 中特寫 | 胸口以上 | `medium close-up from the chest up` |
| 4 | 中景 | 腰部以上 | `medium shot from the waist up` |
| 5 | 中遠景 | 膝蓋以上 | `medium-long shot from the knees up` |
| 6 | 全身 | 頭到腳剛好入鏡 | `full shot, her whole body in frame from head to boots` |
| 7 | 遠景 | 人和周圍環境 | `wide shot showing her and the landscape around her` |
| 8 | 大遠景／定場 | 人很小，交代整個場景和 Boss 的大小 | `extreme wide establishing shot, she is small in the vast landscape, the colossal boss dominating the horizon` |

用法：第一次入鏡固定用 2（特寫）。Boss 很遠時，景別越大越容易同時把兩人放進畫面。

## 三、池子 T2：鏡頭角度（鏡頭高低，7 項）

| 編號 | 中文 | 效果 | 英文提示詞 |
|---|---|---|---|
| 1 | 平視 | 中性，像站在旁邊看 | `eye-level shot` |
| 2 | 低角度 | 鏡頭在下往上拍，人物有力量 | `low-angle shot looking up at her` |
| 3 | 極低角度（蟲視） | 貼地往上，人和 Boss 都很巨大 | `worm's-eye view from ground level` |
| 4 | 高角度 | 鏡頭在上往下拍，人物顯小、顯孤單 | `high-angle shot looking down at her` |
| 5 | 俯瞰（鳥瞰） | 正上方往下，像地圖，看得出兩人的距離 | `bird's-eye view from directly above, showing the distance between her and the boss` |
| 6 | 荷蘭角（傾斜） | 畫面歪一邊，不安、緊張、動感 | `dutch angle, the horizon tilted` |
| 7 | 肩高過肩 | 鏡頭在她肩後，看出去就是 Boss | `over-the-shoulder shot from behind her shoulder, looking toward the boss` |

注意：荷蘭角很強烈，一支最多用一段；補幀時歪斜加移動容易有殘影，鏡頭要慢。

## 四、池子 T3：身體朝向鏡頭（7 項）

劇場把演員身體對觀眾的角度分成幾級，這裡把「觀眾」換成「鏡頭」。

| 編號 | 中文 | 鏡頭看到什麼 | 英文提示詞 | 能同時看到遠方 Boss 嗎 |
|---|---|---|---|---|
| 1 | 正面 | 整張臉、整個身體正對鏡頭 | `facing the camera directly, full front view` | 只有 Boss 在鏡頭這一側或身後時才行 |
| 2 | 3/4 正面（1/4 轉） | 身體轉開約 45 度，看到大半張臉 | `three-quarter front view, body turned about 45 degrees from the camera` | Boss 在近處、從她背後或旁邊壓過來時才行 |
| 3 | 側面 | 只看得到一邊臉和一隻眼睛 | `strict side profile, only one eye visible` | 可以，Boss 放在她面對的那側 |
| 4 | 3/4 背面 | 看到大半個背和一點點臉頰輪廓 | `three-quarter back view, we see her back and the edge of her cheek as she faces into the scene` | 可以，最好用 |
| 5 | 正背面 | 整個背對鏡頭，看著遠方 | `seen from directly behind, her back to the camera, gazing into the distance` | 可以，Boss 在她正前方 |
| 6 | 背影凝望（Rückenfigur） | 人在前景背對鏡頭，觀眾跟她一起看向遠方 | `a lone figure seen from behind in the foreground, contemplating the colossal boss far ahead` | 可以，Boss 在畫面深處 |
| 7 | **失落的側臉（profil perdu，首選）** | 身體背對鏡頭，頭轉得比身體多，看得到臉頰邊緣、鼻尖和睫毛輪廓 | `lost profile (profil perdu): her body turned away from the camera while her head turns further toward the boss, the edge of her cheek, nose tip and eyelashes visible` | 可以，Boss 遠處時首選 |

**重點**：Boss 在遠處時，能同時拍到她的臉和 Boss 的角度只有 3（側面）、4（3/4 背面）、7（失落的側臉）；要拍正面或 3/4 正面，Boss 必須在近處，或鏡頭放在 Boss 身邊往回拍（反拍，見第五節 T4-9）。

**首選站位（2026-12-30 岡育看參考圖定的）**：第一次入鏡之後，Boss 在遠處時優先用這組，視線最清楚：
- 恩恩在前景一側、佔畫面大一點（中景或中遠景，像過肩鏡頭裡的前景人物，dirty single），用 T3-7 失落的側臉。
- Boss 在另一側的中遠景，**頭和眼睛正對她和鏡頭**，看得出在回瞪她。
- 鏡頭在她肩膀高度，或只稍微低一點，視線是平的、直接連到 Boss；地面的線條（路、橋、石板）斜斜把眼睛帶向 Boss。
- 英文：`camera at her shoulder height just behind her, she stands large in the foreground on one side of the frame in a lost profile, her body turned away while her head turns toward the boss, her cheek edge, nose tip and eyelashes visible, the colossal boss in the midground on the opposite side facing her and the camera, its eyes locked on hers, the ground lines leading diagonally from her to the boss`

## 五、池子 T4：恩恩與 Boss 的相對位置（10 項）

先決定 Boss 在哪，再照這張表決定她怎麼站、鏡頭放哪。Boss 位置通常由第 1 段起始圖（Boss／場景圖）決定，以那張圖為準。

| 編號 | Boss 在哪 | 恩恩怎麼站 | 鏡頭放哪 | 英文提示詞 |
|---|---|---|---|---|
| 1 | **右前方遠處** | 身體和臉轉向畫面深處的右前方 | 她的左肩後方，拍 3/4 背面；她在畫面左三分之一，Boss 在右上三分之一 | `camera behind her left shoulder, three-quarter back view, she stands in the left third of the frame, her body and gaze turned toward the front-right into the depth of the scene, the colossal boss far away in the upper right third of the frame` |
| 2 | 左前方遠處 | 身體和臉轉向畫面深處的左前方 | 她的右肩後方，3/4 背面；她在右三分之一，Boss 在左上三分之一 | `camera behind her right shoulder, three-quarter back view, she stands in the right third of the frame, facing the front-left into the depth of the scene, the colossal boss far away in the upper left third` |
| 3 | 正前方遠處 | 正對前方，背對鏡頭 | 她正後方，略低；她在下方中間，Boss 在畫面中軸上方 | `seen from directly behind, she stands at the bottom center of the frame facing straight ahead, the colossal boss far ahead on the center line, the path leading from her feet to the boss` |
| 4 | 正前方高處（山頂、城牆、天上） | 抬頭往上看 | 她身後低處往上拍 | `low-angle shot from behind her, she tilts her head up toward the colossal boss towering high above on the ridge ahead` |
| 5 | 左上方逼近壓頂 | 仰頭轉向左上，身體轉過去面對 | 她右側前方低處往上拍，Boss 塞滿畫面左上 | `worm's-eye view, the colossal boss looming overhead in the upper left of the frame, she turns her body and face up toward it, the boss filling the top of the frame` |
| 6 | 右側同一平面、中距離 | 側身正對 Boss | 鏡頭在她左側，拍側面全身；Boss 在畫面右半 | `side view full shot, she faces right toward the colossal boss standing at mid-distance on the right half of the frame, both on the same ground level` |
| 7 | 右上方空中盤旋 | 仰頭往右上看 | 她左後方低處 | `low-angle three-quarter back view, she looks up to the upper right where the colossal boss circles in the sky` |
| 8 | 正前方低處（深谷、海面下） | 站在邊緣往下看 | 她身後略高，往下看得到 Boss | `high-angle shot from behind her, she stands at the edge looking down at the colossal boss rising from the abyss below` |
| 9 | 正前方近處（從地底噴出、剛落地） | 正對 Boss | 反拍：鏡頭在 Boss 身邊往回拍她，Boss 的身體邊緣在前景 | `reverse shot over the boss's shoulder, the edge of the colossal boss's body large in the foreground, she stands facing it in the midground, three-quarter front view` |
| 10 | 遠方左前方高處（塔頂、浮空島） | 轉向左前方並抬頭 | 她右後方低處 | `low-angle three-quarter back view from behind her right shoulder, she faces the front-left and looks up at the colossal boss on a distant floating island` |

每條後面都接：`her eyes locked on the boss, the boss stays visible the whole time, she and the boss keep staring at each other`。

## 六、池子 T5：縱深分層（前景、中景、背景，6 項）

把畫面分成前、中、後三層，Boss 有多遠就會一眼看出來。

| 編號 | 中文 | 英文提示詞 |
|---|---|---|
| 1 | 三層清楚 | `layered depth: her shoulder and hair in the foreground, the path in the midground, the boss in the background` |
| 2 | 前景框景 | `foreground framing by rock edges or ruins, she in the midground, the boss deep in the background` |
| 3 | 空氣透視（越遠越淡） | `atmospheric perspective, the distant boss softened and bluer through the haze` |
| 4 | 遮擋疊層 | `overlapping layers, mist and terrain partly in front of the distant boss` |
| 5 | 引導線 | `leading lines of the path running from her feet toward the boss`（接 nnreels 池子 L） |
| 6 | 深焦全清楚 | `deep focus, foreground, midground and background all sharp` |

## 七、池子 T6：焦段感（鏡頭讓距離看起來怎樣，5 項）

| 編號 | 中文 | 效果 | 英文提示詞 |
|---|---|---|---|
| 1 | 廣角 | 近的東西變大、遠的變小，空間很深 | `wide-angle lens, exaggerated perspective, grand sense of scale` |
| 2 | 標準 | 接近人眼，自然 | `35mm lens, natural perspective` |
| 3 | 望遠壓縮 | 遠方 Boss 看起來就在她身後、巨大逼人 | `telephoto lens compression, the distant boss appears huge and close behind her` |
| 4 | 淺景深 | 只有她清楚，Boss 模糊但看得到輪廓 | `shallow depth of field, she is sharp, the boss a soft but recognizable silhouette behind her` |
| 5 | 手機鏡頭 | 配合 nnpersona 的寫實感 | `smartphone lens, slight lens distortion` |

Boss 在遠處又要有壓迫感時，優先抽 3。

## 八、池子 T7：構圖位置（6 項）

| 編號 | 中文 | 英文提示詞 |
|---|---|---|
| 1 | 她左三分之一、Boss 右三分之一 | `rule of thirds, she on the left third, the boss on the upper right third` |
| 2 | 她右三分之一、Boss 左三分之一 | `rule of thirds, she on the right third, the boss on the upper left third` |
| 3 | 中軸對稱 | `symmetrical composition, she at the bottom center, the boss at the top center` |
| 4 | 低地平線 | `low horizon, the boss and sky filling the upper two thirds` |
| 5 | 面前留空間 | `generous lead room in the direction she faces, the boss inside that space` |
| 6 | Boss 塞滿上方 | `the boss filling the top of the frame above her` |

## 九、抽籤規則

1. **先定 T4（Boss 位置）**：看第 1 段起始圖的 Boss 在哪，直接對到 T4；沒有起始圖時隨機抽。
2. **第一次入鏡固定**：T1＝2 特寫、T3＝3 側面，臉朝 Boss 那一側。
3. **之後每段各抽一組**：T1、T2、T3、T5、T6、T7 各抽一個。T3 只能從 T4 那一列「能同時看到 Boss」的角度裡抽；T7 要跟 T4 的左右一致（Boss 在右就不能抽 2）。
4. **衝突就重抽**：抽到的組合會讓 Boss 出畫、越軸或她背對 Boss，就重抽那一項。
5. 抽法照 nnreels：用亂數、骰子或手機亂數 App，不固定種子；岡育指定就照指定。

## 十、對到 nnreels 25 秒時間表

| 段 | 秒數 | 站位 |
|---|---|---|
| 1 | 0～8 | 只有 Boss（大遠景或低角度），Boss 的位置就是 T4 |
| 1 | 8～10 | 鏡頭慢慢轉到恩恩：**側臉特寫**，臉朝 Boss 那一側，Boss 在背景 |
| 2 | 10～13 | 從側臉慢慢拉遠，**同時繞到她身後**變成 3/4 背面全身（或照 T4 那列的鏡頭位置），她轉身面向 Boss 的真實方向 |
| 2 | 13～20 | 變身，用抽到的 T1～T7；鏡頭慢慢繞，不越軸 |
| 3 | 20～25 | 收尾姿勢面向 Boss；抽到反噬時的臉部近景用側面或 3/4 背面，反噬放在鏡頭看得到的那一側 |

鏡頭換角度都用慢慢繞（`the camera arcs slowly and steadily`），不要跳切，補幀才不會有殘影。

## 十一、範例

### 範例 1：Boss 在右前方遠處（千足蟲那支）

推薦站位：第一次入鏡是側臉特寫、臉朝右；之後鏡頭慢慢繞到她左肩後方，拍 3/4 背面，她在畫面左三分之一，身體和視線轉向畫面深處的右前方，Boss 在右上三分之一的遠處，用望遠壓縮讓 Boss 看起來巨大。

第 1 段結尾（第一次入鏡）：

```
the camera pans slowly to a close-up side profile of her, strict side view, only one eye visible, her face turned right toward the colossal centipede, which stays visible far away in the background on the right
```

第 2 段開頭（拉遠＋繞到背後）：

```
the camera pulls back and arcs slowly and steadily behind her left shoulder into a three-quarter back view full shot; she stands in the left third of the frame on the rusty tracks, her body and gaze turned toward the front-right into the depth of the scene; the colossal centipede towers far away in the upper right third of the frame beyond the oil lake; telephoto lens compression makes the distant boss loom large; her shoulder and hair in the foreground, the tracks in the midground, the boss in the background; her eyes locked on the boss, she and the boss keep staring at each other
```

第 3 段收尾（低角度，仍不越軸）：

```
low-angle three-quarter back view from behind her left side, she holds her final pose facing the front-right toward the colossal centipede far away in the upper right of the frame, generous lead room in the direction she faces, the boss stays visible the whole time
```

### 範例 2：Boss 在正前方遠處（背影凝望）

```
seen from directly behind, a lone figure in the foreground at the bottom center of the frame, she faces straight ahead along the straight path toward the colossal boss far ahead on the center line, symmetrical composition, atmospheric perspective softening the distant boss, her gaze locked on it
```

### 範例 3：Boss 從地底噴出，在她正前方近處

```
reverse shot over the boss's shoulder, the edge of the colossal boss's armored body large in the foreground, she stands facing it in the midground, three-quarter front view, low angle, her eyes locked on the boss, shallow depth of field
```

## 十二、生成後檢查

- 她的身體和眼睛是不是朝 Boss？（不是朝畫面外、不是朝鏡頭）
- Boss 每一格都看得到嗎？大小和長相一樣嗎？
- Boss 一直在她的同一側嗎？（沒有越軸、沒有左右對調）
- 第一次入鏡是側臉特寫嗎？

## 十三、和其他 nn 技能的關係

- **nnreels**：硬規則第 4、11、12 條；池子 T 就是本庫，原文副本在 nnreels 的 `sources/nnblocking.md`。
- **nnediting**：故事版、走位（Blocking）、銀幕方向（Screen direction）的上層流程。
- **nnmagic**：反噬只放在鏡頭看得到的那一側。
- **nninterpolation**：鏡頭慢慢繞，不甩鏡、不跳切。

## 來源

| 名詞 | 來源 |
|---|---|
| 走位、舞台上下方位 Blocking、upstage／downstage | [Wikipedia: Blocking (stage)](https://en.wikipedia.org/wiki/Blocking_(stage)) |
| 身體朝向 Full front、1/4、profile、3/4、full back | [Litspring: Body Positions on the Theatre Stage](https://www.litspring.com/2020/06/body-positions-on-theatre-stage.html) |
| 側身對外 Cheat out | [ThoughtCo: Cheating Out and Other Theatre Jargon](https://www.thoughtco.com/cheating-out-and-other-theatre-jargon-3973520) |
| 景別 Shot sizes | [Wikipedia: Shot (filmmaking)](https://en.wikipedia.org/wiki/Shot_(filmmaking)) |
| 鏡頭角度 Camera angle | [Wikipedia: Camera angle](https://en.wikipedia.org/wiki/Camera_angle) |
| 荷蘭角 Dutch angle | [Wikipedia: Dutch angle](https://en.wikipedia.org/wiki/Dutch_angle) |
| 定場鏡頭 Establishing shot | [Wikipedia: Establishing shot](https://en.wikipedia.org/wiki/Establishing_shot) |
| 過肩鏡頭 Over-the-shoulder | [Wikipedia: Over-the-shoulder shot](https://en.wikipedia.org/wiki/Over_the_shoulder_shot) |
| 180 度規則 | [Wikipedia: 180-degree rule](https://en.wikipedia.org/wiki/180-degree_rule) |
| 視線匹配 Eyeline match | [Wikipedia: Eyeline match](https://en.wikipedia.org/wiki/Eyeline_match) |
| 銀幕方向 Screen direction | [Wikipedia: Screen direction](https://en.wikipedia.org/wiki/Screen_direction) |
| 引導空間 Lead room | [Wikipedia: Lead room](https://en.wikipedia.org/wiki/Lead_room) |
| 三分法 Rule of thirds | [Wikipedia: Rule of thirds](https://en.wikipedia.org/wiki/Rule_of_thirds) |
| 深焦、前中後景 Deep focus | [Wikipedia: Deep focus](https://en.wikipedia.org/wiki/Deep_focus) |
| 空氣透視 Aerial perspective | [Wikipedia: Aerial perspective](https://en.wikipedia.org/wiki/Aerial_perspective) |
| 廣角誇張、望遠壓縮 | [Wikipedia: Perspective distortion](https://en.wikipedia.org/wiki/Perspective_distortion) |
| 背影凝望 Rückenfigur | [Wikipedia: Rückenfigur](https://en.wikipedia.org/wiki/R%C3%BCckenfigur) |
| AI 影片提示詞的角度、景別、焦段寫法 | [Google Cloud: Veo prompt guide](https://cloud.google.com/vertex-ai/generative-ai/docs/video/video-gen-prompt-guide) |
| 提示詞用正面描述、從簡單開始 | [Runway: Gen-4 Video Prompting Guide](https://help.runwayml.com/hc/en-us/articles/39789879462419-Gen-4-Video-Prompting-Guide) |
| 遊戲鎖定視角 Target lock-on | [Zelda Wiki: Z-Targeting](https://zelda.fandom.com/wiki/Z-Targeting) |

查證日期：2026-12-30，每個連結都打開確認過用法。
