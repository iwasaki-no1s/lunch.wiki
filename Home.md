↓PHP7.2だとこんな感じのエラーでるかも

    Warning (2): count(): Parameter must be an array or an object that implements Countable

##### 直し方(git管理外だから個別に直す)

vendor/cakephp/cakephp/src/Database/QueryCompiler.php(128行目)
###### 修正前
    if (!count($parts)) {    //←ここのcount()の使い方がPHP7.2だとダメ
        return;
    }
###### 修正後
    if (!isset($parts)) {    //要はセットされているか判定してただけっぽいのでisset()でおけ
        return;
    }


