# 2次元強磁性イジング模型のモンテカルロ法

## 古典モンテカルロ法
モンテカルロ法では、ボルツマン重み
\(P(C) \propto e^{-\beta H(C)}\)
に従う状態をマルコフ連鎖で生成し、期待値を推定する。

メトロポリス更新:
1. 現在の状態Cから候補C'を生成
2. エネルギー差\(\Delta E = H(C') - H(C)\)を計算
3. 受理確率\(A=\min(1,e^{-\beta\Delta E})\)で判定
4. 受理なら状態を更新

この手順は詳細釣り合いを満たし、十分に繰り返すとボルツマン分布に収束する。

2次元イジング模型では、1サイトのスピン\(s_i=\pm1\)を反転させ、そのサイトと4近傍の相互作用で\(\Delta E\)を計算する。

## モデルとハミルトニアン
2次元正方格子\(L\times L\)上のスピン\(s_i=\pm1\)のハミルトニアン:
\[ H = -J \sum_{\langle ij\rangle} s_i s_j - h \sum_i s_i \]

- \(J>0\): 強磁性
- \(J<0\): 反強磁性
- \(h\): 外部磁場
- 周期境界条件は境界効果を抑える

外部磁場なしでは
\[ H = -J \sum_{\langle ij\rangle} s_i s_j \]
となる。

数値実装では、1サイト反転時のエネルギー差だけを計算し、全エネルギーは毎回再計算しない。

観測量:
- 全磁化 \(M=\sum_i s_i\)
- 単位スピンあたりのエネルギー \(E/N\)

## 計算量O(L^2)の実現
全スイープをO(N)=O(L^2)にするには、局所更新を使う。

反転前のスピン\(s_i\)と隣接4サイト\(s_{i,\rm nb}\)に対して:
\[ \Delta E = 2 J s_i \sum_{\rm nb} s_{i,\rm nb} \]

外部磁場がある場合はさらに\(2 h s_i\)を加える。
この計算は1サイトあたりO(1)で済む。

実装手順:
1. サイトiを選ぶ
2. 近傍スピンの和を計算
3. \(\Delta E\)を求める
4. メトロポリス判定
5. 受理なら\(s_i\)を反転し、\(E\)と\(M\)を局所更新

受理時の更新:
\(E \leftarrow E + \Delta E\), \(M \leftarrow M - 2 s_i\)

## ユニットテスト (L=2 の厳密解)
2×2系は全状態16通りを列挙できるため、実装確認に適している。

- すべての配置を生成
- 各状態のエネルギー\(H\)と磁化\(M\)を計算
- 分配関数\(Z\)と期待値を求める

期待値:
\[ \langle E \rangle = \frac{1}{Z} \sum H e^{-\beta H}, \qquad
\langle M \rangle = \frac{1}{Z} \sum M e^{-\beta H} \]

熱容量と磁化率:
\[ C = \frac{\beta^2}{N}(\langle E^2\rangle - \langle E\rangle^2), \qquad
\chi = \frac{\beta}{N}(\langle M^2\rangle - \langle M\rangle^2) \]

## 有限サイズスケーリングと転移温度の推定
有限格子では、磁化率や熱容量のピーク位置が系サイズLに依存する。
このシフトをスケーリング解析して、無限大系の臨界温度\(T_c\)を推定する。

2次元イジング模型の臨界指数:
- \(\nu = 1\)
- \(\beta = 1/8\)
- \(\gamma = 7/4\)
- \(\alpha = 0\)（対数発散）

代表的な形式:
- \(\langle |M|\rangle \sim L^{-\beta/\nu} f((T-T_c)L^{1/\nu})\)
- \(\chi \sim L^{\gamma/\nu} g((T-T_c)L^{1/\nu})\)
- \(C \sim \ln L\)

実践手順:
1. 複数のLで温度掃引
2. 各温度でE, M, \chi, Cを測定
3. ピーク位置を求める
4. \(T_{\text{peak}}\)を\(L^{-1/\nu}\)で外挿し、\(T_c\)を推定

## 参考文献
1. Landau, D. P. & Binder, K. “A Guide to Monte Carlo Simulations in Statistical Physics”
2. Newman, M. E. J. & Barkema, G. T. “Monte Carlo Methods in Statistical Physics”
3. Metropolis et al. 1953 “Equation of State Calculations by Fast Computing Machines”
4. Onsager 1944 “Crystal Statistics. I. A Two-Dimensional Model with an Order-Disorder Transition”