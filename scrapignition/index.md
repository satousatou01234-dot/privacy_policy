# Scrap Ignition プライバシーポリシー

[English](#english) ｜ [アプリ一覧に戻る](../)

- 制定日: 2026年12月13日
- 改定日: 2026年12月27日（端末内にだけ保存する設定の一覧に、「照準の速さ」と「通信を読み終えるまで止める」を追加。外部に送信する情報は変わりません）
- 運営者: KOKOAPPS
- お問い合わせ: kokoapps@outlook.jp
- 対象: Android 版（Google Play）

本ポリシーは、見下ろし型のステルス アクション ゲーム「Scrap Ignition」（以下「本アプリ」）における利用者情報の取り扱いを定めるものです。

## 1. 基本方針

本アプリには利用者登録・ログインの機能はなく、運営者のサーバーもありません。ひとりで遊ぶゲームで、ゲームの内容は端末の中だけで扱います。運営者がゲームの内容を収集することはありません。ただし、広告を表示するため Google LLC の広告サービス「Google AdMob」を利用しており、これにより一部の情報が Google に送信されます（第5条）。表示する広告は、バナー広告、見るかどうかを選べるリワード インタースティシャル広告（特典がもらえる広告）、セクターをクリアしてアジトに戻ったときのインタースティシャル広告（全画面広告）の 3 種類です（第4条）。本アプリにアプリ内課金（有料の販売）はありません。アクセス解析・クラッシュ収集のサービスは使用していません。

## 2. 端末内にだけ保存する情報

| 情報 | 目的 |
|---|---|
| 進行状況（覚えたレシピ・ブループリントの割り当て・拾った収集品とパーツ・倒したボス・開けた壁や近道・出撃と回収の回数・見た会話など） | 続きから遊ぶため |
| 出撃の途中セーブ（いるセクター・部屋・位置、ハート・弾・素材・トラップ、部屋の様子、その出撃の記録〔経過時間・倒した数など〕、その出撃で特典の広告を使ったかどうか、保存した日時） | 中断した出撃を再開するため |
| 設定（表示する言語、カットインの表示、BGM・効果音の音量、セーフエリアで流す BGM、照準の速さ、通信を読み終えるまで止めるかどうか） | アプリの動作 |

データは端末内のアプリ専用領域に保存され、運営者に送信されません。アンインストールですべて削除されます。設定画面の「セーブデータを消す」でも、進行状況と途中セーブを消去できます（設定は残ります）。OS のバックアップ機能の対象になる場合があり、その取り扱いは各社の規約に従います。

## 3. 端末の機能・権限の利用

| 機能・権限 | 目的 | 情報の扱い |
|---|---|---|
| インターネット通信（INTERNET・ACCESS_NETWORK_STATE）、広告 ID（AD_ID）、Android の広告向けの仕組み〔プライバシー サンドボックス〕（ACCESS_ADSERVICES_AD_ID・ACCESS_ADSERVICES_ATTRIBUTION・ACCESS_ADSERVICES_TOPICS）、裏側の処理（WAKE_LOCK・FOREGROUND_SERVICE） | 広告の表示・効果測定（INTERNET 以外は広告 SDK が加える権限） | 第5条のとおり Google に送信されます |
| 振動（触覚フィードバック） | 敵に見つかったときに、端末を短く振動させる | 端末の外には送信しません（権限は使いません） |

位置情報・カメラ・マイク・連絡先・写真などの権限は使用しません。BGM・効果音はアプリに同梱したものを再生します。設定画面の「プライバシーポリシー」を押すと、本ページを端末のブラウザーで開きます。

## 4. 広告の種類

- **バナー広告**: アジト（出撃の準備をする画面）の下に表示します。出撃中（遊んでいる画面）には表示しません。
- **特典がもらえる広告（リワード インタースティシャル広告）**: 次の 3 つの場面で、特典と、見ないで続ける方法を示したうえで表示します。見るかどうかは任意で、見なくてもゲームのすべての機能を利用できます。
  - **セーフエリアの補給**: ハートが減った状態でセーフエリアに入ったとき、無線で「広告を見るとハートが全回復」と持ちかけます。「見る」を選んだときだけ広告が始まり、「見ない」を選ぶと始まりません。特典はハートの全回復で、1 回の出撃に 1 回までです。
  - **倒れたときの復活**: ハートがなくなって倒れたとき、案内の画面を出します。「広告を見て復活」を選んだときだけ広告が始まり、その場で立ち上がってハートが全回復します。「回収してもらう（強制送還）」を選ぶと広告は始まらず、今までどおりアジトに戻ります。1 回の出撃に 1 回までです。
  - **帰還時の応急パッチ**: 出撃からアジトに戻ったとき（帰還 3 回に 1 回まで。下のセクタークリア時の広告を表示した帰還では出さず、あとの帰還に回します。アプリを起動している間は、前の案内・セクタークリア時の広告から 5 分以上あけます。倒れて戻ったときと、応急パッチをすでに持っているときは出しません）、案内の画面で、特典（次の出撃に応急パッチを 1 つ持っていける）と、5 秒後に広告が始まることを示します。「見ない」を押すと広告は始まりません。「今すぐ見る」を押すとすぐに始まり、どちらも押さないと 5 秒後に始まります。

  特典は、広告を最後まで見たと広告 SDK が知らせたときだけ受け取れます。広告の間、ゲームは止まります。もらえるのはゲームの中のものだけで、金銭や景品はありません。
- **セクタークリア時の全画面広告（インタースティシャル広告）**: セクターのボスを倒したあと、結果の画面で「アジトへ戻る」を押したときに、アジトの画面に切り替わる前に表示します。特典はなく、広告の閉じるボタンで閉じるとアジトに戻ります。アプリを起動している間は、前の全画面広告（この広告と、上の特典がもらえる広告）から 5 分以上あけます。撤退したとき・倒れて戻ったとき・戻って物語の会話が流れるときは表示しません。
- 上記のほかに広告は表示しません。出撃中（遊んでいる途中）に、案内なしで全画面広告が出ることはありません。

## 5. 広告配信のために外部へ送信される情報（外部送信）

| 送信先 | 送信される情報 | 目的 |
|---|---|---|
| Google LLC（Google AdMob / Google Mobile Ads SDK） | 広告識別子（Android の広告 ID）、アプリセット ID、IP アドレス（おおよその位置の推定に使われる場合があります）、端末の機種・OS・言語などの端末情報、アプリの情報、広告の表示・タップ・最後まで見たかどうかの状況、クラッシュなどの診断情報 | 広告の配信・広告のパーソナライズ・効果測定・不正防止・サービス改善 |

- 本アプリは、ゲームの内容（進行状況・途中セーブなど）を広告 SDK に渡しません。
- 広告 SDK は、端末の設定に応じて、Android の広告向けの仕組み（プライバシー サンドボックス：広告のトピック・アトリビューション〔広告の効果測定〕など）を使う場合があります。端末の設定（「設定」→「セキュリティとプライバシー」→「プライバシー」→「広告」など。機種・OS の版により異なります）で管理できます。
- 情報は、暗号化された通信（TLS）で Google に送信されます。
- Google は、Google のプライバシーポリシーと、運営者と Google の間の規約（Google 広告のデータ保護規約など）に従って情報を扱います。運営者は、これらの規約により、Google が本ポリシーと同等以上の保護を行うことを確認しています。
- 運営者は、広告 SDK が送信する情報を受け取らず、保存もしません。Google での保存期間は「Google によるデータの保持」（<https://policies.google.com/technologies/retention>）に従います。
- Google のプライバシーポリシー: <https://policies.google.com/privacy>
- Google がパートナーのサイトやアプリからの情報を使用する方法: <https://policies.google.com/technologies/partner-sites>

本条は、日本の電気通信事業法に定める外部送信規律に基づく公表を兼ねます。

## 6. 広告のパーソナライズと同意

- **欧州経済領域（EEA）・英国・スイス**: 初回起動時などに、Google 認定の同意管理ツール（UMP）で広告に関する同意を確認します。広告のパーソナライズは、同意がある場合だけ行われます。同意しない場合も広告が表示されることがありますが、選択に応じて、パーソナライズされない広告や制限付きの広告になります。
- **米国の一部の州**: 運営者が AdMob で米国の州のプライバシー法向けの設定を行い、お住まいの州で選択が求められる場合は、設定画面に「広告のプライバシー設定」が表示され、そこから個人情報の「販売・共有」をオプトアウトできます。
- **その他の地域**: 広告は既定でパーソナライズされます。下記の方法で、広告 ID を削除・リセットできます。
- 回答は、設定画面の「広告のプライバシー設定」からいつでも変更・取り消しできます（表示されるのは、上記の同意や選択が必要な地域だけです）。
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

運営者は、第11条のお問い合わせで受け取るものを除き、利用者の情報を保有していません。端末内のデータは、アンインストールで消去できます（進行状況と途中セーブは、設定画面の「セーブデータを消す」でも消去できます）。広告に関する情報は、第6条の方法または Google の窓口から管理できます。

## 11. お問い合わせ時の情報

お問い合わせ（kokoapps@outlook.jp）をいただいた場合、メールアドレスとお問い合わせ内容を回答と不具合の修正のためにのみ利用し、必要な期間を過ぎたら削除します。

## 12. 改定

本ポリシーを改定する場合は本ページを更新し、重要な変更はアプリ内またはストアの掲載ページでお知らせします。

---

<a id="english"></a>

# Scrap Ignition Privacy Policy (English)

[All apps](../)

- Effective date: December 13, 2026
- Last updated: December 27, 2026 (added “Aim speed” and “Pause until comms are read” to the list of settings stored only on your device; the information sent outside the device has not changed)
- Operator: KOKOAPPS
- Contact: kokoapps@outlook.jp
- Applies to: Android (Google Play)

## 1. Overview
Scrap Ignition ("the App") is a top-down stealth action game with no accounts and no servers. It is a single-player game, and the game is handled only on your device; the operator does not collect any game content. The App shows ads through Google AdMob (Google LLC), which receives some information as described in Section 5. The App shows three types of ads: banner ads, optional rewarded interstitial ads that give you an in-game reward, and interstitial (full-screen) ads when you return to the hideout after clearing a sector (Section 4). The App has no in-app purchases. The App contains no analytics or crash-reporting SDKs.

## 2. Information stored only on your device
- **Progress** (recipes you have learned, blueprint assignments, collectibles and parts you have picked up, bosses defeated, walls and shortcuts you have opened, the number of sorties and recoveries, conversations you have seen, etc.): to let you continue playing.
- **Mid-sortie save** (your sector, room and position; hearts, ammo, materials and traps; the state of the rooms; records of that sortie such as elapsed time and enemies defeated; whether you used a reward ad in that sortie; and when it was saved): to let you resume an interrupted sortie.
- **Settings** (display language, cut-ins, music and sound-effect volume, the music played in safe areas, aim speed, and whether the game pauses until you finish reading radio messages): to run the App.

This data is stored in the App's private storage on your device and is not sent to the operator. All data is removed when you uninstall the App. You can also erase your progress and mid-sortie save with "Delete Save Data" in Settings (your settings are kept). Data may be included in OS backups, governed by those providers' terms.

## 3. Device features and permissions
- **Internet access and advertising** (INTERNET, ACCESS_NETWORK_STATE, the advertising ID permission AD_ID, the Android Privacy Sandbox permissions ACCESS_ADSERVICES_AD_ID, ACCESS_ADSERVICES_ATTRIBUTION and ACCESS_ADSERVICES_TOPICS, and WAKE_LOCK and FOREGROUND_SERVICE for background work; all but INTERNET are added by the ads SDK): used to show and measure ads (see Section 5).
- **Vibration (haptic feedback)**: a short vibration when enemies spot you. Nothing is sent off the device, and no permission is used.

The App does not use location, camera, microphone, contacts or photo permissions. Music and sound effects are bundled with the App. Tapping "Privacy Policy" in Settings opens this page in your device's browser.

## 4. Types of ads
- **Banner ads**: shown at the bottom of the hideout (the screen where you prepare for a sortie). They never appear during a sortie while you play.
- **Ads that give you a reward (rewarded interstitial ads)**: offered in the three situations below, always showing the reward and how to continue without watching. Watching is optional; every feature of the game works without it.
  - **Supply in safe areas**: when you enter a safe area with lost hearts, the game offers over the radio to restore all your hearts if you watch an ad. The ad starts only if you choose "Watch"; choosing "No Thanks" starts nothing. Once per sortie.
  - **Revive when you fall**: when you run out of hearts, an offer screen appears. The ad starts only if you choose "Watch Ad & Revive", and you then get back up right there with all hearts restored. If you choose "Get Recovered (Emergency Extraction)", no ad starts and you return to the hideout as usual. Once per sortie.
  - **First-aid patch on return**: when you return to the hideout from a sortie (at most once every three returns; on a return that shows the sector-clear ad below, the offer is not shown and moves to a later return; while the App stays open, at least five minutes after the previous offer or sector-clear ad; never after you return by falling, or while you already carry a patch), an offer screen shows the reward (one first-aid patch to take on your next sortie) and that the ad will start in 5 seconds. Tapping "No Thanks" starts nothing; tapping "Watch Now" starts the ad at once; if you tap neither, it starts after 5 seconds.

  You get a reward only when the ads SDK reports that you watched the ad to the end. The game is paused while an ad is shown. Rewards exist only inside the game, with no money or prizes.
- **Full-screen ads after clearing a sector (interstitial ads)**: after you defeat a sector's boss, shown when you tap "Return to Hideout" on the results screen, before the hideout screen appears. They give no reward; closing one with the ad's close button takes you to the hideout. While the App stays open, they are shown at least five minutes after the previous full-screen ad (this ad or the reward ads above). They are not shown when you retreat, when you return by falling, or when a story conversation plays on your return.
- The App shows no other ads. No full-screen ad appears without an offer while you play a sortie.

## 5. Information sent for advertising
Google LLC (Google Mobile Ads SDK) may collect: the Android advertising ID, the app set ID, IP address (may be used to estimate approximate location), device information (model, OS, language), app information, ad impressions, clicks and whether an ad was watched to the end, and diagnostics such as crash data — for ad delivery, ad personalization, measurement, fraud prevention and service improvement.
- The App does not pass game content (such as your progress or mid-sortie save) to the ads SDK.
- Depending on your device settings, the ads SDK may use Android's advertising features (the Privacy Sandbox, such as ad topics and attribution for ad measurement). You can manage them in your device settings (e.g., Settings > Security & privacy > Privacy > Ads; this varies by device and Android version).
- The information is sent to Google over encrypted connections (TLS).
- Google handles the information under the Google Privacy Policy and the terms between the operator and Google (such as the Google Ads Data Protection Terms). Through these terms the operator has confirmed that Google protects the information at least as well as this policy does.
- The operator does not receive or store the information the ads SDK sends. Google keeps it as described in "How Google retains data we collect" (<https://policies.google.com/technologies/retention>).
- Google Privacy Policy: <https://policies.google.com/privacy>
- How Google uses information from sites or apps that use its services: <https://policies.google.com/technologies/partner-sites>

## 6. Personalized ads and consent
- **EEA, UK and Switzerland**: a Google-certified consent tool (UMP) asks for your consent, for example on first launch. Ads are personalized only with your consent. If you do not consent, ads may still be shown, but they are non-personalized or limited according to your choices.
- **Some US states**: if the operator has configured AdMob's US state privacy settings and your state requires a choice, "Ad Privacy Settings" appears in Settings, where you can opt out of the "sale" or "sharing" of personal information.
- **Other regions**: ads are personalized by default. You can delete or reset your advertising ID as described below.
- You can change or withdraw your choices anytime under "Ad Privacy Settings" in Settings (shown only in the regions above that require consent or a choice).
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
Except for your inquiries in Section 11, the operator holds no information about you. You can erase on-device data by uninstalling the App (you can also erase your progress and mid-sortie save with "Delete Save Data" in Settings). Advertising data can be managed as described in Section 6 or via Google.

## 11. Contacting us
If you contact us (kokoapps@outlook.jp), your email address and message are used only to reply and to fix problems, and are deleted when no longer needed.

## 12. Changes
We will update this page when this policy changes and announce significant changes in the App or on the store listing.
