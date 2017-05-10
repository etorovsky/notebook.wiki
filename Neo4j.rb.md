* 既存のRailsアプリとNeo4jを連携させる設定
  * http://neo4jrb.readthedocs.io/en/8.0.x/Setup.html#adding-the-gem-to-an-existing-project

* 設定が正しく出来ているかのチェック
  * http://neo4jrb.readthedocs.io/en/8.0.x/UpgradeGuide.html#sessions
  * `rails runner 'puts Neo4j::ActiveBase.current_session'`

* モデルを使う場合は、LabelとSchemaを設定する
  * http://neo4jrb.readthedocs.io/en/8.0.x/ActiveNode.html
  * 設定しなかった場合、

```
Neo4j::DeprecatedSchemaDefinitionError: Some schema elements were defined by the model (which is no longer supported), but they do not exist in the database.  Run the following to create them:
rake neo4j:generate_schema_migration[constraint,Post,uuid]
rake neo4j:generate_schema_migration[index,Post,title]
And then run `rake neo4j:migrate`
```