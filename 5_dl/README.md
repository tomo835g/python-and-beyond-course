# 教材5「ディープラーニングの基本と AI の使い方」

ニューラルネットワークが学習する仕組みと、言語モデルや画像を作る AI の使い方。

前提：教材1 第1部

表の「Colab で開く」を押すと、そのまま Colab で開けます。開いたら、最初に自分のドライブにコピーを保存してください（やり方は教材1 第1部 第1回）。

分からないところは AI に聞いてみよう（やり方は教材1 第1部 第2回「分からないときは AI に聞く」）。

## 第1部「仕組みを知る」

ニューラルネットワークが学習する仕組みを、PyTorch で動かしながら学びます。言語モデルや画像の生成が、中でどう動いているかも見ます。

| 回 | 内容 | ノートブック |
|---|---|---|
| 第1回 | この教材での AI の使い方 | [![Colab で開く](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/5_dl/part1/01_ai_in_this_book.ipynb) |
| 第2回 | 機械学習の考え方（急ぎ足） | [![Colab で開く](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/5_dl/part1/02_ml_in_a_hurry.ipynb) |
| 第3回 | ニューラルネットワークの仕組み | [![Colab で開く](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/5_dl/part1/03_neural_network.ipynb) |
| 第4回 | 学習の仕組み | [![Colab で開く](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/5_dl/part1/04_how_learning_works.ipynb) |
| 第5回 | PyTorch の基本 | [![Colab で開く](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/5_dl/part1/05_pytorch_basics.ipynb) |
| 第6回 | PyTorch で分類 | [![Colab で開く](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/5_dl/part1/06_pytorch_classification.ipynb) |
| 第7回 | うまく学習させるコツ | [![Colab で開く](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/5_dl/part1/07_training_tips.ipynb) |
| 第8回 | 画像の分類 | [![Colab で開く](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/5_dl/part1/08_image_classification.ipynb) |
| 第9回 | 学習済みモデルを使う | [![Colab で開く](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/5_dl/part1/09_pretrained_models.ipynb) |
| 第10回 | 写真の中の物を見つける | [![Colab で開く](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/5_dl/part1/10_object_detection.ipynb) |
| 第11回 | 文章をベクトルにする | [![Colab で開く](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/5_dl/part1/11_text_embeddings.ipynb) |
| 第12回 | 縮めて戻す網（オートエンコーダ） | [![Colab で開く](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/5_dl/part1/12_autoencoder.ipynb) |
| 第13回 | Transformer の考え方 | [![Colab で開く](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/5_dl/part1/13_transformer.ipynb) |
| 第14回 | 音声を文字にする | [![Colab で開く](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/5_dl/part1/14_speech_to_text.ipynb) |
| 第15回 | 大規模言語モデルの仕組み | [![Colab で開く](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/5_dl/part1/15_llm.ipynb) |
| 第16回 | 小さな言語モデルを Colab で動かす | [![Colab で開く](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/5_dl/part1/16_run_small_llm.ipynb) |
| 第17回 | 小さなモデルを追加学習させる | [![Colab で開く](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/5_dl/part1/17_finetune_small_lm.ipynb) |
| 第18回 | 画像生成の仕組み | [![Colab で開く](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/5_dl/part1/18_image_generation.ipynb) |
| 第19回 | 通してやってみる | [![Colab で開く](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/5_dl/part1/19_project.ipynb) |

## 第2部「AI を使ってみる」

言語モデルや画像を作る AI を、文章の整理、調べもの、資料づくりなどに使ってみます。第1部を飛ばしても読めます。

| 回 | 内容 | ノートブック |
|---|---|---|
| 第1回 | Colab 組み込みの Gemini を使う | [![Colab で開く](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/5_dl/part2/01_colab_gemini.ipynb) |
| 第2回 | LLM で文章を整理する | [![Colab で開く](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/5_dl/part2/02_organize_text.ipynb) |
| 第3回 | 文書を読ませて答えさせる | [![Colab で開く](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/5_dl/part2/03_ask_documents.ipynb) |
| 第4回 | LLM に道具を使わせる | [![Colab で開く](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/5_dl/part2/04_tool_use.ipynb) |
| 第5回 | LLM の答えを確かめる | [![Colab で開く](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/5_dl/part2/05_check_answers.ipynb) |
| 第6回 | 画像と言葉をつなぐ | [![Colab で開く](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/5_dl/part2/06_image_text.ipynb) |
| 第7回 | 画像を作る AI を使う | [![Colab で開く](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/5_dl/part2/07_image_generation.ipynb) |
| 第8回 | 通してやってみる | [![Colab で開く](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/5_dl/part2/08_put_it_together.ipynb) |

---

[トップページへ戻る](../README.md)
