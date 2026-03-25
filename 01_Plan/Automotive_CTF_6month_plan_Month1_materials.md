# 自動車セキュリティCTF 学習計画（半年）＋ Month 1 教材まとめ

作成日：2026-03-24

対象：**Automotive CTF Japan** を当面の目標に、**2027年以降 VCC（Global Vehicle Cybersecurity Competition）**へステップアップする学習者。

---

## 1. 前提・学習スタイル

- **Input**：通勤時間 **30分/日**（読む・理解・次の一手メモ）
- **Output**：**昼休み30分 + 業務後30分 = 60分/日**（手を動かす・問題を解く）
- **原則**：Inputで得た知識は **72時間以内にOutputで試す**。Output後は **10〜15分で振り返り**（仮説/結果/詰まり/次のInput）を残す。

---

## 2. 毎日の運用ルール（固定）

### 通勤30分（Input）
1. Write-up / 技術記事 / ニュースを読む
2. 最後に **「今日のOutputで試すこと」** を **1行**でメモ

### 昼休み30分（Output①：軽作業）
- ログ閲覧、差分確認、環境立ち上げ、手順の再現など **中断しやすい作業**

### 業務後30分（Output②：集中作業）
- 仮説→検証、半自力チャレンジ、探索（未解決OK）など **思考が必要な作業**

---

## 3. 半年ロードマップ（Month 1〜6）

> それぞれ **到達目標 / Input / Output / 月末成果物** を明確化。

### Month 1：CTF慣れ（怖さを消す）
- **到達目標**：問題構造・ツール・ログに触れて「最初の一手」が自然に出る。
- **Input**
  - Write-upを週3回：Automotive CTF Japan予選の **着手点・ツール選択理由** を読む
  - 技術基礎を週2回：CAN/ECU/CTF用語を **概要だけ** 押さえる
  - 各Inputの最後に「Outputで試す1行」を必ず残す
- **Output**
  - 昼休み：write-upを見ながら環境準備・ログ閲覧・手順の再現
  - 業務後：同じ問題をもう一度なぞり、write-up無しなら最初に何を見るかを言語化
- **月末成果物**
  - ツール起動・ログ閲覧までの手順メモ（5分以内を目標）
  - 詰まりがちな点TOP5メモ

### Month 2：CAN / UDS 基礎
- **到達目標**：CANログから当たりを付け、UDS基本サービスの流れを説明できる。
- **Input**
  - CAN：周期・変化点・IDの見方（深追いしない）
  - UDS：0x10/0x22/0x27の流れを「図にできる」レベルで
  - Write-up：『なぜそのID/サービス？』の理由付けに注目
- **Output**
  - 昼休み：CANログを眺め、IDの周期/差分を色分け
  - 業務後：UDS基本フロー再現（セッション→読出し→SecurityAccess）
- **月末成果物**
  - CANログ観点チェックリスト
  - UDSサービス早見表（自分用）

### Month 3：得点力（半自力で解く）
- **到達目標**：半自力で1問以上フラグ取得。仮説→検証の回転が回る。
- **Input**
  - 攻撃視点：Replay / Fuzzing / 認証バイパスの典型
  - 中級write-up：詰まりポイント中心
- **Output**
  - 昼休み：Replay実験（流す・止める・変える）
  - 業務後：半自力チャレンジ（仮説3つ→1つ検証）
  - 週1：探索（未解決OK、30〜60分粘る）
- **月末成果物**
  - 攻撃面チェックリスト（CAN/UDS）
  - 自分用write-up（未完でも可）1本

### Month 4：大会形式への適応
- **到達目標**：着手順・捨て問判断・時間制約で動ける。
- **Input**
  - 過去大会のカテゴリ/配点を眺め、着手順を学ぶ
  - 上位write-upの「時間の使い方」に注目
- **Output**
  - 平日：30分で切る練習（固執しない）
  - 可能なら週末：2時間模擬CTF（複数問に触る）
- **月末成果物**
  - 着手順テンプレ
  - 捨て問判断基準

