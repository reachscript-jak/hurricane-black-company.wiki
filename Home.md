# はりけーんぶらっくかんぱにー
## プロダクト概要
本番環境URL：[https://hurricane-black-company.now.sh](https://hurricane-black-company.now.sh)
### どんなプロダクト？
- 台風の時に無理に出社させたりする会社の愚痴でTwitter等のSNSは荒れる...
- のでその時専用ブラック会社のブラックストーリーを投稿するための掲示板
- ヒドイイネ機能やコメント機能を備える

### 今後の機能拡張(予定)
- Twitter連携
- 台風情報を表示するような仕組み
- 投稿検索機能

## 技術スタック
### front
- React(create-react-app)
- TypeScript
- Prettier
- ESLint
- Semantic UI React(コンポーネントライブラリ)
- Styled Components(CSS in JS)
- React Router
- Atomic Designベースで作成

## back
- Laravel
- 

## infra
- Docker
- デプロイ周り
  - masterにマージされた際に自動で以下にデプロイされる
    - front(Now)  
      → https://hurricane-black-company.now.sh
    - back(Heroku)  
      → https://hurricane-black-company.herokuapp.com/
- 自動テスト  
  → 今後Circle CIでテスト実行するようにしたい

## 開発ルール
### Git関連
- [Git Feature Flow](https://developers.gnavi.co.jp/entry/GitFeatureFlow/koyama)を使用(テスト環境は今はなし)
  - 基本的にmasterからfeatureブランチを切って作業し、プルリクをあげる
- featureブランチ命名規則
  - 基本的に「feature/日付-修正内容概要」の形で
    - ex) feature/200227-create-detail-page
- 作業担当者は自分でプルリクを作成する
  - 特別局所的でない場合Reviewerには基本全員を指定(見れる人がレビュー)
  - Asigneesには自分を指定
- 作業担当者はApprove後、ブランチのマージが可能になるのでマージをする
