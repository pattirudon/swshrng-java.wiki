### はじめに

剣盾の global xoroshiro の初期 seed を特定するためのツールです．
**まだ分からないことが多いうえに，seed を特定しても乱数調整は現状できません．**

### 個体値集め

まずワイルドエリアの固定シンボルポケモンの個体値・性格を2匹分収集します．

switch起動後の初期消費を当てずっぽうで推定しないといけないので，ターゲットとなるポケモン2匹がデスポーンする距離の，かつ近くでセーブ．
switchを起動してすぐに2匹に近づいてスポーンさせます．
スポーン時に個体が確定するので，その後順番に捕獲し，2匹とも個体値を特定してください．

注意：ポケモンの姿が消える距離より個体がリセットされる距離の方が微妙に長いです．

### seed計算

1匹目だけの個体値を `config/ivs.json` に入力して

    java -jar target/swshrng.jar local config/ivs.json

で1匹目の local seed を求めます．
このとき候補が多いと，次の global seed の計算に時間がかかります．

2匹分の個体値と性格を `config/config.json` に入力して

    java -jar target/swshrng.jar global config/config.json

で global seed を求めます．
ただし `frame` は個体生成フレームではなく local seed 生成フレームです．
`frame` は switch 起動後 global xoroshiro が初期化されたときを `0` としています．