### Month 5：応用（IVI / OTA / 無線）
- **到達目標**：車をITシステムとして捉え、VCCに向けた地ならし。
- **Input**
  - IVI（Linux/Android）構造・ログの見方
  - OTA更新の信頼境界（署名/検証/権限）
  - Bluetooth/Wi‑Fiの攻撃面俯瞰
- **Output**
  - 昼休み：ファーム展開・構造確認
  - 業務後：設定/鍵/通信経路の確認と攻撃面の文章化
- **月末成果物**
  - IVI/OTA/無線 攻撃面マップ
  - ファーム解析の手順書

### Month 6：Automotive CTF Japan 本番レベル
- **到達目標**：本番想定で回し、上位思考（入口選び/切り捨て）を獲得。
- **Input**
  - 上位write-up（海外含む）で意思決定を学ぶ
  - 報告品質：再現手順・影響・原因の書き方（CVE的粒度）
- **Output**
  - 過去問を本番想定で回す（着手→切替→記録）
  - write-upを公開できる品質へ整える（公開は任意）
- **月末成果物**
  - 完成write-up 1本
  - 弱点リストと次年度（VCC）テーマ

---

## 4. Month 1 教材（優先度順）

Month 1 は **「理解より慣れ」** を重視し、**write-up中心**に進めます。

### 4.1 最優先（必須）：Automotive CTF Japan write-up

- 予選write-up（日本語）：問題の幅（OSINT/CAN/UDS/Misc等）を把握し、着手点・ツール選択理由を学ぶ。
  - Qiita：Automotive CTF Season2 (2024) 予選 Writeup（例）
    - https://qiita.com/_tokina23/items/3c6fc14269cf0980163b  
  - Zenn：Automotive CTF Japan 2024 予選 Writeup（例）
    - https://zenn.dev/cyber_tornato/articles/0e715167989296
  - Blog：Automotive CTF Japan予選 2024 writeup（例）
    - https://kyuridenamida.hatenablog.com/entry/2024/09/10/160133

- 決勝write-up（流し読み）：到達点と本番の雰囲気を知る（解ける必要なし）。
  - laysakura：Automotive CTF 2024 日本決勝 体験記 & Writeup（例）
    - https://laysakura.github.io/2024/09/14/automotive-ctf-2024-japan-final/
  - はまやん：Automotive CTF Japan 決勝 Writeup（例）
    - https://blog.hamayanhamayan.com/entry/2024/09/14/112907

### 4.2 推奨：Car Hacking Village CTF（入門の型を増やす）

- GitHub：Car Hacking Village CTF - DEF CON 30 writeup（例）
  - https://github.com/camercu/chv-ctf-2022-writeup
- SpeakerDeck：Car Hacking Village CTF問題解説（例）
  - https://speakerdeck.com/smz/cartagena-number-2-car-hacking-village-ctfwen-ti-jie-shuo

### 4.3 技術Input（最小限）：CAN超入門

- CircuitBread：Understanding CAN（Beginner's Guide）
  - https://www.circuitbread.com/tutorials/understanding-can-a-beginners-guide-to-the-controller-area-network-protocol

- CANを使うCTFの雰囲気例（任意）：unlockメッセージ送信で解く例
  - https://s0s1-team.github.io/ctf/rhme3/can_opener.html

### 4.4 背景理解（週1・5分）：競技の位置づけ

- VicOne：Automotive CTF（公式概要）
  - https://www.vicone.com/automotive-ctf
- IWSEC資料（任意）：Car Hacking Village 概要
  - http://www.iwsec.org/mws/2024/files/MWS2024_post_car_hacking.pdf

---

## 5. Outputログ テンプレ（貼り付け用）

```markdown
日付：
問題名 / リンク：

目的（何を取りたいか）：
- 

仮説（当たりをつけた理由）：
- 

実施したこと（時系列）：
1. 
2. 
3. 

観測結果（ログ・挙動）：
- 

詰まり点：
- 

次に試すこと（最小の一手）：
- 

次回Inputで読むべきこと：
- 
```
