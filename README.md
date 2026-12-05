# 英単語クイズ（PWA）

iPhone のホーム画面に追加して使える英単語クイズです。1つの `index.html` で動き、一度開けばオフラインでも起動します。単語・記録は Firestore で端末間を同期し、localStorage に控えを持ちます。

## ファイル

| ファイル | 役割 |
|---|---|
| `index.html` | アプリ本体（画面・処理すべて）。iPhone 用の設定（apple-touch-icon・ステータスバー・viewport）もここ |
| `manifest.json` | アプリ名・色・表示方法（`standalone`）・アイコン |
| `sw.js` | service worker（オフライン用の保存と更新） |
| `apple-touch-icon.png` | iPhone のホーム画面用（180×180） |
| `icon-192.png` / `icon-512.png` | Android・PC 用（512 はマスカブル兼用） |

ファイルの参照はすべて相対パス（`./`）なので、サイトの直下でもサブパス（例 `https://<機械名>.ts.net/vocab/`）でも動きます。

## しくみ（sw.js）

- 自分のファイル（HTML・manifest・アイコン）：まずネットから取る（4秒まで）。だめなら端末に保存した版を出す
- Firebase のプログラム（gstatic、URL に版番号入り）：端末に保存したものを使う
- Firestore の通信（同期）：service worker は触らない
- 登録するのは https か localhost のときだけ（`file://` や http の IP 直打ちでは登録されない）

## 更新のしかた

1. `index.html` などを直す
2. `sw.js` の `VERSION` を上げる（「日付-連番」。例 `2026-12-05-1` → 次は `2026-12-06-1`、同じ日の2回目は `2026-12-05-2`）
   - sw.js・アイコン・manifest.json を直したときは**必ず**上げる。HTML だけのときも上げておくと確実
3. 配信元に置く（GitHub Pages なら push、Tailscale Serve ならフォルダのファイルを差し替えるだけ）
4. 端末側：電波のある状態でアプリを開く。アプリに戻るたびに新しい sw.js がないか確かめ、版が変わっていれば古い保存分（`vocab-quiz-旧版`）を消して入れ替わる。反映されないときは、いったんアプリを完全に閉じて開き直す

Firebase SDK の版（今は 12.17.1）を上げるときは、`index.html` の import と `sw.js` の `SDK` の両方を直し、`VERSION` も上げる。

### 古い版が残ってしまったとき

- iPhone：ホーム画面のアイコンを削除して Safari から追加し直す。または 設定 → アプリ → Safari → 詳細 → Webサイトデータ で該当サイトを削除
  - **注意：** サイトデータを消すと localStorage の控えも消える。単語・記録は Firestore にあるので、電波のある状態で開けば戻る
- PC（Edge / Chrome）：DevTools → Application → Storage →「Clear site data」

## Tailscale Serve で配信するとき

- 例：このフォルダで `py -m http.server 8765` を動かし、`tailscale serve --bg 8765` で `https://<機械名>.ts.net/` に出す
- https になるので service worker も登録される
- 要確認：Firebase の API キーに HTTP リファラー（使えるドメイン）の制限がある場合、`*.ts.net` から開くと Firestore と同期できない。そのときは Google Cloud コンソールでキーの許可ドメインに追加する（オフライン起動・控えの表示には影響しない）
- オリジン（URL のドメイン部分）が変わると、localStorage・ホーム画面のアプリは別物として扱われる。GitHub Pages 版から移るときは追加し直す（データは Firestore から読み直される）

## ホーム画面への追加（iPhone）

Safari でページを開く → 共有ボタン →「ホーム画面に追加」
