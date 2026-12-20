# shorne — Corne Cherry 3×6

左右各21キー、計42キーのCherry MX用ホットスワップ基板です。左右を捨て基板でつないだ状態で、KiCad 10.0の設計を保管しています。

**製造前の検証は未完了です。** [ティアドロップ減少の問題 #26](https://github.com/shono1103/shorne/issues/26) は未解決です。Gerber、ドリル、BOM、CPLはこの設計向けに更新しておらず、本リポジトリには収録していません。旧設計の製造データは発注に使わないでください。

## 現在の状態（2026年12月20日）

BLEモジュール化の途中です。本体の基板は、BLEモジュール（U100・U101）、USB-Cソケット（J100・J101）、スライドスイッチ（SW100・SW101）、電池ホルダ（BT100・BT101）を仮配置しただけで、配線はありません。回路図は旧マイコンのままで、基板と同期していません。製造には使えません。

未確定の設計は `pcb/tmp/` に置いています。

| 内容 | 場所 |
|---|---|
| キースイッチとモジュールの配線の試行（基板の途中経過） | [pcb/tmp/switch](pcb/tmp/switch/) |
| 電源回路の検討（独立した回路図と基板） | [pcb/tmp/power](pcb/tmp/power/) |

以下の「出典と変更内容」「保存済みの検査記録」「製造前に確認すること」は、BLEモジュール化を始める前の2026年12月18日時点の基板についての記録です。

## 設計を開く

[corne-cherry.kicad_pro](pcb/corne-cherry.kicad_pro) をKiCadで開きます。

| 内容 | ファイル |
|---|---|
| 左右一体の基板 | [corne-cherry.kicad_pcb](pcb/corne-cherry.kicad_pcb) |
| 回路図 | [親シート](pcb/corne-cherry.kicad_sch)・[左](pcb/left.kicad_sch)・[右](pcb/right.kicad_sch) |
| ライブラリ | [fp-lib-table](pcb/fp-lib-table)・[kbd](pcb/common/kbd/) |
| 3×6プレートの参考データ | [Cherry MX用トップ](plates/3x6/pcb/plate-top-cherrymx.kicad_pcb)・[底板](plates/3x6/pcb/plate-bottom.kicad_pcb)・[プレートとフォームのSVG](plates/3x6/svg/) |

プレートは上流の通常版をそのまま収録しています。取付穴の位置は照合済みですが、全キー開口、外周、ケースとの干渉や実物の組み付けを含む適合性は未検証です。

## 出典と変更内容

原設計はfoostanによる [Corne Keyboard](https://github.com/foostan/crkbd) です。基準は [`1747b2623b018a7b5acc6d1f7e316debad96a727`](https://github.com/foostan/crkbd/tree/1747b2623b018a7b5acc6d1f7e316debad96a727) の `pcbs/corne-cherry/hotswap` です。

- Cherry専用の左右回路図を親シートと同じディレクトリに分離しました。
- 拡張スイッチ兼エンコーダー4個と専用配線を撤去し、OLED端子と共有するRE1A・REBの接続を維持しました。
- LED46個と基板開口、左右のLED専用ジャンパー・ダイオード、専用配線と不要なビアを撤去しました。通常キーのF.FabにはLED位置の矩形が残っています。
- 3×5用のスリット10本と直径5 mmの丸穴4個を撤去しました。3×6用と共通の取付穴、外周、捨て基板、接続タブ8個と小穴56個、禁止領域を保持しました。

通常42キーの位置・向き、KEY信号の84端子、配線528本、ビア30個は元設計と一致しています。電源・GND、USB、OLED、TRRS、BOOT・RESETを残し、旧rLED10付近の共有GNDRビアと分岐配線も保持しました。実機での動作は未確認です。

## 保存済みの検査記録

2026年12月18日の作業中に保存したレポートです。保管時には検査を再実行していません。

| 検査と工程 | 結果 | 主な残件 |
|---|---|---|
| [ERC](docs/reports/ERCled-removal-erc.rpt) 16:44:13、LED撤去後 | エラー1件・警告162件 | 右GNDRの電源入力 `#PWR058` が未駆動。ライブラリ、RE1A/SDA・REB/SCLの複数ネット名、GPIO21と電源出力の接続に警告 |
| [DRC](docs/reports/DRC3x5-removal.rpt) 17:45:20、3×5加工撤去後 | 69件（エラー4・警告65）、未配線0件 | J1・rJ1・J2・rJ2の部品タイプ不一致4件、ライブラリ関連64件、B.Fabの裏面文字1件 |
| [回路図との等価性](docs/reports/DRC3x5-removal.rpt) | 139件 | フィールド差異124件、属性差異12件、G***の重複1件と余分なフットプリント2件 |

3×5加工の撤去前後で回路図3ファイルは同一です。DRCレポートも作成日時以外は一致し、最新のDRC・等価性の指摘はすべて元設計のレポートにもありました。PCBの最終保存は17:45:25で、上記DRCの5秒後です。保存後のファイルに対する再検査は未実施です。

### 製造前に確認すること

[#26](https://github.com/shono1103/shorne/issues/26) で追跡中のティアドロップは元設計の921個から60個に減少しました。撤去した回路の分も含みますが、残した通常キー信号でも101個から27個に減っています。直近の3×5加工撤去前後は60個で変化していません。保存・同期のどの段階で減るか、銅箔形状や製造品質にどう影響するかは未確定です。

製造前には、キー・USB・電源・GNDの銅箔形状と導通、クリアランスを確認し、残件を精査して確定設計でERC・DRC・等価性検査を再実施する必要があります。外形、穴、捨て基板、プレートとの適合は、新たに生成した加工データでも確認してください。

## ライブラリと3Dモデルの制約

保存時の参照設定を維持しています。別環境でのライブラリ解決と3D表示の再現は未確認です。

- 基板と回路図は `kbd` と `kbd_local` の両名を使用します。プロジェクトの `fp-lib-table` は両名を同梱の `pcb/common/kbd/kicad-footprints/kbd.pretty` に相対パスで割り当てています。プロジェクト用の `sym-lib-table` はありません。同梱の [kbd.pretty](pcb/common/kbd/kicad-footprints/kbd.pretty/) と [kbd.kicad_sym](pcb/common/kbd/kicad-symbols/kbd.kicad_sym) を使用する際は、両名の登録とKiCad標準ライブラリの設定を確認してください。
- 独自モデルは `KBD_DIR` と `KICAD_KBD_DIR`、標準モデルは `KICAD7_3DMODEL_DIR` と `KICAD10_3DMODEL_DIR` に依存します。独自モデルの基準ディレクトリは [pcb/common/kbd](pcb/common/kbd/) です。
- ソケット42個のうち40個は上流作成者の環境の絶対パスを参照しています。`kailh_hotswap_socket.step` は[同梱モデル](pcb/common/kbd/kicad-packages3D/kbd.3dshapes/)にありますが、自動で参照先は切り替わりません。
- TRRSが参照する `PJ-399B-6A.step` は同梱されていません。`PJ-398A-5A.step` との互換性は未確認です。

## ライセンス

上流の [CC BY 4.0](LICENSE_CC) と [MIT License（© 2023 foostan）](LICENSE_MIT) を収録しています。共通ライブラリには [kbdのMIT License（© 2020 foostan）](pcb/common/kbd/LICENSE) が付属します。
