# 教材7「アルゴリズムとデータ構造」

探索、並べ替え、グラフ、動的計画法など。

前提：教材1 第1部

表の「Colab で開く」を押すと、そのまま Colab で開けます。開いたら、最初に自分のドライブにコピーを保存してください（やり方は教材1 第1部 第1回）。

分からないところは AI に聞いてみよう（やり方は教材1 第1部 第2回「分からないときは AI に聞く」）。

## 基本

基本（第1〜9回）は最初から順に読んでください。その後の「データ構造」「グラフ」「解き方の考え方」は、興味のある部から読んでかまいません。ただし第21回「貪欲法」は第19回「最小全域木」を、第22回「動的計画法1」は第20回「トポロジカルソート」を先に読んでおくと分かりやすくなります。

| 回 | 内容 | ノートブック |
|---|---|---|
| 第1回 | この教材での AI の使い方 | [![Colab で開く](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/7_algorithms/01_ai_in_this_book.ipynb) |
| 第2回 | アルゴリズムとは | [![Colab で開く](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/7_algorithms/02_what_is_algorithm.ipynb) |
| 第3回 | 計算量 | [![Colab で開く](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/7_algorithms/03_complexity.ipynb) |
| 第4回 | 全探索 | [![Colab で開く](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/7_algorithms/04_brute_force.ipynb) |
| 第5回 | 二分探索 | [![Colab で開く](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/7_algorithms/05_binary_search.ipynb) |
| 第6回 | 並べ替え1 | [![Colab で開く](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/7_algorithms/06_sorting1.ipynb) |
| 第7回 | 再帰 | [![Colab で開く](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/7_algorithms/07_recursion.ipynb) |
| 第8回 | 並べ替え2 | [![Colab で開く](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/7_algorithms/08_sorting2.ipynb) |
| 第9回 | 整数のアルゴリズム | [![Colab で開く](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/7_algorithms/09_integer_algorithms.ipynb) |

## データ構造

| 回 | 内容 | ノートブック |
|---|---|---|
| 第10回 | 配列と連結リスト | [![Colab で開く](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/7_algorithms/10_array_and_linked_list.ipynb) |
| 第11回 | スタックとキュー | [![Colab で開く](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/7_algorithms/11_stack_and_queue.ipynb) |
| 第12回 | 辞書と集合はなぜ速いか | [![Colab で開く](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/7_algorithms/12_hash_tables.ipynb) |
| 第13回 | 木と二分探索木 | [![Colab で開く](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/7_algorithms/13_trees_and_bst.ipynb) |
| 第14回 | ヒープと優先度つきキュー | [![Colab で開く](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/7_algorithms/14_heap.ipynb) |
| 第15回 | グループをまとめる（Union-Find） | [![Colab で開く](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/7_algorithms/15_union_find.ipynb) |

## グラフ

| 回 | 内容 | ノートブック |
|---|---|---|
| 第16回 | グラフの表し方 | [![Colab で開く](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/7_algorithms/16_graph_representation.ipynb) |
| 第17回 | 幅優先探索と深さ優先探索 | [![Colab で開く](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/7_algorithms/17_bfs_dfs.ipynb) |
| 第18回 | 最短経路 | [![Colab で開く](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/7_algorithms/18_shortest_path.ipynb) |
| 第19回 | 最小全域木（全部を安くつなぐ） | [![Colab で開く](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/7_algorithms/19_minimum_spanning_tree.ipynb) |
| 第20回 | トポロジカルソート（作業の順番を決める） | [![Colab で開く](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/7_algorithms/20_topological_sort.ipynb) |

## 解き方の考え方

| 回 | 内容 | ノートブック |
|---|---|---|
| 第21回 | 貪欲法 | [![Colab で開く](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/7_algorithms/21_greedy.ipynb) |
| 第22回 | 動的計画法1 | [![Colab で開く](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/7_algorithms/22_dynamic_programming1.ipynb) |
| 第23回 | 動的計画法2 | [![Colab で開く](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/7_algorithms/23_dynamic_programming2.ipynb) |
| 第24回 | バックトラッキング | [![Colab で開く](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/7_algorithms/24_backtracking.ipynb) |
| 第25回 | ゲームの先読み | [![Colab で開く](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/7_algorithms/25_game_search.ipynb) |
| 第26回 | 文字列の検索 | [![Colab で開く](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/7_algorithms/26_string_search.ipynb) |
| 第27回 | 通してやってみる | [![Colab で開く](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/7_algorithms/27_put_it_together.ipynb) |

---

[トップページへ戻る](../README.md)
