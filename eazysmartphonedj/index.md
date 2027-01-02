# Eazy Smartphone DJ プライバシーポリシー

[English](#english) ｜ [アプリ一覧に戻る](../)

- 制定日: 2027年1月2日
- 運営者: KOKOAPPS
- お問い合わせ: kokoapps@outlook.jp
- 対象: Android 版（Google Play）

本ポリシーは、端末に入っている曲を自動でつないで再生する DJ アプリ「Eazy Smartphone DJ」（以下「本アプリ」）における利用者情報の取り扱いを定めるものです。

## 1. 基本方針

本アプリには利用者登録・ログインの機能はなく、運営者のサーバーもありません。曲の解析・ミックス・録音・書き出しは、すべて端末の中で行います。選んだ曲や作ったミックスが運営者に送信されることはありません。

端末の外と情報をやり取りするのは、次の 2 つです。

- **広告**: Google LLC の広告サービス「Google AdMob」のバナー広告を表示しており、これにより一部の情報が Google に送信されます（第5条）。
- **「みんなで聴く」**: この機能を使ったときだけ、同じ Wi-Fi などにつながっている端末と、音や曲名などを直接やり取りします（第4条）。

本アプリにアプリ内課金（有料の販売）はありません。広告 SDK（第5条）のほかに、アクセス解析・クラッシュ収集のサービスは使用していません。

## 2. 端末内にだけ保存する情報

| 情報 | 目的 |
|---|---|
| 曲のリスト（選んだ曲のファイルの場所、曲名、アーティスト名、長さ、つなぎ方の編集内容） | 再生とミックスのため、次に開いたときに続きから使うため |
| 曲の解析結果（テンポ〔BPM〕、キー、音量、波形など） | テンポや音量を合わせて曲をつなぐため、波形を表示するため |
| 設定（テンポ合わせ、イコライザー、1 曲の再生時間など） | アプリの動作 |
| 録音・書き出しの途中のファイル（一時的なもの） | 録音・書き出しのため。保存または破棄すると消します。残った場合も、次に本アプリを起動したときに消します |

- 本アプリが読み取るのは、利用者がファイルの選択画面で選んだ曲と、選んだフォルダーの中の曲だけです。端末の中のほかの曲やファイルを、許可なく探すことはありません。選んだファイルやフォルダーを読み取る許可は、本アプリを次に起動したときにも続きます。リストから曲を消しても、この許可が残ることがあります。残った許可は、アンインストールするか、端末の設定で本アプリのデータを消去すると取り消されます。
- 曲のファイルに埋め込まれたジャケット画像は、表示のために読み込むだけで、保存しません。
- データは端末内のアプリ専用領域に保存され、運営者に送信されません。アンインストールするか、端末の設定で本アプリのデータを消去すると、すべて削除されます。
- 録音や書き出しで保存したミックスのファイルは、利用者が選んだ場所に保存されます。アンインストールしても残るため、不要になったらご自身で削除してください。
- 曲の選択や保存先にクラウドストレージ（Google ドライブなど）を選んだ場合、そのファイルの通信と保管はそのサービスが行い、各サービスの規約に従います。
- Android の自動バックアップ（Google ドライブへの保存）の対象からは外しています。機種によっては、新しい端末へデータを直接移す機能を使ったときに、端末から端末へコピーされることがあります。

## 3. 端末の機能・権限の利用

| 機能・権限 | 目的 | 情報の扱い |
|---|---|---|
| インターネット通信（INTERNET） | 広告の表示と、「みんなで聴く」の通信 | 第4条・第5条のとおりです |
| 通信の状態の確認（ACCESS_NETWORK_STATE・READ_BASIC_PHONE_STATE）、広告 ID（AD_ID） | 広告の表示・効果測定（広告のために加わる権限） | 第5条のとおり Google に送信されます |
| 画面を消しても再生を続けるための権限（FOREGROUND_SERVICE・FOREGROUND_SERVICE_MEDIA_PLAYBACK・WAKE_LOCK） | ほかのアプリを使っているときや画面を消したときも、音楽の再生・共有を続けるため（WAKE_LOCK・FOREGROUND_SERVICE は広告 SDK も使います） | 端末内だけで使います |
| ファイルの選択画面 | 曲を選ぶため、ミックスの保存先を選ぶため | 利用者が選んだファイル・フォルダーだけを扱います |

- **マイクは使いません。** 「録音する」は、本アプリが再生しているミックスの音をそのままファイルにする機能で、まわりの音は録りません。
- 位置情報・カメラ・マイク・連絡先・写真などの権限は使用しません。電話番号や通話の情報も読み取りません。
- 再生中や一時停止中は、曲名・アーティスト名・次の曲名が通知・ロック画面・メディアの操作画面に表示されます。端末につないだイヤホンや車載機器などにも表示されることがあります。「みんなで聴く」で参加しているときは、共有元から受け取った曲名・アーティスト名と、共有元の端末の名前が表示されます。
- 絵文字を正しく表示するため、端末の Google Play 開発者サービスに絵文字のフォントを求めることがあります。このとき、曲やミックスの情報は渡しません。

## 4. 「みんなで聴く」でやり取りする情報

「みんなで聴く」は、1 台の端末の音を、同じ Wi-Fi やテザリングにつながっている最大 10 台の端末で一緒に聴く機能です。使わない限り、次の通信は行いません。

| 場面 | やり取りする情報 | 相手 |
|---|---|---|
| 「みんなで聴く」の画面を開いている間 | 共有中の端末を探すための信号 | 同じネットワークの端末 |
| 音を共有している間 | 端末の名前（端末の設定で付けた名前。最大 20 文字）と、ネットワーク内での IP アドレス。共有中の端末として見つけてもらうために知らせます | 同じネットワークの端末 |
| 参加している端末がある間 | 共有元から: 再生中のミックスの音、曲名、アーティスト名、次の曲名、つなぎ方、再生の状態。参加した端末から: 端末の名前、音を合わせるための時刻の信号 | 共有元の端末と、参加した端末 |

- 通信は端末どうしで直接行い、運営者や Google のサーバーは通りません。運営者がこの情報を受け取ることはありません。
- **この通信は暗号化されておらず、参加にパスワードは要りません。** 同じネットワークにいる人は、共有中の音を聴いたり、端末の名前や曲名を見たりできます。信頼できる Wi-Fi やテザリングで使い、カフェなどの公共の Wi-Fi では共有しないことをおすすめします。
- 端末の名前に本名などが入っている場合は、共有や参加の前に、端末の設定（「デバイス情報」など。機種により異なります）で変えられます。
- 共有は、ほかのアプリを使っている間や画面を消した間も続きます。共有を止めるか本アプリを終了すると、通信も終わります。
- 参加しているときの通信は、ほかのアプリを使っている間、画面を消した間、一時停止している間も続きます。「抜ける」を押すか、共有元が共有を止めるか、本アプリを終了すると終わります。
- 受け取った音・曲名・端末の名前は、再生と表示のために一時的に使うだけで、端末に保存しません。

## 5. 広告配信のために外部へ送信される情報（外部送信）

| 送信先 | 送信される情報 | 目的 |
|---|---|---|
| Google LLC（Google AdMob。Google Mobile Ads SDK・User Messaging Platform SDK） | 広告識別子（Android の広告 ID）、アプリセット ID、広告 ID が使えないときに Google が運営者のアプリの中だけで使う識別子（パブリッシャー ファーストパーティ ID）、該当する場合は端末でログイン中のアカウントに関連する識別子、IP アドレス（おおよその位置の推定に使われる場合があります）、端末の機種・OS・言語などの端末情報、アプリの情報、アプリの起動・タップなどの操作、広告の表示・タップの状況、クラッシュ・起動時間・電池の消費などの診断情報、広告に関する同意の状態 | 広告の配信・広告のパーソナライズ・効果測定・分析・不正防止・サービス改善、同意の内容に従った広告の配信（アプリセット ID の扱いは下記） |

- 広告に関する同意が必要かどうかを確かめるため、本アプリを起動するたびに、同意管理ツールがアプリの情報・端末の機種・OS・言語・保存済みの同意の状態などを Google に送信します。広告 SDK は、初回はこの確認（必要な場合は同意画面での回答）のあとに動き始めます。2 回目からは、前回までに保存した結果をもとに、確認の返事を待たずに動き始めることがあります。
- 表示する広告は、メイン画面の上端に出すバナー広告（帯状の広告）だけです。全画面の広告、動画を見ると特典がもらえる広告は表示しません。再生・録音・書き出しの音に広告が入ることもありません。
- 本アプリは、曲のリスト・曲名・音・ミックス・「みんなで聴く」でやり取りする情報を広告 SDK に渡しません。
- アプリセット ID は、分析や不正防止などのためのものです。Google Play のポリシーで定められた条件に従い、広告のパーソナライズと広告の効果測定には使わず、広告の目的で広告 ID などの識別子や個人の情報と結び付けることもしません。
- 広告の配信や効果測定にともない、Google と連携する第三者の広告事業者（広告配信事業者・効果測定事業者など）が、IP アドレスや識別子などの情報を受け取ることがあります。EEA・英国・スイスでは、同意画面で対象の事業者を確認できます。広告事業者の一覧（AdMob ヘルプ）: <https://support.google.com/admob/answer/9012903?hl=ja>
- 広告の内容は、全年齢向け（G）に制限しています。
- 情報は、暗号化された通信（TLS）で Google に送信されます。
- Google は、Google のプライバシーポリシーと、運営者と Google の間の規約（Google 広告のデータ保護規約など）に従って情報を扱います。運営者は、これらの規約により、Google が本ポリシーと同等以上の保護を行うことを確認しています。
- 運営者は、広告 SDK が送信する情報を受け取らず、保存もしません。Google での保存期間は「Google が収集したデータの保持」（<https://policies.google.com/technologies/retention>）に従います。
- Google のプライバシーポリシー: <https://policies.google.com/privacy>
- Google がパートナーのサイトやアプリからの情報を使用する方法: <https://policies.google.com/technologies/partner-sites>
- Google によるビジネスデータの取り扱い: <https://business.safety.google/privacy/>

本条は、日本の電気通信事業法に定める外部送信規律に基づく公表を兼ねます。

## 6. 広告のパーソナライズと同意

- **欧州経済領域（EEA）・英国・スイス**: 初回起動時などに、Google 認定の同意管理ツール（UMP）で広告に関する同意を確認します。広告のパーソナライズは、同意がある場合だけ行われます。同意しない場合も広告が表示されることがありますが、選択に応じて、パーソナライズされない広告や制限付きの広告になります。
- **米国の一部の州**: 運営者が AdMob で米国の州のプライバシー法向けの設定を行い、お住まいの州で選択が求められる場合は、設定画面に「広告のプライバシー設定」が表示され、そこから個人情報の「販売・共有」をオプトアウトできます。
- **その他の地域**: 広告は既定でパーソナライズされます。下記の方法で、広告 ID を削除・リセットできます。
- 回答は、設定画面の「広告のプライバシー設定」からいつでも変更・取り消しできます（表示されるのは、上記の同意や選択が必要な地域だけです）。回答は端末内に保存され、広告の配信のために Google と広告事業者に伝えられます。アンインストールするか、本アプリのデータを消去すると、端末から消えます。
- **Android**: 端末の設定（「Google」→「広告」など。機種により異なります）で、広告 ID の削除・リセットができます。
- Google のマイ アド センター（Google が保有する情報の確認・削除）: <https://myadcenter.google.com/>
- **EEA・英国・スイスの利用者の方へ**: 広告 SDK による情報の収集については、運営者（KOKOAPPS、kokoapps@outlook.jp）と Google がそれぞれ管理者にあたります。法的根拠は、端末への情報の保存・読み取りとパーソナライズ広告については同意（GDPR 第 6 条 1 項 (a)）、広告の配信・効果測定・不正防止については、同意管理ツールで示す範囲での正当な利益（同 (f)）です。Google LLC（米国）への移転は、Google の規約に定める保護措置（EU-米国データ・プライバシー・フレームワーク、標準契約条項など）に基づきます。利用者には、アクセス、訂正、消去、処理の制限、異議、データポータビリティの権利があり、同意はいつでも撤回できます。お住まいの国のデータ保護監督機関に苦情を申し立てることもできます。

## 7. アプリ内課金

本アプリには、アプリ内課金（有料の機能・広告の非表示などの販売）はありません。決済の情報を扱うことはありません。

## 8. 第三者提供

第5条の広告配信と、利用者が自分で使った場合の第4条の「みんなで聴く」を除き、本アプリが利用者の情報を外部へ送信したり第三者に提供したりすることはありません。運営者は、第11条のお問い合わせで受け取るものを除き、利用者の情報を保有していません。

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

# Eazy Smartphone DJ Privacy Policy (English)

[All apps](../)

- Effective date: January 2, 2027
- Operator: KOKOAPPS
- Contact: kokoapps@outlook.jp
- Applies to: Android (Google Play)

## 1. Overview
This policy explains how user information is handled in Eazy Smartphone DJ ("the App"), a DJ app that automatically mixes the songs on your device. The App has no accounts, and the operator runs no servers. Songs are analyzed, mixed, recorded and exported entirely on your device. The songs you choose and the mixes you make are never sent to the operator.

The App exchanges information outside your device in two cases only:
- **Ads**: the App shows banner ads through Google AdMob (Google LLC), which receives some information as described in Section 5.
- **Listen together**: only when you use this feature, the App exchanges sound, song titles and similar information directly with devices on the same Wi-Fi or hotspot (Section 4).

The App has no in-app purchases. Apart from the ads SDK (Section 5), the App contains no analytics or crash-reporting services.

## 2. Information stored only on your device
- **Playlist** (the location of the files you chose, song title, artist, length, and your edits to the transitions): to play and mix your songs, and to continue where you left off.
- **Song analysis** (tempo (BPM), key, loudness, waveform and similar): to match tempo and loudness when mixing, and to draw the waveform.
- **Settings** (tempo matching, equalizer, time per song and so on): to run the App.
- **Temporary recording and export files**: to record and export. They are deleted when you save or discard the result; any that remain are deleted the next time the App starts.

Notes:
- The App reads only the songs you pick in the file picker and the songs in the folders you pick. It does not search your device for other songs or files. Permission to read the files and folders you picked continues after you restart the App. This permission may remain even after you remove a song from the playlist. It is withdrawn when you uninstall the App or clear the App's data in your device settings.
- Cover art embedded in your song files is loaded only for display and is not saved.
- The data is stored in the App's private storage on your device and is not sent to the operator. All of it is removed when you uninstall the App or clear the App's data in your device settings.
- Mixes you save from a recording or an export are stored in the place you choose. They remain after you uninstall the App, so please delete them yourself when you no longer need them.
- If you choose songs from, or save to, a cloud storage service (such as Google Drive), that service transfers and stores the files under its own terms.
- The data is excluded from Android's automatic cloud backup (Google Drive). On some devices, it may still be copied directly from one device to another when you use a feature that transfers data to a new device.

## 3. Device features and permissions
- **Internet access** (INTERNET): used to show ads and for Listen together (see Sections 4 and 5).
- **Connection status** (ACCESS_NETWORK_STATE, READ_BASIC_PHONE_STATE) **and advertising ID** (AD_ID): added for advertising and used to show and measure ads (see Section 5).
- **Background playback** (FOREGROUND_SERVICE, FOREGROUND_SERVICE_MEDIA_PLAYBACK, WAKE_LOCK): used to keep music playing or being shared while you use other apps or the screen is off. The ads SDK also uses WAKE_LOCK and FOREGROUND_SERVICE.
- **File picker**: used to choose songs and where to save your mixes. Only the files and folders you choose are handled.

**The App does not use the microphone.** "Record" saves the mix the App is playing directly to a file; it does not record the sound around you.

The App does not use location, camera, microphone, contacts or photo permissions, and it does not read your phone number or call information.

While music is playing or paused, the song title, artist and next song title appear in the notification, on the lock screen and in media controls, and may also appear on connected devices such as earphones or car systems. When you have joined someone else's session, the title and artist received from the sharing device and the name of that device are shown.

To display emoji correctly, the App may request an emoji font from Google Play services on your device. No information about your songs or mixes is included.

## 4. Information exchanged by "Listen together"
Listen together lets up to 10 devices on the same Wi-Fi or hotspot listen to the sound of one device. Unless you use it, none of the following takes place.
- **While the Listen together screen is open**: the App sends signals on the same network to look for devices that are sharing.
- **While you are sharing**: your device name (the name set in your device settings, up to 20 characters) and your IP address on the network are announced to devices on the same network so that they can find you.
- **While devices are joined**: the sharing device sends the mix being played, song titles, the artist, the next title, the transition and the playback state. Each joined device sends its device name and timing signals used to keep the sound in sync.

Please note:
- Devices communicate directly with each other. The information does not pass through servers of the operator or Google, and the operator does not receive it.
- **This communication is not encrypted, and no password is needed to join.** People on the same network can listen to the sound you share and see your device name and song titles. Use a Wi-Fi network or hotspot you trust, and avoid sharing on public Wi-Fi such as in cafés.
- If your device name contains your real name or similar, you can change it in your device settings (for example, under "About phone"; this varies by device) before you share or join.
- Sharing continues while you use other apps or the screen is off. It ends when you stop sharing or close the App.
- When you have joined, communication continues while you use other apps, while the screen is off and while paused. It ends when you tap "Leave", when the other device stops sharing, or when you close the App.
- Sound, titles and device names that are received are used only temporarily for playback and display, and are not saved on the device.

## 5. Information sent for advertising
Google LLC (Google AdMob: the Google Mobile Ads SDK and the User Messaging Platform SDK) may collect: the Android advertising ID, the app set ID, an identifier that Google uses only within the operator's apps when the advertising ID is unavailable (publisher first-party ID), identifiers related to accounts signed in on the device (if applicable), IP address (may be used to estimate approximate location), device information (model, OS, language), app information, interactions such as app launches and taps, ad impressions and clicks, diagnostics such as crash data, app launch time and energy usage, and your ad consent status — for ad delivery, ad personalization, measurement, analytics, fraud prevention, service improvement and serving ads according to your consent (for the app set ID, see below).
- To check whether your consent is needed, the consent tool sends Google information such as app information, device model, OS, language and any saved consent status each time the App starts. On first launch, the ads SDK starts after this check (and after you answer the consent screen, if one is shown). On later launches it may start based on the saved result, without waiting for the check to finish.
- The only ads in the App are banner ads at the top of the main screen. There are no full-screen ads and no ads that reward you for watching a video. Ads are never added to the sound you play, record or export.
- The App does not pass your playlist, song titles, sound, mixes or the information exchanged by Listen together to the ads SDK.
- The app set ID is for purposes such as analytics and fraud prevention. In line with Google Play policy, it is not used for ad personalization or ad measurement, and it is not linked to the advertising ID, other identifiers or personal data for advertising purposes.
- When ads are served and measured, third-party ad companies that work with Google (such as ad servers and measurement providers) may receive information such as your IP address and identifiers. In the EEA, the UK and Switzerland, you can see these companies on the consent screen. List of ad companies (AdMob Help): <https://support.google.com/admob/answer/9012903?hl=en>
- Ad content is limited to the rating "G" (suitable for general audiences).
- The information is sent to Google over encrypted connections (TLS).
- Google handles the information under the Google Privacy Policy and the terms between the operator and Google (such as the Google Ads Data Protection Terms). Through these terms the operator has confirmed that Google protects the information at least as well as this policy does.
- The operator does not receive or store the information the ads SDK sends. Google keeps it as described in "How Google retains data we collect" (<https://policies.google.com/technologies/retention>).
- Google Privacy Policy: <https://policies.google.com/privacy>
- How Google uses information from sites or apps that use its services: <https://policies.google.com/technologies/partner-sites>
- Google Business Data Responsibility: <https://business.safety.google/privacy/>

This section also serves as the public notice required by the external transmission rules of Japan's Telecommunications Business Act.

## 6. Personalized ads and consent
- **EEA, UK and Switzerland**: a Google-certified consent tool (UMP) asks for your consent, for example on first launch. Ads are personalized only with your consent. If you do not consent, ads may still be shown, but they are non-personalized or limited according to your choices.
- **Some US states**: if the operator has configured AdMob's US state privacy settings and your state requires a choice, "Ad privacy settings" appears in Settings, where you can opt out of the "sale" or "sharing" of personal information.
- **Other regions**: ads are personalized by default. You can delete or reset your advertising ID as described below.
- You can change or withdraw your choices anytime under "Ad privacy settings" in Settings (shown only in the regions above that require consent or a choice). Your choices are saved on your device and passed to Google and ad companies for ad delivery. They are removed from your device when you uninstall the App or clear its data.
- **Android**: you can delete or reset your advertising ID in device settings (e.g., Google > Ads; this varies by device).
- Google My Ad Center (review or delete information Google holds): <https://myadcenter.google.com/>
- **Users in the EEA, the UK and Switzerland**: for the collection by the ads SDK, the operator (KOKOAPPS, kokoapps@outlook.jp) and Google are each controllers. Legal bases: consent (Art. 6(1)(a) GDPR) for storing and reading information on your device and for personalized ads; legitimate interests (Art. 6(1)(f) GDPR) for serving ads, measurement and fraud prevention, to the extent shown in the consent tool. Transfers to Google LLC (United States) rely on the safeguards in Google's terms (the EU-U.S. Data Privacy Framework, standard contractual clauses, etc.). You have the rights of access, rectification, erasure, restriction, objection and data portability, and you can withdraw your consent at any time. You can also lodge a complaint with your data protection authority.

## 7. In-app purchases
The App has no in-app purchases (it sells no paid features and no removal of ads) and handles no payment information.

## 8. Sharing with third parties
Apart from the advertising described in Section 5 and, when you choose to use it, Listen together described in Section 4, the App does not send your information outside the device or share it with third parties. Except for your inquiries in Section 11, the operator holds no information about you.

## 9. Children
The App is intended for users aged 13 and over and is not directed at children under 13.

## 10. Your rights
Except for your inquiries in Section 11, the operator holds no information about you. You can erase on-device data by uninstalling the App or by clearing the App's data in your device settings. Advertising data can be managed as described in Section 6 or via Google.

## 11. Contacting us
If you contact us (kokoapps@outlook.jp), your email address and message are used only to reply and to fix problems, and are deleted when no longer needed.

## 12. Changes
We will update this page when this policy changes and announce significant changes in the App or on the store listing.
