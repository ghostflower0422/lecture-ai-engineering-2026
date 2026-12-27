# 第3回 解答

## 演習

- 第1回（素のLLM）とエージェントの回答の違い：素のLLMは講座固有の用語集を参照できないため、「3レベル」を一般的な「AIエンジニアリングの3層」と解釈した。一方、エージェントは search_materials を呼び出して講義資料を検索してから回答した。しかし、今回の実行では検索結果の解釈を誤り、期待される「基礎・実装・発展」ではなく、「アプリケーション層・モデル開発層・インフラストラクチャ層」と回答した。
- `--trace` で見えたツール呼び出し（ツール名と引数）：ツール名・・・search_materials　引数・・・以下の３つ
search_materials({'query': '3レベル'})
search_materials({'query': 'レベル'})
search_materials({'query': 'AIエンジニアリングの 3 層'})
- 1つの質問での LLM 呼び出し回数（`requests`）：４回
- 追加したツールと、docstring に書いた説明：

## 宿題

- 取り組んだレベル：基礎 
- やったこと：app/agent.pyで、「- 質問に答える前に必ず search_materials を使う。」を削除した
- 結果：
`search_materials` は引き続き3回呼び出された。

```text
search_materials({'query': '3レベル'})
search_materials({'query': 'レベル'})
search_materials({'query': '3層'})
- 気づき・疑問：モデル応答は4回だった。変更後も検索は実行されたため、 検索を必須にする指示が別の場所に残っているか、 実際に使われている指示文が想定と異なる可能性がある。
