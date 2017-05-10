* 既存のRailsアプリとNeo4jを連携させる設定
  * http://neo4jrb.readthedocs.io/en/8.0.x/Setup.html#adding-the-gem-to-an-existing-project

* 設定が正しく出来ているかのチェック
  * http://neo4jrb.readthedocs.io/en/8.0.x/UpgradeGuide.html#sessions
  * `rails runner 'puts Neo4j::ActiveBase.current_session'`