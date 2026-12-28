# SKY VECTOR プライバシーポリシー

[English](#english) ｜ [アプリ一覧に戻る](../)

- 制定日: 2026年12月25日
- 改定日: 2026年12月28日（端末内にだけ保存する情報に、「自己ベストのスコア」と「操縦方法」を追加）
- 運営者: KOKOAPPS
- お問い合わせ: kokoapps@outlook.jp
- 対象: Android 版（Google Play）

本ポリシーは、スマートフォンを傾けて操縦する 3D シューティング ゲーム「SKY VECTOR」（以下「本アプリ」）における利用者情報の取り扱いを定めるものです。

## 1. 基本方針

本アプリには利用者登録・ログインの機能はなく、運営者のサーバーもありません。ひとりで遊ぶゲームで、ゲームの内容は端末の中だけで扱います。運営者がゲームの内容を収集することはありません。ただし、広告を表示するため Google LLC の広告サービス「Google AdMob」を利用しており、これにより一部の情報が Google に送信されます（第5条）。表示する広告は、ステージをクリアしたときのインタースティシャル広告（全画面広告）と、見るかどうかを選べるリワード広告（特典がもらえる動画広告）の 2 種類です（第4条）。本アプリにアプリ内課金（有料の販売）はありません。広告 SDK（第5条）のほかに、アクセス解析・クラッシュ収集のサービスは使用していません。

## 2. 端末内にだけ保存する情報

| 情報 | 目的 |
|---|---|
| 進み具合（クリアしたステージ、ステージごとの最高ランクと自己ベストのスコア、プロローグとエンディングを見たかどうか） | 続きから遊ぶため、記録を表示するため |
| 設定（表示する言語、操縦方法、操作の感度、上下操作の反転、水平線の固定、やさしいモード、音楽と効果音の音量、FPS の表示） | アプリの動作 |
| プレイの記録（遊んだ日時とステージ、結果・得点・撃墜数などの成績、画面の描画の速さ、端末の機種名・OS の種類・画像処理用チップ（GPU）の名前、遊んだときの設定〔操作の感度、上下操作の反転、水平線の固定、やさしいモード〕） | 動作の確認と不具合の調査のため（出撃が終わるたびに、端末内のファイルに書き込みます） |

データは端末内のアプリ専用領域に保存され、運営者に送信されません。設定画面の「進行をリセット」を押すと、クリアしたステージと最高ランクなどの進み具合を消せます（設定とプレイの記録は残ります）。アンインストールするか、端末の設定で本アプリのデータを消去すると、すべて削除されます。Android の自動バックアップ（Google ドライブへの保存）の対象からは外しています。機種によっては、新しい端末へデータを直接移す機能を使ったときに、端末から端末へコピーされることがあります。

## 3. 端末の機能・権限の利用

| 機能・権限 | 目的 | 情報の扱い |
|---|---|---|
| インターネット通信（INTERNET・ACCESS_NETWORK_STATE）、広告 ID（AD_ID）、通信の種類などの確認（READ_BASIC_PHONE_STATE）、裏側の処理（WAKE_LOCK・FOREGROUND_SERVICE） | 広告の表示・効果測定（広告のために加わる権限） | 第5条のとおり Google に送信されます |
| 振動（VIBRATE） | 被弾や警告などの手ごたえ | 端末内だけで使います |
| 端末の傾きと動き（モーションセンサー） | 端末を傾けて機体を操縦するため | 端末内だけで使い、保存も送信もしません |

位置情報・カメラ・マイク・連絡先・写真などの権限は使用しません。電話番号や通話の情報も読み取りません。

## 4. 広告の種類

- **ステージをクリアしたときの全画面広告（インタースティシャル広告）**: ステージをクリアしたあと、結果の画面が出る前に表示することがあります。表示する前に「このあと広告が流れます」とお知らせします。キャンペーンのステージを 3 つ以上クリアしてから表示し、出撃 2 回につき 1 回までです。アプリを起動している間は、前のインタースティシャル広告から 3 分間は表示しません。失敗したときと、その出撃で下記のリワード広告を見て再開したときは表示しません。特典はなく、広告の閉じるボタンで閉じると結果の画面に進みます。
- **特典がもらえる広告（リワード広告）**: 撃墜されたときの結果の画面で、利用者が「広告を見てコンティニュー」を押したときだけ表示します。最後まで見ると、機体の装甲と装備が元に戻り、撃墜された場所から再開できます。1 回の出撃で 1 回までです。見なくても、すべてのステージを遊べます。

  特典は、広告を最後まで見たと広告 SDK が知らせたときだけ受け取れます。もらえるのはゲームの中のことだけで、金銭や景品はありません。
- 上記のほかに広告は表示しません。バナー広告はありません。操縦している途中に全画面広告が自動で出ることはありません。

## 5. 広告配信のために外部へ送信される情報（外部送信）

| 送信先 | 送信される情報 | 目的 |
|---|---|---|
| Google LLC（Google AdMob / Google Mobile Ads SDK） | 広告識別子（Android の広告 ID）、アプリセット ID、広告 ID が使えないときに Google が運営者のアプリの中だけで使う識別子（パブリッシャー ファーストパーティ ID）、該当する場合は端末でログイン中のアカウントに関連する識別子、IP アドレス（おおよその位置の推定に使われる場合があります）、端末の機種・OS・言語などの端末情報、アプリの情報、アプリの起動・タップなどの操作、広告の表示・タップ・最後まで見たかどうかの状況、クラッシュ・起動時間・電池の消費などの診断情報 | 広告の配信・広告のパーソナライズ・効果測定・分析・不正防止・サービス改善（アプリセット ID の扱いは下記） |

- アプリセット ID は、分析や不正防止などのためのものです。Google Play のポリシーで定められた条件に従い、広告のパーソナライズと広告の効果測定には使わず、広告の目的で広告 ID などの識別子や個人の情報と結び付けることもしません。
- 広告の配信や効果測定にともない、Google と連携する第三者の広告事業者（広告配信事業者・効果測定事業者など）が、IP アドレスや識別子などの情報を受け取ることがあります。EEA・英国・スイスでは、同意画面で対象の事業者を確認できます。広告事業者の一覧（AdMob ヘルプ）: <https://support.google.com/admob/answer/9012903?hl=ja>
- 本アプリは、ゲームの内容（進み具合・設定・プレイの記録など）を広告 SDK に渡しません。
- 広告の内容は、ティーン以上向け（T）までに制限しています。
- 情報は、暗号化された通信（TLS）で Google に送信されます。
- Google は、Google のプライバシーポリシーと、運営者と Google の間の規約（Google 広告のデータ保護規約など）に従って情報を扱います。運営者は、これらの規約により、Google が本ポリシーと同等以上の保護を行うことを確認しています。
- 運営者は、広告 SDK が送信する情報を受け取らず、保存もしません。Google での保存期間は「Google が収集したデータの保持」（<https://policies.google.com/technologies/retention>）に従います。
- Google のプライバシーポリシー: <https://policies.google.com/privacy>
- Google がパートナーのサイトやアプリからの情報を使用する方法: <https://policies.google.com/technologies/partner-sites>
- Google によるビジネスデータの取り扱い: <https://business.safety.google/privacy/>

本条は、日本の電気通信事業法に定める外部送信規律に基づく公表を兼ねます。

## 6. 広告のパーソナライズと同意

- **欧州経済領域（EEA）・英国・スイス**: 初回起動時などに、Google 認定の同意管理ツール（UMP）で広告に関する同意を確認します。広告のパーソナライズは、同意がある場合だけ行われます。同意しない場合も広告が表示されることがありますが、選択に応じて、パーソナライズされない広告や制限付きの広告になります。
- **米国の一部の州**: 運営者が AdMob で米国の州のプライバシー法向けの設定を行い、お住まいの州で選択が求められる場合は、タイトル画面の左下に「プライバシー設定」が表示され、そこから個人情報の「販売・共有」をオプトアウトできます。
- **その他の地域**: 広告は既定でパーソナライズされます。下記の方法で、広告 ID を削除・リセットできます。
- 回答は、タイトル画面の「プライバシー設定」からいつでも変更・取り消しできます（表示されるのは、上記の同意や選択が必要な地域だけです）。回答は端末内に保存され、広告の配信のために Google と広告事業者に伝えられます。アンインストールするか、本アプリのデータを消去すると、端末から消えます。
- **Android**: 端末の設定（「Google」→「広告」など。機種により異なります）で、広告 ID の削除・リセットができます。
- Google のマイ アド センター（Google が保有する情報の確認・削除）: <https://myadcenter.google.com/>
- **EEA・英国・スイスの利用者の方へ**: 広告 SDK による情報の収集については、運営者（KOKOAPPS、kokoapps@outlook.jp）と Google がそれぞれ管理者にあたります。法的根拠は、端末への情報の保存・読み取りとパーソナライズ広告については同意（GDPR 第 6 条 1 項 (a)）、広告の配信・効果測定・不正防止については、同意管理ツールで示す範囲での正当な利益（同 (f)）です。Google LLC（米国）への移転は、Google の規約に定める保護措置（EU-米国データ・プライバシー・フレームワーク、標準契約条項など）に基づきます。利用者には、アクセス、訂正、消去、処理の制限、異議、データポータビリティの権利があり、同意はいつでも撤回できます。お住まいの国のデータ保護監督機関に苦情を申し立てることもできます。

## 7. アプリ内課金

本アプリには、アプリ内課金（有料のアイテム・広告の非表示などの販売）はありません。決済の情報を扱うことはありません。

## 8. 第三者提供

第5条の広告配信を除き、本アプリが利用者の情報を外部へ送信したり第三者に提供したりすることはありません。運営者は、第11条のお問い合わせで受け取るものを除き、利用者の情報を保有していません。

## 9. 対象年齢

本アプリは13歳以上の方を対象としており、13歳未満の子どもを対象にしたものではありません。

## 10. 利用者の権利

運営者は、第11条のお問い合わせで受け取るものを除き、利用者の情報を保有していません。端末内のデータは、アンインストールか、端末の設定での本アプリのデータの消去で消せます。広告に関する情報は、第6条の方法または Google の窓口から管理できます。

## 11. お問い合わせ時の情報

お問い合わせ（kokoapps@outlook.jp）をいただいた場合、メールアドレスとお問い合わせ内容を回答と不具合の修正のためにのみ利用し、必要な期間を過ぎたら削除します。

## 12. 改定

本ポリシーを改定する場合は本ページを更新し、重要な変更はアプリ内またはストアの掲載ページでお知らせします。

---

<a id="english"></a>

# SKY VECTOR Privacy Policy (English)

[All apps](../)

- Effective date: December 25, 2026
- Last updated: December 28, 2026 (added your best scores and the steering method to the information stored only on your device)
- Operator: KOKOAPPS
- Contact: kokoapps@outlook.jp
- Applies to: Android (Google Play)

## 1. Overview
This policy explains how user information is handled in SKY VECTOR ("the App"), a 3D shooting game in which you fly by tilting your phone. The App has no accounts and no servers. It is a single-player game, and the game is handled only on your device; the operator does not collect any game content. The App shows ads through Google AdMob (Google LLC), which receives some information as described in Section 5. The App shows two types of ads: interstitial (full-screen) ads when you clear a stage, and optional rewarded ads (videos that give you an in-game reward) (Section 4). The App has no in-app purchases. Apart from the ads SDK (Section 5), the App contains no analytics or crash-reporting services.

## 2. Information stored only on your device
- **Progress** (the stages you have cleared, your best rank and best score on each stage, and whether you have seen the prologue and the ending): to let you continue playing and to show your records.
- **Settings** (display language, steering method, control sensitivity, inverted pitch, level horizon, easy mode, music and sound-effect volume, and the FPS display): to run the App.
- **Play logs** (the date, time and stage you played; results such as the outcome, score and number of enemies shot down; how fast the screen was drawn; your device's model name, type of OS and graphics chip (GPU) name; and the settings used, namely control sensitivity, inverted pitch, level horizon and easy mode): to check how the App runs and to look into problems. A file is written on your device each time a sortie ends.

This data is stored in the App's private storage on your device and is not sent to the operator. "Reset progress" in Settings erases your progress, such as cleared stages and best ranks (settings and play logs remain). All of the data is removed when you uninstall the App or clear the App's data in your device settings. It is excluded from Android's automatic cloud backup (Google Drive). On some devices, it may still be copied directly from one device to another when you use a feature that transfers data to a new device.

## 3. Device features and permissions
- **Internet access and advertising** (INTERNET, ACCESS_NETWORK_STATE, the advertising ID permission AD_ID, READ_BASIC_PHONE_STATE for checking things such as the network type, and WAKE_LOCK and FOREGROUND_SERVICE for background work; all added for advertising): used to show and measure ads (see Section 5).
- **Vibration** (VIBRATE): feedback for hits, warnings and similar events, used only on your device.
- **Device tilt and movement (motion sensors)**: used to fly the aircraft by tilting your device. It is used only on your device and is neither stored nor sent.

The App does not use location, camera, microphone, contacts or photo permissions, and it does not read your phone number or call information.

## 4. Types of ads
- **Full-screen ads when you clear a stage (interstitial ads)**: may be shown after you clear a stage, before the results screen appears. The App tells you "An ad will play next" first. They appear only after you have cleared three or more campaign stages, and at most once every two sorties. While the App is running, they are not shown within three minutes of the previous interstitial ad. They are not shown when you fail a stage, or when you continued that sortie by watching the rewarded ad below. They give no reward; closing one with the ad's close button takes you to the results screen.
- **Ads that give you a reward (rewarded ads)**: shown only when you press "Watch an ad to continue" on the results screen after being shot down. Watch to the end to restore your aircraft's armour and equipment and resume from where you were shot down, up to once per sortie. You can play every stage without watching them.

  You get a reward only when the ads SDK reports that you watched the ad to the end. Rewards exist only inside the game, with no money or prizes.
- The App shows no other ads. There are no banner ads. No full-screen ad appears automatically while you are flying.

## 5. Information sent for advertising
Google LLC (Google Mobile Ads SDK) may collect: the Android advertising ID, the app set ID, an identifier that Google uses only within the operator's apps when the advertising ID is unavailable (publisher first-party ID), identifiers related to accounts signed in on the device (if applicable), IP address (may be used to estimate approximate location), device information (model, OS, language), app information, interactions such as app launches and taps, ad impressions, clicks and whether an ad was watched to the end, and diagnostics such as crash data, app launch time and energy usage — for ad delivery, ad personalization, measurement, analytics, fraud prevention and service improvement (for the app set ID, see below).
- The app set ID is for purposes such as analytics and fraud prevention. In line with Google Play policy, it is not used for ad personalization or ad measurement, and it is not linked to the advertising ID, other identifiers or personal data for advertising purposes.
- When ads are served and measured, third-party ad companies that work with Google (such as ad servers and measurement providers) may receive information such as your IP address and identifiers. In the EEA, the UK and Switzerland, you can see these companies on the consent screen. List of ad companies (AdMob Help): <https://support.google.com/admob/answer/9012903?hl=en>
- The App does not pass game content (such as your progress, settings or play logs) to the ads SDK.
- Ad content is limited to the rating "T" (suitable for teens and older audiences) or below.
- The information is sent to Google over encrypted connections (TLS).
- Google handles the information under the Google Privacy Policy and the terms between the operator and Google (such as the Google Ads Data Protection Terms). Through these terms the operator has confirmed that Google protects the information at least as well as this policy does.
- The operator does not receive or store the information the ads SDK sends. Google keeps it as described in "How Google retains data we collect" (<https://policies.google.com/technologies/retention>).
- Google Privacy Policy: <https://policies.google.com/privacy>
- How Google uses information from sites or apps that use its services: <https://policies.google.com/technologies/partner-sites>
- Google Business Data Responsibility: <https://business.safety.google/privacy/>

This section also serves as the public notice required by the external transmission rules of Japan's Telecommunications Business Act.

## 6. Personalized ads and consent
- **EEA, UK and Switzerland**: a Google-certified consent tool (UMP) asks for your consent, for example on first launch. Ads are personalized only with your consent. If you do not consent, ads may still be shown, but they are non-personalized or limited according to your choices.
- **Some US states**: if the operator has configured AdMob's US state privacy settings and your state requires a choice, "Privacy settings" appears at the bottom left of the title screen, where you can opt out of the "sale" or "sharing" of personal information.
- **Other regions**: ads are personalized by default. You can delete or reset your advertising ID as described below.
- You can change or withdraw your choices anytime under "Privacy settings" on the title screen (shown only in the regions above that require consent or a choice). Your choices are saved on your device and passed to Google and ad companies for ad delivery. They are removed from your device when you uninstall the App or clear its data.
- **Android**: you can delete or reset your advertising ID in device settings (e.g., Google > Ads; this varies by device).
- Google My Ad Center (review or delete information Google holds): <https://myadcenter.google.com/>
- **Users in the EEA, the UK and Switzerland**: for the collection by the ads SDK, the operator (KOKOAPPS, kokoapps@outlook.jp) and Google are each controllers. Legal bases: consent (Art. 6(1)(a) GDPR) for storing and reading information on your device and for personalized ads; legitimate interests (Art. 6(1)(f) GDPR) for serving ads, measurement and fraud prevention, to the extent shown in the consent tool. Transfers to Google LLC (United States) rely on the safeguards in Google's terms (the EU-U.S. Data Privacy Framework, standard contractual clauses, etc.). You have the rights of access, rectification, erasure, restriction, objection and data portability, and you can withdraw your consent at any time. You can also lodge a complaint with your data protection authority.

## 7. In-app purchases
The App has no in-app purchases (it sells no paid items and no removal of ads) and handles no payment information.

## 8. Sharing with third parties
Apart from the advertising described in Section 5, the App does not send your information outside the device or share it with third parties. Except for your inquiries in Section 11, the operator holds no information about you.

## 9. Children
The App is intended for users aged 13 and over and is not directed at children under 13.

## 10. Your rights
Except for your inquiries in Section 11, the operator holds no information about you. You can erase on-device data by uninstalling the App or by clearing the App's data in your device settings. Advertising data can be managed as described in Section 6 or via Google.

## 11. Contacting us
If you contact us (kokoapps@outlook.jp), your email address and message are used only to reply and to fix problems, and are deleted when no longer needed.

## 12. Changes
We will update this page when this policy changes and announce significant changes in the App or on the store listing.
