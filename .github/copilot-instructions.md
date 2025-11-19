# AI Coding Agent Instructions

## プロジェクト概要

**問い合わせ対応自動化AIエージェント** - StreamlitベースのRAG (Retrieval-Augmented Generation) チャットボットアプリケーション。顧客からの問い合わせに対して、社内文書を参照しながらOpenAI GPTモデルで回答を生成します。

## アーキテクチャ

### コアコンポーネント

- **main.py**: アプリのエントリーポイント。Streamlitページ構成、チャット入力処理、LLM実行フロー
- **initialize.py**: 起動時の初期化処理 (セッション状態、ロガー、Agent Executor作成)
- **components.py**: UI表示専用の関数群 (タイトル、サイドバー、会話ログ、フィードバックUI)
- **utils.py**: ビジネスロジック (RAG Chain作成、ドキュメント読み込み、トークン管理、Agent実行)
- **constants.py**: 定数管理 (プロンプトテンプレート、モデル設定、エラーメッセージ、スタイル)

### データフロー

1. **初期化フェーズ** (`initialize.py`):
   - セッション状態初期化 → セッションID生成 → ロガー設定 → Agent Executor作成
   - 3つの専門RAG Chain作成: `company_doc_chain`, `service_doc_chain`, `customer_doc_chain`
   - 汎用RAG Chain作成: `rag_chain` (全データソース統合)

2. **会話フェーズ** (`main.py`):
   - ユーザー入力 → トークン数チェック → Agent/Chain実行 → 古い会話履歴削除 → 回答表示 → フィードバック収集

3. **AIエージェントモード** (`utils.py:execute_agent_or_chain`):
   - **利用する**: LangChainの`ZERO_SHOT_REACT_DESCRIPTION` Agentが4つのToolを使用して回答生成
   - **利用しない**: 統合RAG Chainで直接回答生成

### RAGシステム

**ベクトルデータベース構造**:
- `.db_all/`: 全データ統合 (非Agentモード用)
- `.db_company/`: 会社情報 (`data/company/`)
- `.db_service/`: サービス情報 (`data/service/`)
- `.db_customer/`: 顧客対応履歴 (`data/customer/`)

**サポート対象ファイル形式**: PDF (PyMuPDF), DOCX (Docx2txt), TXT (UTF-8)

**RAG設定** (`constants.py`):
- チャンクサイズ: 500文字
- オーバーラップ: 50文字
- 検索結果上位K件: 5件
- モデル: `gpt-4o-mini`, 温度: 0.5

### Agentツール

AIエージェントモードで利用可能な4つのTool (`initialize.py`):

1. **search_company_info_tool**: 自社「株式会社EcoTee」情報検索
2. **search_service_info_tool**: 自社サービス「EcoTee」情報検索
3. **search_customer_communication_tool**: 顧客対応履歴検索
4. **search_web_tool**: Web検索 (SerpAPI) - サービス「HealthX」関連のみ

各Tool関数 (`utils.py`): `run_company_doc_chain`, `run_service_doc_chain`, `run_customer_doc_chain`

## 開発ワークフロー

### 環境構築

```bash
# 仮想環境の有効化 (既存のenv/を使用)
source env/bin/activate

# 依存関係インストール
pip install -r requirements.txt
```

### 起動方法

```bash
streamlit run main.py
```

### 環境変数 (.env ファイル)

必須:
- `OPENAI_API_KEY`: OpenAI APIキー
- `SERPAPI_API_KEY`: Web検索用 (Agentモードで使用)

### ログ出力

- 出力先: `./logs/application.log`
- ローテーション: 日次 (TimedRotatingFileHandler)
- フォーマット: `[レベル] 日時 行番号, 関数名, session_id={UUID}: メッセージ`
- 記録内容: アプリ起動、ユーザー入力、LLM応答、フィードバック、エラー

## プロジェクト固有の規約

### ファイル構成規約

各Pythonファイルの冒頭に以下の構造を維持:
```python
"""
このファイルは、[役割の説明]が記述されたファイルです。
"""

############################################################
# ライブラリの読み込み
############################################################

############################################################
# [セクション名]
############################################################
```

