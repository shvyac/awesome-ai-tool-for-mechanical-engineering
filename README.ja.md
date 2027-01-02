# 機械工学のためのAwesome AIツール

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

**機械設計ワークフロー向けのAIコパイロットとプラットフォーム** — 商用CADアシスタント、ジェネレーティブデザイン、CAEサロゲート、DFMレビュー、V&Vまで。エージェント呼び出し可能なOSSだけに限定しません。

**対象範囲:** 機械エンジニア向けに、**CAD → CAE → レビュー → V&V** にわたる商用＋オープンツール。

バッジは GitHub の統計(⭐ スター数・最新リリース日 YYYY/MM/DD・最終コミット)を示し、[shvyac/b](https://github.com/shvyac/b) が毎日更新します。

[English](README.md)

## まずはここから

| やりたいこと | 向かう先 |
| --- | --- |
| CADでモデリングを速くしたい | [CADコパイロット & Text-to-CAD](#cadコパイロット--text-to-cad) |
| 形状探索・軽量化 | [ジェネレーティブデザイン & トポロジー最適化](#ジェネレーティブデザイン--トポロジー最適化) |
| What-if物理を速く回したい | [シミュレーション、CAE & サロゲートAI](#シミュレーションcae--サロゲートai) |
| 自前でPhysics-MLを学習したい | [Physics-ML、PINNs & オープンフレームワーク](#physics-mlpinns--オープンフレームワーク) |
| 部品・ナレッジを再利用したい | [CAD検索、PDM & ナレッジ](#cad検索pdm--ナレッジ) |
| 図面・DFMをチェックしたい | [DFM、GD&T & デザインレビュー](#dfmgdt--デザインレビュー) |
| 試験とシミュレーションを追跡したい | [V&V（検証・妥当性確認）](#vv検証妥当性確認) |
| エージェント / MCPコネクタ | [MCP & エージェントツール](#mcp--エージェントツール) |

## 目次

- [CADコパイロット & Text-to-CAD](#cadコパイロット--text-to-cad)
- [ジェネレーティブデザイン & トポロジー最適化](#ジェネレーティブデザイン--トポロジー最適化)
- [シミュレーション、CAE & サロゲートAI](#シミュレーションcae--サロゲートai)
- [Physics-ML、PINNs & オープンフレームワーク](#physics-mlpinns--オープンフレームワーク)
- [CAD検索、PDM & ナレッジ](#cad検索pdm--ナレッジ)
- [DFM、GD&T & デザインレビュー](#dfmgdt--デザインレビュー)
- [V&V（検証・妥当性確認）](#vv検証妥当性確認)
- [MCP & エージェントツール](#mcp--エージェントツール)
- [関連Awesomeリスト](#関連awesomeリスト)
- [自動車V&V（深掘り）](#自動車vv深掘り)
- [コントリビューション](#コントリビューション)
- [ライセンス](#ライセンス)
- [shvyac の awesome リスト](#shvyac-の-awesome-リスト)

---

## CADコパイロット & Text-to-CAD

MCAD内（または隣接）でモデリングを加速する自然言語アシスタントとText-to-CAD。

- [SOLIDWORKS AI Virtual Companions (AURA, LEO & MARIE)](https://www.solidworks.com/product/solidworks-design/ai-virtual-companions) — アプリ内コンパニオン。AURAは社内/Webナレッジ、LEOは会話型の設計支援、MARIEは材料選定支援。Tags: `Commercial`
- [Creo AI Assistant](https://support.ptc.com/help/creo/creo_ai/usascii/ai_assistant/overview.html) — Creo内のエージェント。Creo Advise（無料、ドキュメント参照・モデル文脈Q&A）とCreo Assist（CAD作業支援、Advanced AIライセンス）。Tags: `Commercial`
- [Autodesk Assistant in Inventor](https://www.autodesk.com/blogs/design-and-manufacturing/meet-autodesk-assistant-in-inventor-2027/) — Inventor向け自然言語ヘルプ、モデル照会、タスク自動化（Inventor 2027以降）。Tags: `Commercial`
- [MecAgent](https://mecagent.com/) — SOLIDWORKS & Inventor向けコパイロットと、SOLIDWORKS内で動くV2エージェント。Text/Image-to-CAD、図面からのCAD化、アセンブリ、BOM、マクロ、図面作成（Onshape版も予定）。Tags: `Commercial`
- [Zoo Design Studio](https://zoo.dev/) — Zookeeperエージェントによる会話型Text-to-CADを備えたAIネイティブCAD（編集可能なB-rep / KCL）。Tags: `Commercial`
- [Leo AI](https://www.getleo.ai/) — 仕様/スケッチからのアセンブリ生成と、ボルト内の形状ベース部品検索。Tags: `Commercial`
- [Adam](https://adam.new/) — ハードウェアチーム向けAI CADコパイロット（YC）。SlackやメールでOnshape、Fusion、SOLIDWORKSの作業を依頼すると、ブランチ上のモデル編集、BOM、図面、サプライヤー見積を返す。Tags: `Commercial`
- [Backflip AI](https://www.backflip.ai/) — スキャンからCADへのコパイロット。基盤モデルが3Dスキャン、STLなどのメッシュをフィーチャーツリー付きの編集可能なパラメトリックCADに変換し、テキスト/写真による部品検索も備える。Autodesk FusionアドインとSTEP出力のWebアプリ（2026年8月リリース）。Tags: `Commercial`
- [CAD2Drawing](https://cad2drawing.com/) — ブラウザアプリ。STEPモデルから寸法入りの2D図面（投影図、断面図、穴の引出し指示、ISOまたはASME、PDF/DXF/SVG）を作成し、2D図面や写真から3Dモデル（STEP、STL）を作成して各投影図と記載寸法を照合、テキストからのCAD生成にも対応。結果はエンジニアが確認する下書き。Tags: `Commercial`
- [LexiCAD](https://lexicad.com/) ![](https://shvyac.github.io/b/new.svg) — Text-to-CADエージェント。確認の質問をしたうえでパラメトリックな部品/アセンブリ（2D図面も）を生成し、STEP、STL、3MF、DXFで出力（2026年11月公開）。Tags: `Commercial`
- [HappyCAD](https://www.happycad.ai/) ![](https://shvyac.github.io/b/new.svg) — 2D図面出力に対応したText-to-CADエージェント。公開時点では招待制（2026年11月）。Tags: `Commercial`
- [CATIA / 3DEXPERIENCE](https://www.3ds.com/products/catia) — ジオメトリ支援とプラットフォーム知識ワークフロー向けDassault AI。Tags: `Commercial`
- [Siemens NX AI](https://www.siemens.com/en-us/products/designcenter/cad-software/ai/) — NXのコマンド予測、性能予測、ジェネレーティブ/トポロジー（現在はSiemens Designcenterの一部）。Tags: `Commercial`

## ジェネレーティブデザイン & トポロジー最適化

荷重・材料・製法制約に基づく形状生成と軽量化。

- [Autodesk Fusion Generative Design](https://www.autodesk.com/products/fusion-360/) — Autodesk Fusion（旧Fusion 360）内の多目的ジェネレーティブデザイン（製造制約付き代替案）。Tags: `Commercial`
- [PTC Creo Generative Design](https://www.ptc.com/en/technologies/cad/generative-design) — Creo GTO / GDXによる制約駆動のコンセプト探索。Tags: `Commercial`
- [nTop](https://www.ntop.com/) — ラティス、トポロジーソリッド、共形流路、AM向け形状のフィールド駆動/陰関数設計。Tags: `Commercial`
- [Simcenter Inspire](https://www.siemens.com/en-us/products/simcenter/mechanical-simulation/inspire/) — 設計者向けトポロジー最適化と構造コンセプト検討（旧Altair Inspire、現在はSimcenterファミリー）。Tags: `Commercial`
- [Ansys GeomAI](https://ansys.synopsys.com/products/ai/geomai) — 参照形状から学習してコンセプト探索。SimAI/ソルバーと連携（AnsysはSynopsys傘下）。Tags: `Commercial`
- ネイティブCADトポロジー機能 — Fusion、Creo、SOLIDWORKS Simulation、NX Topology Optimizationなどの組み込み軽量化。Tags: `Commercial`

## シミュレーション、CAE & サロゲートAI

セットアップ高速化、リアルタイムWhat-if、過去CAEデータからの場予測。

- [AgentFEM](https://haoming-luo.github.io/agentfem/) — ローカルのFEniCSx実行環境で、AIエージェントによる編集可能なPythonモデルの作成、計算前の設定確認、有限要素計算、結果の確認を支援（[GitHub](https://github.com/haoming-luo/agentfem)）。Tags: `OSS`
- [Ansys SimAI](https://www.ansys.com/products/ai/simai) — 既存シミュレーション結果で学習し、新設計の3D場を予測。SimAI Pro / SimAI Premiumの2プラン。Tags: `Commercial`
- [Ansys Discovery](https://ansys.synopsys.com/products/3d-design/ansys-discovery) — GPU上のリアルタイム構造/熱/流体探索。本格ソルバーへの引き継ぎも（AnsysはSynopsys傘下）。Tags: `Commercial`
- [Simcenter PhysicsAI](https://www.siemens.com/en-us/products/simcenter/engineering-data-science-ai/physicsai/) — CAEデータ上の幾何深層学習による高速物理予測。Tags: `Commercial`
- [Neural Concept](https://www.neuralconcept.com/) — 形状ベースAIによるリアルタイムマルチフィジックス予測と設計空間探索。AI Design Copilot（CES 2026）はテキストから設計バリエーションを生成し、自社ソルバーの結果で最適化ループを回す。Tags: `Commercial`
- [PhysicsX](https://www.physicsx.ai/) — シミュレーション、Physics AI、データを統合したAIネイティブなエンジニアリング基盤。設計・製造・運用をカバー。Tags: `Commercial`
- [Luminary](https://luminary.ai/) — 「Large Physics Models」を学習・展開するPhysics AIプラットフォーム（旧Luminary Cloud）。流れ・構造・熱を1秒未満で予測。Tags: `Commercial`
- [Synera](https://www.synera.io/) — エージェント型エンジニアリング基盤。既存のCAD/CAEツールをまたいで設計→解析→反復のワークフローをAIエージェントで自動化（2026年にNVIDIAとシミュレーションエージェントを開発）。Tags: `Commercial`
- [Xccelerate AI Pearl AI](https://xccelerate.ai/) ![](https://shvyac.github.io/b/new.svg) — 自社のソルバー結果（LS-DYNAなど）から非線形の衝突・プレス成形・落下・衝撃の結果を学習し、新設計の全体場を予測する物理強化AI。2026年12月にステルス解除、製品は一般提供前。Tags: `Commercial`
- [SimScale](https://www.simscale.com/) — AI支援セットアップ付きクラウドFEA/CFD/熱解析。Tags: `Commercial`

## Physics-ML、PINNs & オープンフレームワーク

学習ループを自前で回すときのオープンなPINNs / ニューラル演算子 / ハイブリッドPhysics-ML。

- [NVIDIA PhysicsNeMo](https://developer.nvidia.com/physicsnemo) ![](https://shvyac.github.io/b/NVIDIA/physicsnemo.svg) — PINNs、ニューラル演算子、GNN、ハイブリッドPhysics-ML向けPyTorchフレームワーク（[GitHub](https://github.com/NVIDIA/physicsnemo)）。Tags: `OSS`
- [DeepXDE](https://deepxde.readthedocs.io/) ![](https://shvyac.github.io/b/lululxvi/deepxde.svg) — PINNs / PDE向け深層学習の定番ライブラリ。教育・研究の入口に適する（[GitHub](https://github.com/lululxvi/deepxde)）。Tags: `OSS`

## CAD検索、PDM & ナレッジ

新規形状を作る前に、検証済み部品と社内知を再利用。

- [SOLIDWORKS AURA](https://www.solidworks.com/product/solidworks-design/ai-virtual-companions) — 設計環境内で社内ナレッジ、3DSwym、ドキュメントへ接続。Tags: `Commercial`
- 形状ベースの類似部品検索は [Leo AI](#cadコパイロット--text-to-cad) も参照。

## DFM、GD&T & デザインレビュー

図面/モデルレビュー、変更検出、製造性チェックの自動化。

- [bananaz](https://www.bananaz.ai/) — CAD/図面差分、DFM、GD&T/公差レビュー、赤入れ向けAIエージェント。Tags: `Commercial`
- [CoLab AutoReview](https://www.colabsoftware.com/product/autoreview) — モデルと図面のAIレビュー（GD&T、完全性、規格、DFM）と追跡可能なマークアップ。初期顧客へ順次提供中（ウェイトリスト）。Tags: `Commercial`

## V&V（検証・妥当性確認）

物理試作を減らし、シミュレーション根拠を追跡可能にするMLとSPDM。

- [Monolith](https://www.monolithai.com/) — 仮想テスト向けML。過去の試験/シミュレーションから結果を予測し試作ループを縮小（現在はCoreWeave傘下）。Tags: `Commercial`
- [Ansys Minerva](https://ansys.synopsys.com/products/connect/ansys-minerva) — 追跡・監査可能なシミュレーションV&V向けSPDM（Arasベース）。Tags: `Commercial`
- [Siemens Simcenter Testlab](https://www.siemens.com/en-us/products/simcenter/physical-testing/testlab/) — 物理試験/NVH解析と試験↔シミュレーション相関。Tags: `Commercial`
- [COMSOL Model Manager](https://www.comsol.com/comsol-multiphysics/model-manager) — V&Vライフサイクル全体でマルチフィジックスモデルを版管理・検証。Tags: `Commercial`

## MCP & エージェントツール

CAD/CAEアプリと対話するエージェント向けの短いポインタ。本リストは**機械設計ワークフロー優先**（商用含む）。OSSのエージェント呼び出し可能性ランキングは [awesome-ai-cae](https://github.com/kimimgo/awesome-ai-cae) を参照。

- [Awesome-Physical-Engineering-AI](https://github.com/010zx00x1/Awesome-Physical-Engineering-AI) ![](https://shvyac.github.io/b/010zx00x1/Awesome-Physical-Engineering-AI.svg) — CAD/デザイン向けMCPコネクタ等のキュレーション（Fusion MCP、Blender Lab MCP、SketchUpなど）。Tags: `OSS`
- [awesome-ai-cae](https://github.com/kimimgo/awesome-ai-cae) ![](https://shvyac.github.io/b/kimimgo/awesome-ai-cae.svg) — エージェント呼び出し可能なOSS CAE/CADスタック（MCP / Python / CLI）とレディネス評価。Tags: `OSS`
- [Autodesk Fusion MCP](https://www.autodesk.com/products/fusion-360/blog/introducing-the-fusion-mcp-opening-fusion-to-ai-powered-workflows/) — AIクライアントからFusion内で設計の作成・編集を行う公式MCPサーバー（デスクトップ）と、プロジェクトデータを扱うFusion Data MCP Server。Tags: `Commercial`
- [Onshape FeatureScript MCP Server](https://www.onshape.com/en/features/onshape-labs) — Onshape Labs（PTC）のアーリーアクセス。AIクライアントがFeatureScriptを記述・実行・修正し、再利用可能なパラメトリックなカスタムフィーチャーを作成。Tags: `Commercial`
- [text-to-cad](https://github.com/earthtojake/text-to-cad) ![](https://shvyac.github.io/b/earthtojake/text-to-cad.svg) — AIコーディングエージェントにCAD機能（STEP/STL出力）を与えるオープンソースのツールキット。2026年10月にGitHubでトレンド入り。Tags: `OSS`
- [FreeCAD MCP](https://github.com/neka-nat/freecad-mcp) ![](https://shvyac.github.io/b/neka-nat/freecad-mcp.svg) — ClaudeなどのAIクライアントからFreeCADモデルを作成・編集できるMCPサーバー（部品ライブラリ、スクリーンショット、Python実行）。Tags: `OSS`
- [build123d-mcp](https://github.com/pzfreo/build123d-mcp) ![](https://shvyac.github.io/b/pzfreo/build123d-mcp.svg) — PythonのCADライブラリbuild123dをラップしたMCPサーバー。エージェントが3Dモデルを対話的に作成・確認・エクスポートできる。Tags: `OSS`
- [solidworks-automation-skill](https://github.com/wzyn20051216/solidworks-automation-skill) ![](https://shvyac.github.io/b/wzyn20051216/solidworks-automation-skill.svg) — エージェント駆動のデスクトップCAD自動化向けAIスキル + MCPツールキット（SOLIDWORKS、AutoCAD）。COM API経由で部品、アセンブリ、図面、DXFチェックを実行。 Tags: `OSS`
- [SolidworksMCP-TS](https://github.com/vespo92/SolidworksMCP-TS) ![](https://shvyac.github.io/b/vespo92/SolidworksMCP-TS.svg) — SOLIDWORKS向けTypeScript製MCPサーバー。AIクライアントからCOM API経由でフィーチャー、マクロ、図面を作成。 Tags: `OSS`
- [onshape-mcp](https://github.com/hedless/onshape-mcp) ![](https://shvyac.github.io/b/hedless/onshape-mcp.svg) — Onshape向けMCPサーバー。AIクライアントからPart Studioのフィーチャー、変数、シェーディングビューのスクリーンショットを操作。 Tags: `OSS`
- [fusion360-mcp-server](https://github.com/faust-machines/fusion360-mcp-server) ![](https://shvyac.github.io/b/faust-machines/fusion360-mcp-server.svg) — AIクライアントをAutodesk Fusionのアドイン経由でCADセッションに接続するMCPサーバー。 Tags: `OSS`
- [CADground](https://github.com/flatlogic/cadground) ![](https://shvyac.github.io/b/flatlogic/cadground.svg) — AIエージェントがスキャンを確認・計測し、編集可能なCAD形状を再構築してSTEPにエクスポートするためのMCPサーバーとローカル3Dワークスペース。Tags: `OSS`
- [cad-cae-copilot](https://github.com/armpro24-blip/cad-cae-copilot) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/armpro24-blip/cad-cae-copilot.svg) — プロンプトからパラメトリック部品を設計（build123d / OpenCASCADE）し、アセンブリの干渉確認、図面生成、CalculiXによるFEAを行うローカルMCPサーバー（STEP、DXF、FreeCAD対応）。Tags: `OSS`
- [mesh2cad](https://github.com/emirmrkaljevic/mesh2cad) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/emirmrkaljevic/mesh2cad.svg) — STL/OBJ/PLYメッシュを、プリミティブのフィッティングにより編集可能なCAD（STEP、パラメトリックなCadQuery / OpenSCAD / FreeCAD）へ変換するCLI + MCPサーバー。Tags: `OSS`
- [form-studio](https://github.com/kaizensx/form-studio) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/kaizensx/form-studio.svg) — オープンソースのAI CADスタジオ（デスクトップアプリ + MCPサーバー）。エージェントがOpenCASCADE上のbuild123dで編集可能なパラメトリックCADを作り、ソリッドで検証してSTEPで出力。Tags: `OSS`
- [Arc](https://github.com/Archee-Studio/arc) ![](https://shvyac.github.io/b/Archee-Studio/arc.svg) — 機械部品を記述するテキスト言語。CLI と内蔵 MCP サーバー付き。エージェントが部品を書き、コンパイラが単位・はめあい・ルールを検査して図面と STEP を出力する（初期段階）。Tags: `OSS`

## 関連Awesomeリスト

- [awesome-ai-cae](https://github.com/kimimgo/awesome-ai-cae) ![](https://shvyac.github.io/b/kimimgo/awesome-ai-cae.svg) — AI呼び出し可能なCAE/CADツールとエージェントレディネス。Tags: `OSS`
- [awesome-cad-agent](https://github.com/mlightcad/awesome-cad-agent) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/mlightcad/awesome-cad-agent.svg) — CAD向けのオープンソースMCPサーバー、AIエージェント、エージェントスキル、ハーネスプラグインのリスト。Tags: `OSS`
- [awesome-cad-cam-cae](https://github.com/shvyac/awesome-cad-cam-cae) ![](https://shvyac.github.io/b/shvyac/awesome-cad-cam-cae.svg) — CAD/CAEアプリ、カーネル、FEA/CFD、トポロジー最適化。Tags: `OSS`
- [awesome-open-source-solvers](https://github.com/shvyac/awesome-open-source-solvers) ![](https://shvyac.github.io/b/shvyac/awesome-open-source-solvers.svg) — オープンなFEM/CFD/MBD/粒子ソルバーと科学計算スタック。Tags: `OSS`
- [Awesome-Physical-Engineering-AI](https://github.com/010zx00x1/Awesome-Physical-Engineering-AI) ![](https://shvyac.github.io/b/010zx00x1/Awesome-Physical-Engineering-AI.svg) — ハードウェアエンジニアリング向けAI（CAD、シミュレーション、製造）。Tags: `OSS`
- [awesome-mechanical-engineering](https://github.com/brandonhimpfen/awesome-mechanical-engineering) ![](https://shvyac.github.io/b/brandonhimpfen/awesome-mechanical-engineering.svg) — より広い機械工学ツール、プラットフォーム、学習リソース。Tags: `OSS`

## 自動車V&V（深掘り）

車両HIL / ECU V&V向けの短い任意セクション。自動車の制御・試験でなければスキップして問題ありません。

### HIL & テストツール

- [dSPACE SCALEXIO / ASM](https://www.dspace.com/) — HILシステムと車両/ECUシミュレーションモデル。Tags: `Commercial`
- [Vector CANoe](https://www.vector.com/en/product/canoe/) — ECU・ネットワークの開発、テスト、解析（SIL & HIL）。Tags: `Commercial`
- [NI VeriStand](https://www.ni.com/en-us/shop/product/veristand.html) — リアルタイムHIL、モデル検証、迅速な制御プロトタイピング（NIは現在Emerson傘下）。Tags: `Commercial`
- [MathWorks Simulink Test](https://www.mathworks.com/products/simulink-test.html) — 要求トレーサビリティとモデル検証の自動化。Tags: `Commercial`
- [ETAS LABCAR](https://www.etas.com/ww/en/products-services/) — 実運用条件に近いECU妥当性確認向けHIL。Tags: `Commercial`
- [ASAM ODS](https://www.asam.net/standards/detail/ods/) — 計測・シミュレーション・妥当性確認データの交換標準。Tags: `Commercial`

ODSエコシステムへのポインタ（網羅カタログではありません）: [Peak ODS Server](https://www.peak-solution.com/)、[openMDM](https://openmdm.org/)、[AVL CONCERTO](https://www.avl.com/)。

### オープンソースMBSE / シナリオ（少数）

- [Eclipse Capella](https://github.com/eclipse-capella/capella) ![](https://shvyac.github.io/b/eclipse-capella/capella.svg) — システムレベル間のアーキテクチャ分解向けArcadia MBSE。Tags: `OSS`
- [CARLA](https://github.com/carla-simulator/carla) ![](https://shvyac.github.io/b/carla-simulator/carla.svg) + [esmini / OpenSCENARIO](https://github.com/esmini/esmini) ![](https://shvyac.github.io/b/esmini/esmini.svg) — シナリオレベルV&V向けオープン運転シミュレータとシナリオ標準。Tags: `OSS`
- [openMDM](https://openmdm.org/) — ASAM ODSベースの試験データ管理向けEclipseコンポーネント（Eclipseワーキンググループは活動終了）。Tags: `OSS`

## コントリビューション

コントリビューション歓迎です。ツール追加、リンク修正、カテゴリ提案はPRを開いてください。

**公式/ドキュメントの耐久性のあるURL**、一文の短い説明、実出荷ツールを優先。各エントリに `Commercial` または `OSS` を付けてください。ENとJAのREADMEは同期を保ってください。

## ライセンス

[LICENSE](LICENSE) を参照してください。

## shvyac の awesome リスト

[shvyac](https://github.com/shvyac) が管理しているキュレーションリストの一覧:

- [awesome-ai-dev-tools](https://github.com/shvyac/awesome-ai-dev-tools) ![](https://shvyac.github.io/b/_/awesome-ai-dev-tools.svg)
- [awesome-ai-image-video-music](https://github.com/shvyac/awesome-ai-image-video-music) ![](https://shvyac.github.io/b/_/awesome-ai-image-video-music.svg)
- [awesome-AI-Powered-Executive-Dashboards](https://github.com/shvyac/awesome-AI-Powered-Executive-Dashboards) ![](https://shvyac.github.io/b/_/awesome-AI-Powered-Executive-Dashboards.svg)
- [awesome-ai-tool-for-mechanical-engineering](https://github.com/shvyac/awesome-ai-tool-for-mechanical-engineering) ![](https://shvyac.github.io/b/_/awesome-ai-tool-for-mechanical-engineering.svg)
- [awesome-audio-softwares](https://github.com/shvyac/awesome-audio-softwares) ![](https://shvyac.github.io/b/_/awesome-audio-softwares.svg)
- [awesome-automotive-cae](https://github.com/shvyac/awesome-automotive-cae) ![](https://shvyac.github.io/b/_/awesome-automotive-cae.svg)
- [awesome-automotive-todo-mcp](https://github.com/shvyac/awesome-automotive-todo-mcp) ![](https://shvyac.github.io/b/_/awesome-automotive-todo-mcp.svg)
- [awesome-azure-ai-dynamics365-security](https://github.com/shvyac/awesome-azure-ai-dynamics365-security) ![](https://shvyac.github.io/b/_/awesome-azure-ai-dynamics365-security.svg)
- [awesome-ballroom-dance](https://github.com/shvyac/awesome-ballroom-dance) ![](https://shvyac.github.io/b/_/awesome-ballroom-dance.svg)
- [awesome-cad-cam-cae](https://github.com/shvyac/awesome-cad-cam-cae) ![](https://shvyac.github.io/b/_/awesome-cad-cam-cae.svg)
- [awesome-cms-ai](https://github.com/shvyac/awesome-cms-ai) ![](https://shvyac.github.io/b/_/awesome-cms-ai.svg)
- [awesome-compute-cluster-ai](https://github.com/shvyac/awesome-compute-cluster-ai) ![](https://shvyac.github.io/b/_/awesome-compute-cluster-ai.svg)
- [awesome-dashboards-visualization](https://github.com/shvyac/awesome-dashboards-visualization) ![](https://shvyac.github.io/b/_/awesome-dashboards-visualization.svg)
- [awesome-ghost-artists](https://github.com/shvyac/awesome-ghost-artists) ![](https://shvyac.github.io/b/_/awesome-ghost-artists.svg)
- [awesome-hamradio](https://github.com/shvyac/awesome-hamradio) ![](https://shvyac.github.io/b/_/awesome-hamradio.svg)
- [awesome-hpc](https://github.com/shvyac/awesome-hpc) ![](https://shvyac.github.io/b/_/awesome-hpc.svg)
- [awesome-iso27001-isms-tools](https://github.com/shvyac/awesome-iso27001-isms-tools) ![](https://shvyac.github.io/b/_/awesome-iso27001-isms-tools.svg)
- [awesome-local-llm](https://github.com/shvyac/awesome-local-llm) ![](https://shvyac.github.io/b/_/awesome-local-llm.svg)
- [awesome-m5stack-arduino](https://github.com/shvyac/awesome-m5stack-arduino) ![](https://shvyac.github.io/b/_/awesome-m5stack-arduino.svg)
- [awesome-map-gis](https://github.com/shvyac/awesome-map-gis) ![](https://shvyac.github.io/b/_/awesome-map-gis.svg)
- [awesome-mcp-ai](https://github.com/shvyac/awesome-mcp-ai) ![](https://shvyac.github.io/b/_/awesome-mcp-ai.svg)
- [awesome-meshless-cae](https://github.com/shvyac/awesome-meshless-cae) ![](https://shvyac.github.io/b/_/awesome-meshless-cae.svg)
- [awesome-online-services](https://github.com/shvyac/awesome-online-services) ![](https://shvyac.github.io/b/_/awesome-online-services.svg)
- [awesome-open-source-solvers](https://github.com/shvyac/awesome-open-source-solvers) ![](https://shvyac.github.io/b/_/awesome-open-source-solvers.svg)
- [awesome-osint-ai](https://github.com/shvyac/awesome-osint-ai) ![](https://shvyac.github.io/b/_/awesome-osint-ai.svg)
- [awesome-physical-ai-kaizen](https://github.com/shvyac/awesome-physical-ai-kaizen) ![](https://shvyac.github.io/b/_/awesome-physical-ai-kaizen.svg)
- [awesome-quantum](https://github.com/shvyac/awesome-quantum) ![](https://shvyac.github.io/b/_/awesome-quantum.svg)
- [awesome-redmine-ai](https://github.com/shvyac/awesome-redmine-ai) ![](https://shvyac.github.io/b/_/awesome-redmine-ai.svg)
- [awesome-requirements-system-ai](https://github.com/shvyac/awesome-requirements-system-ai) ![](https://shvyac.github.io/b/_/awesome-requirements-system-ai.svg)
- [awesome-reverse-engineering-ai](https://github.com/shvyac/awesome-reverse-engineering-ai) ![](https://shvyac.github.io/b/_/awesome-reverse-engineering-ai.svg)
- [awesome-trading-stock](https://github.com/shvyac/awesome-trading-stock) ![](https://shvyac.github.io/b/_/awesome-trading-stock.svg)
- [awesome-vpn-router-security](https://github.com/shvyac/awesome-vpn-router-security) ![](https://shvyac.github.io/b/_/awesome-vpn-router-security.svg)
- [awesome-web-app-design](https://github.com/shvyac/awesome-web-app-design) ![](https://shvyac.github.io/b/_/awesome-web-app-design.svg)
