<div align="center">

# WindHawk Mods

**Windows デスクトップ・スタートメニュー・エクスプローラー向けネイティブ C++ Windhawk Mod 集**

<sub>常駐 EXE ゼロ · シェルプロセス直接統合 · デスクトップアイコン切替 · アクリルスタートメニュー · クリップボード画像 PNG 直接貼付</sub>

<p>
  <a href="./README.md">简体中文</a>
  &nbsp;·&nbsp;
  <a href="./README.en.md">English</a>
  &nbsp;·&nbsp;
  <strong>日本語</strong>
  &nbsp;·&nbsp;
  <a href="./README.fr.md">Français</a>
</p>

<p>
  <a href="#mod-一覧">Mod 一覧</a>
  &nbsp;·&nbsp;
  <a href="#各モジュールの詳細">詳細</a>
  &nbsp;·&nbsp;
  <a href="#インストール手順">インストール</a>
  &nbsp;·&nbsp;
  <a href="#安全上の注意">安全上の注意</a>
  &nbsp;·&nbsp;
  <a href="#クレジットとライセンス">ライセンス</a>
</p>

<p>
  <img src="https://img.shields.io/badge/Mods-3-1267b5?style=flat-square" alt="Mods: 3">
  <img src="https://img.shields.io/badge/Language-C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++">
  <img src="https://img.shields.io/badge/Platform-Windows%2011%20x64-0078D6?style=flat-square&logo=windows&logoColor=white" alt="Windows 11 x64">
  <img src="https://img.shields.io/badge/Runtime-Windhawk-1f6feb?style=flat-square" alt="Windhawk">
</p>

</div>

---

## 概要

Windows デスクトップ、スタートメニュー、ファイルエクスプローラーの細かな操作感を改善する個人用 [Windhawk](https://windhawk.net/) ネイティブ C++ Mod コレクションです。すべての Mod は Windhawk 経由で対象シェルプロセス内部で動作し、独立した常駐実行ファイルを増やしません。

---

## Mod 一覧

| Mod 名称 | ソース＆バージョン | 対象プロセス | 機能概要 |
| :--- | :--- | :--- | :--- |
| **デスクトップアイコン切替＆自動非表示** | [`zen-desktop-toggle-icons.cpp`](./zen-desktop-toggle-icons.cpp) (`v3.4.0`) | `explorer.exe` | 空白ダブルクリック切替、3–60 秒無操作自動非表示、全画面時一時停止 |
| **スタートメニューアクリル装飾** | [`zen-startmenu-acrylic.cpp`](./zen-startmenu-acrylic.cpp) (`v3.4.0`) | `StartMenuExperienceHost.exe`<br>`SearchHost.exe` / `SearchApp.exe` | Windows 11 スタートメニューのぼかし・色調・リキッドグラス風テーマ |
| **エクスプローラー画像直接貼り付け** | [`paste_image_explorer_mod.cpp`](./paste_image_explorer_mod.cpp) (`v1.0.0`) | `explorer.exe` | `Ctrl+V` または右クリック貼り付けでクリップボード画像を PNG 保存 |

---

## 各モジュールの詳細

### 1. ZenDesktop：デスクトップアイコン切替＆自動非表示

- 空き領域ダブルクリック時のみ ListView ヒットテストでアイコン表示を切り替え、通常のファイル起動には干渉しません。
- `GetLastInputInfo()` でシステム全体の無操作時間を監視し、3–60 秒後に自動非表示・入力復帰で即再表示（手動非表示は維持）。
- Explorer 再起動やモニター着脱時に自動再フックし、フルスクリーン表示中は自動非表示を一時停止します。

### 2. ZenDesktop：スタートメニューアクリル装飾

- Windows 11 スタートメニューに調整可能なアクリル・すりガラス表現を追加（ライト／ダーク／ブルー／シアン／リキッドグラス系プリセット）。
- 対応バージョンでのレイアウト・ラベル表示制御を備え、m417z の Start Menu Styler 基盤上に構築されています。

### 3. エクスプローラーでのクリップボード画像ファイル貼り付け

- クリップボード上の PNG / DIB / ビットマップを検知し、デスクトップやフォルダ・ファイルダイアログで `Ctrl + V` から `PastedImage_20261023_142530.png` 形式で直接保存します（重複時は連番付与）。

---

## インストール手順

1. [Windhawk](https://windhawk.net/) をインストールして起動します。
2. 高度なツールから **Create a new mod** を開きます。
3. 使用したい `.cpp` ファイルの全文を貼り付けて保存・コンパイルします。
4. 設定を確認のうえ有効化してください。

---

## 安全上の注意

> [!WARNING]
> これらはネイティブの**プロセスインジェクション Mod** です。不具合や Windows 更新に伴うシェル仕様変更により、Explorer やスタートメニューが不安定になる場合があります。

- 1 つずつ導入・検証し、問題発生時に Windhawk から無効化できる状態を保ってください。
- 機密スクリーンショットを貼り付ける前にエクスプローラーの保存先フォルダを確認してください。

---

## クレジットとライセンス

- [Windhawk](https://windhawk.net/)：m417z / Ramen Software 氏制作
- [`zen-desktop-toggle-icons.cpp`](./zen-desktop-toggle-icons.cpp)：[Lanbo](https://github.com/Liset999) 氏および m417z 氏の手法を参考
- [`zen-startmenu-acrylic.cpp`](./zen-startmenu-acrylic.cpp)：ファイルヘッダ記載のとおり **GPL-3.0** に基づき公開
- 本リポジトリ全体としての単一ライセンスは宣言していません。再配布前に各 `.cpp` ファイルのヘッダ条件をご確認ください。
