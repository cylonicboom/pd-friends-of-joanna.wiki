## Mod機能
Mod機能の使い方については、PC版パーフェクトダークのwikiをご確認ください。  
https://github.com/fgsfdsfgs/perfect_dark/wiki/Modding

## Mod一覧
私が作成したModの一覧です。  
Artifactsリンクは定期的に更新し、古いバージョンは削除しています。  
また、GitHubによって90日で有効期限切れとなってしまうため、その場合は自身でビルドする必要があります。  
All in One Modについては、Releaseページを用意したので有効期限切れにはなりません。

- Carrington Institute Multi Mod
  - [Artifacts (port)](https://github.com/jonaeru/perfect_dark/actions/runs/9263620852)
/ [Artifacts (port-net)](https://github.com/jonaeru/perfect_dark/actions/runs/9263649719)
/ [ソースコード](https://github.com/jonaeru/perfect_dark/pull/9/files)
- Perfect Dark Plus Mod
  - [Artifacts (port)](https://github.com/jonaeru/perfect_dark/actions/runs/11106643120)
/ [Artifacts (port-net)](https://github.com/jonaeru/perfect_dark/actions/runs/11106745798)
/ [ソースコード](https://github.com/jonaeru/perfect_dark/pull/1/files)
- GoldenEye X 5e Multi Mod
  - [Artifacts (port)](https://github.com/jonaeru/perfect_dark/actions/runs/12014819013)
/ [Artifacts (port-net)](https://github.com/jonaeru/perfect_dark/actions/runs/11093562862)
/ [ソースコード](https://github.com/jonaeru/perfect_dark/pull/22/files)
- Kakariko Village Mod
  - [Artifacts (port)](https://github.com/jonaeru/perfect_dark/actions/runs/10299802233)
/ ~Artifacts (port-net)~
/ [ソースコード](https://github.com/jonaeru/perfect_dark/pull/13/files)
- All Solos in Multi Mod
  - ~Artifacts (port)~
/ ~Artifacts (port-net)~
/ [ソースコード](https://github.com/jonaeru/perfect_dark/pull/14/files)
- Perfect Dark Plus + All Solos in Multi Mod
  - [Artifacts (port)](https://github.com/jonaeru/perfect_dark/actions/runs/11109365323)
/ [Artifacts (port-net)](https://github.com/jonaeru/perfect_dark/actions/runs/11109548809)
/ [ソースコード](https://github.com/jonaeru/perfect_dark/pull/15/files)
- **All in One Mod** (PD Plus, All Solos in Multi, GEX Multi, etc)
  - [Release](https://github.com/jonaeru/perfect_dark/releases/tag/allinone-latest)
/ [ソースコード](https://github.com/jonaeru/perfect_dark/pull/24/files)

## All in One Modの遊び方

最終更新日：2025/05/02

1. 最新のリリースファイルのダウンロード  
   以下URLより、最新のリリースファイルをダウンロードしてください。  
   https://github.com/jonaeru/perfect_dark/releases/tag/allinone-latest
   ![image](https://github.com/user-attachments/assets/64b3e09f-ca96-4486-b4c7-361f1de0d2c6)

2. パーフェクトダークのROMを「data」フォルダに配置（※ビッグエンディアン形式であること）  
   US: `Perfect Dark (U) (V1.1) [!].z64`  
   EU: `Perfect Dark (E) (M5) [!].z64`  
   JP: `Perfect Dark (J) [!].z64`

3. パーフェクトダークのROMのファイル名を変更  
   US: `pd.ntsc-final.z64`  
   EU: `pd.pal-final.z64`  
   JP: `pd.jpn-final.z64`  
   ![image](https://github.com/user-attachments/assets/47a0d3ba-b2d1-4692-a05b-adb64f28d492)

3. Modファイルをダウンロード  
   以下URLより、最新の「all_in_one_mods」のzipファイルをダウンロードしてください。  
   https://drive.google.com/drive/folders/1eo_SBUDaGa4LNByWj8fbiWrr8ny471Hf

   もしくは、Atari-Dude氏が作成しているModファイルも使用可能です。（定期的に更新されています）  
   https://drive.google.com/file/d/1wNugFKl-ITXsz7wyjVzbVJgQwDub1Nb_/view?usp=sharing

4. 「all_in_one_mods」のzipファイルを展開し、「mods」フォルダを配置  
   ![image](https://github.com/user-attachments/assets/4d294f49-eba4-444b-b2c3-ab377cdcb69e)

5. バッチファイルを実行  
   該当の言語のファイルを実行してください。（exeファイルではなくbatファイルを実行してください）  
   64ビット版は最近作成されました。問題がある場合は32ビット版をご使用ください。    
   ![image](https://github.com/user-attachments/assets/68daf750-139c-4ff2-9465-5251805987ff)

6. 「pd.log」の確認  
   以下のログが出力されていれば問題ありません。  
   読み込みに失敗している場合は、エラーが出ます。
   ```
    mod dir: ./mods/mod_allinone
    gex mod dir: ./mods/mod_gex
    kakariko mod dir: ./mods/mod_kakariko
    darknoon mod dir: ./mods/mod_dark_noon
   ```