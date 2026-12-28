配樂與招牌技音樂梗
==================

這個資料夾的 23 個 wav 都是 tools/build_music.gd 用程式算出來的，沒有用任何錄音、取樣或別人的編曲。
重做：
  & "godot" --headless --path . --script res://tools/build_music.gd; & "godot" --headless --path . --import
只重做幾首：在 build_music.gd 後面加「 -- hq death_grip」。
想換成自己的音樂：直接蓋掉同名 wav，再匯入一次。蓋掉之後就不要再重跑那一首。


循環配樂（v4：4 種風格 × 4 首，原創）
--------------------------------------
放在 bgm/<風格>_<情境>.res，44.1 kHz 立體聲、QOA 壓縮，每首 32 小節，共 31 MB。設定 → 聲音 → 配樂風格 可以換。
旋律、和弦、音色全部用 tools/build_bgm.py 算出來，沒有用錄音、取樣或別人的曲子。

風格        名稱      速度      調性       最像什麼
synthwave   雨夜電音  128 BPM   A 小調     預設，鋸齒波貝斯加琶音
arcade      暗黑街機  160 BPM   D 小調     街機格鬥的快節奏
funk        都市放克  112 BPM   E 多利安   切分貝斯，56% 搖擺
rock        熱血搖滾  150 BPM   E 小調     破音吉他

情境：hq＝主選單、車庫、落敗結算；street＝第 1–5 區、快速局；finale＝頭目戰、第 6–7 區；victory＝勝利過場、當選結算。
重做（要 Python 加 numpy、scipy；WAV 先放暫存資料夾，不進專案）：
  python tools/build_bgm.py <暫存資料夾>
  & "godot" --headless --path . --script res://tools/pack_bgm.gd -- <暫存資料夾>
想換成自己的音樂：把 res 蓋掉，或刪掉那個 res，遊戲會改放下面同情境的舊 wav。

舊的 4 首 wav（備用，上面缺檔才會放）
------------------------------------
hq 104 BPM、street 136 BPM、finale 152 BPM、victory 132 BPM


招牌技音樂梗（19 段，每段 2.3–2.4 秒）
--------------------------------------
只取旋律開頭一小句，和弦、鼓、音色都是重新寫的。響的時候配樂壓低 9 dB，並用 900 Hz 低通悶住。

檔名            候選人   旋律                                    對譜依據
safe_shield     蔣萬安   中華民國國歌，程懋筠，1928              維基百科樂譜
seven_stage     丁守中   威風凜凜進行曲第一號，艾爾加，1901      flutetunes.com 的 MIDI
triple_tap      連勝文   康康舞曲（天堂與地獄），奧芬巴哈，1858  憑記憶寫，待對譜
flower_wind     郝龍斌   花之圓舞曲，柴可夫斯基，1892            flutetunes.com 的 MIDI
death_grip      馬英九   第五號交響曲，貝多芬，1808              憑記憶寫，待對譜
green_wave      黃大洲   雨夜花，鄧雨賢，1934                    台北市立大學典藏論文附譜
two_pm          陳時中   西敏寺鐘聲                              憑記憶寫，待對譜
light_sweep     姚文智   卡門序曲，比才，1875                    flutetunes.com 的 MIDI
bulb_rush       蘇貞昌   威廉泰爾序曲，羅西尼，1829              flutetunes.com 的 MIDI
long_river      謝長廷   藍色多瑙河，小約翰・史特勞斯，1866      flutetunes.com 的 MIDI
sun_pillar      李應元   清晨（皮爾金），葛利格，1875            flutetunes.com 的 MIDI
a_bian_hero     陳水扁   望春風，鄧雨賢，1933                    教育部數位典藏的弦樂編曲譜
taipei_ocean    沈伯洋   丟丟銅仔，台灣民謠                      教育部數位典藏〈家鄉的小火車〉譜
radar_33        黃珊珊   土耳其進行曲，莫札特，1783 前後         維基百科樂譜
morning_buzz    柯文哲   大黃蜂的飛行，林姆斯基－高沙可夫，1900  只取半音階下行的感覺，不是逐音照譜
governor_ring   宋楚瑜   四季紅，鄧雨賢，1938                    台北市立大學典藏論文附譜
iron_abacus     王建煊   歡樂頌，貝多芬，1824                    憑記憶寫，待對譜
battle_radio    趙少康   女武神的騎行，華格納，1856              flutetunes.com 的 MIDI
awaken          自創     原創號角


著作權
------
台灣的音樂著作保護到作者過世後 50 年（著作權法第 30 條）。上面的作曲者都過世超過 50 年，在台灣可以用。
望春風的曲，經濟部智慧財產局的函釋寫明已經是公共財，詞還在保護期（作詞李臨秋 1979 年過世）。遊戲只用曲，沒有用詞。
鄧雨賢（1944 年過世）、程懋筠（1957 年過世，依維基百科）的作品，在美國或其他國家的保護狀態不一樣，待查證。
要在海外上架或投國外影展，先確認這兩位的四首。
國歌只取前六個音。