### セッション状態管理

Streamlitの`st.session_state`に以下を格納:
- `messages`: 画面表示用の会話履歴 (dict形式)
- `chat_history`: LangChain用の会話履歴 (HumanMessage/AIMessage)
- `total_tokens`: 会話履歴の合計トークン数
- `agent_executor`, `llm`, `*_doc_chain`: LLM関連オブジェクト
- `feedback_*_flg`: フィードバックUI状態管理フラグ
- `session_id`: ログ追跡用UUID
- `enc`: tiktoken エンコーダー

### トークン管理

- 入力上限: 1000トークン (`MAX_ALLOWED_TOKENS`)
- 会話履歴が上限を超えると、古い会話から自動削除 (`utils.delete_old_conversation_log`)
- エンコーディング: `cl100k_base` (tiktoken)

### エラーハンドリングパターン

```python
try:
    # 処理
except Exception as e:
    logger.error(f"{ct.ERROR_MESSAGE}\n{e}")
    st.error(utils.build_error_message(ct.ERROR_MESSAGE), icon=ct.ERROR_ICON)
    st.stop()  # 重要: 処理を中断
```

### Windows互換性

RAGの正常動作のため、`utils.adjust_string`で文字列を調整:
- Unicode正規化 (NFC)
- cp932エンコーディング不可文字の除去

## 重要な技術的注意点

### Streamlitの再描画制御

- フィードバックボタン押下後は`st.rerun()`で画面再描画
- 再描画後に再度同じUIが表示されないよう、フラグ制御が必須

### RAG Chain作成タイミング

- 初回アクセス時のみ作成・ベクトル化 (`initialize_agent_executor`)
- データベースディレクトリ存在チェックで既存DB再利用
- データ更新時は該当`.db_*`ディレクトリを削除して再起動

### プロンプトエンジニアリング

**履歴を考慮した独立質問生成** (`SYSTEM_PROMPT_CREATE_INDEPENDENT_TEXT`):
- 会話履歴と最新入力から、履歴なしでも理解可能な質問に変換

**回答生成プロンプト** (`SYSTEM_PROMPT_INQUIRY`):
- 文脈との関連性チェック必須
- 憶測禁止、文脈ベース回答のみ
- マークダウン形式 (h3以下の見出し使用)
- 関連性が低い場合は `NO_DOC_MATCH_MESSAGE` を返却

### Agent実行の挙動

- 最大反復回数: 5回 (`AI_AGENT_MAX_ITERATIONS`)
- 早期停止方法: `"generate"`
- パースエラー自動処理: `handle_parsing_errors=True`
- StreamlitCallbackHandlerでThought/Action/Observationをリアルタイム表示

## よくある実装パターン

### 新しいToolの追加

1. `constants.py`にTool名と説明を追加
2. `utils.py`にTool実行関数を定義 (RAG Chain実行 + 履歴追加)
3. `initialize.py`の`tools`リストに`Tool`オブジェクト追加
4. 必要に応じて新しいベクトルDBパスを`DB_NAMES`に追加

### UI要素の追加

1. `constants.py`に表示テキスト定数を追加
2. `components.py`に表示関数を定義 (命名: `display_*`)
3. `main.py`の適切なセクションで関数呼び出し

### ログ出力の追加

```python
logger = logging.getLogger(ct.LOGGER_NAME)
logger.info({"key": value})  # 構造化ログ推奨
logger.error(f"{ct.ERROR_MESSAGE}\n{e}")  # エラー時
```

### スタイリング変更

`constants.py`の`STYLE`変数 (CSS文字列) を編集し、`main.py`で`st.markdown(ct.STYLE, unsafe_allow_html=True)`適用

## テスト・デバッグ

- **ローカル実行**: `streamlit run main.py`でブラウザ自動起動
- **ログ確認**: `tail -f logs/application.log`
- **セッション状態確認**: Streamlit UI右上の "🔍" アイコン → Session State
- **Agent動作確認**: サイドバーで「利用する」選択 → Thought/Action/Observationを観察

