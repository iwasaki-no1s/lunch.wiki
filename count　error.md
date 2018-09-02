lunch/vender/cakephp/cakephp/src/View/Form/EntityContext.php
478行目に
if(is_object($parts)){
            return false;
}
entityで定義したテーブルのチェックを行っているみたい（たぶんそう）
なファンクション。オブジェクトがカウントに渡るとエラーになるので
先頭で返しす作業追加