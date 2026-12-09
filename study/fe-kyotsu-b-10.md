# 科目Bメモ10：キュー（enqueue/dequeue）

## ひとことで言うと
コンビニのレジ待ちの行列のようなデータ構造。列の最後尾に並ぶのが enqueue、先頭の人から順にレジへ進むのが dequeue。最初に並んだ人が最初に出ていく（FIFO：First In, First Out）。途中で割り込んだり、列の真ん中から抜けたりはできない。プリンターの印刷待ちや、OSのジョブの順番待ち、幅優先探索もこの考え方で動いている。

## 擬似言語コード

```
queue ← 空の配列
front ← 0    // 先頭の位置（次に dequeue する要素）
rear ← -1    // 最後尾の位置。-1 は「何もない」

function enqueue(値x)
    if rear = queueの最大数 - 1
        print "オーバーフロー（満杯）"
    else
        rear ← rear + 1
        queue[rear] ← x
    end if
end function

function dequeue()
    if front > rear
        print "アンダーフロー（空）"
    else
        値 ← queue[front]
        front ← front + 1
        return 値
    end if
end function

function peek()    // 先頭を見るだけ（取り出さない）
    if front > rear
        print "空"
    else
        return queue[front]
    end if
end function
```

## 具体例トレース
空のキューに 10, 20, 30 を順に enqueue し、その後 dequeue を2回し、40 を enqueue する。

| ステップ | 操作 | キューの中身（左が先頭） | front | rear |
| --- | --- | --- | --- | --- |
| 1 | enqueue(10) | [10] | 0 | 0 |
| 2 | enqueue(20) | [10, 20] | 0 | 1 |
| 3 | enqueue(30) | [10, 20, 30] | 0 | 2 |
| 4 | dequeue() → 10 を取り出す | [20, 30] | 1 | 2 |
| 5 | dequeue() → 20 を取り出す | [30] | 2 | 2 |
| 6 | enqueue(40) | [30, 40] | 2 | 3 |
| 7 | peek() → 30 を見るだけ | [30, 40]（変わらない） | 2 | 3 |

dequeue した順番は 10, 20 —— enqueue した順番と同じ。最初に入れたものが最初に出てくるのがキューの本質。スタック（09）とちょうど逆の動きになる。

## 試験のひっかけポイント
- **FIFO と LIFO の取り違え**：キューは FIFO（先入れ先出し）、スタックは LIFO（後入れ先出し）。「最後に入れたものが最初に出る」はスタックの説明。問題文の操作列からどちらかを判断させる出題が多い。
- **dequeue は「取り出す＋消す」**：peek は見るだけで消えない。dequeue した要素はキューからなくなる。dequeue と peek の違いが穴埋めで狙われる。
- **空の判定は front > rear**：空のときは front = 0, rear = -1 なので front > rear が成り立つ。要素が1個だけ残っているときは front = rear。「front = rear なら空」は誤り（要素が1個ある状態）。
- **オーバーフローとアンダーフロー**：満杯のときに enqueue するとオーバーフロー、空のときに dequeue するとアンダーフロー。どちらもエラーになる。
- **前に空きができても使えない（線形キューの弱点）**：上のコードでは dequeue するたびに front が進むので、配列の前半に空きができても rear が最大数に達すると「満杯」になってしまう。これを解消するのが**循環キュー**（rear が末尾に達したら先頭に戻る）で、試験でもよく出る。循環キューでは「満杯」と「空」の区別がつきにくくなるため、要素数を別に数えるか、1個分を空けておく工夫が使われる。
- **enqueue してから rear を増やすのではない**：上のコードでは rear を先に +1 してから代入する。「代入してから rear を増やす」と rear が1つずれて、peek が1つ前の要素を指してしまう。擬似言語の穴埋めではこの順序がよく問われる。
- **幅優先探索・印刷スプーラ・OSの待ち行列に使われる**：キューの用途として頻出。「先に来たものから順に処理する」場面ではキューを選ぶ。
- **計算量は enqueue / dequeue ともに O(1)**：先頭と最後尾だけを触るので、要素数に関係なく一瞬で終わる。

## ミニ問題
空のキューに A, B, C をこの順に enqueue したあと、dequeue を1回し、D を enqueue し、さらに dequeue を2回した。dequeue で取り出された要素を、取り出された順に並べるとどうなるか。

**答え：A, B, C**

**解説：** enqueue(A), enqueue(B), enqueue(C) でキューは [A, B, C]（先頭は A）。1回目の dequeue で A を取り出す。次に enqueue(D) で [B, C, D] になる。2回目の dequeue で B、3回目の dequeue で C を取り出す。最後に残るのは D だけ。取り出した順は A → B → C。スタック（09）の同じ操作では C, D, B になるのと比べると、FIFO と LIFO の違いがよく分かる。
