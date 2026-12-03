---
# 科目B 擬似言語メモ：二分探索（整列済み配列）

前提：データは昇順に整列済み

変数 整数型: low ← 1
変数 整数型: high ← データの要素数
変数 整数型: mid
変数 整数型: 見つけた位置 ← 0
while (low ≦ high)
    mid ← (low + high) ÷ 2
    if (データ[mid] = 探す値)
        見つけた位置 ← mid
        break
    elseif (データ[mid] < 探す値)
        low ← mid + 1
    else
        high ← mid - 1
    endif
endwhile

ポイント：整列済みでないと使えない。1回で探索範囲が半分になるので、要素数nのとき最大で log2 n 回程度。線形探索は最大n回。
---
