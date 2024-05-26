
## 要求仕様と設計
会員、注文、割引政策を実行するシステムを作成します。  
ただし、割引政策は開発の途中で変更される可能性があります。  
→ そのため、インターフェースを利用して変更に対応できるようにします。

## 会員ドメイン設計
- 会員登録と紹介ができる。
- 会員は一般会員とVIPの二つの等級がある。
- 会員データは社内データベースを利用するが、外部システムと連動する可能性もある。
  → そのため、インターフェースを利用する。
<img width="625" alt="MemberService" src="https://github.com/Joo-hyun-Kang/javaSpring_start/assets/68218329/b7fd9b6a-cced-4994-b334-3a5b184e71c0">

## 会員ドメインの開発
実装後の改善点として、MemberServiceがインターフェース（MemberRepository）と実装体（MemoryMemberRepository）を同時に使っていることが挙げられます。  
→ DIP（インターフェースに依存すべき）、OCP（役割と実装の分離）が充実していません。

## 注文と割引ドメインの設計
- 会員は商品を注文できる。
- 会員の等級に応じて割引政策を適用できる。
- 割引政策はすべてのVIPに一律1000円を割引する（更新可能性がある）。
- リポジトリと割引政策が更新されてもOrderServiceImpのコードの変更が少ない。
<img width="731" alt="MemberRepository" src="https://github.com/Joo-hyun-Kang/javaSpring_start/assets/68218329/c57f447e-5218-4395-90a4-61b30453d715">

## 注文と割引ドメインの開発
