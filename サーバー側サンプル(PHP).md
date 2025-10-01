## サーバー側サンプル(PHP)

以下はサーバー側のプログラム例です。  
処理の概要は、ユーザーIDとパスワードの認証チェックを行い、その結果を返すというものです。  
認証処理の詳細についての説明は省きますが、WEB APIとするためには次の処理が重要です。  
1. リクエストパラメーターを受け取るのチェック パラメーターの内容チェックをします。  
2. JSON形式に変換してレスポンスを返す レスポンスヘッダーにContent-Type: application/jsonを指定し、認証結果をJSON形式にしてレスポンスを返す。 
  
サンプルプログラム中では、次のようにコメントした部分がWEB APIにするために必要となるコードです。  
/*<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<  
 *<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<</  
  
```
<?php  
/**  
 * ログインチェック　ユーザーID、パスワード認証  
 */  
class LoginCheck{  
    //クラス変数を定義します  
    private $login_user = [];                              // userテーブルデータを保持する配列変数  
    private $db_connection_model;                          // DbConnectionModelのインスタンスを保持  
    private $user_table_model;                             // UserTableModelのインスタンスを保持  
    private $auth_logic_model;                             // AuthLogicModelのインスタンスを保持     
    private $uid;                                          // ログインページで入力したUIDを保持  
    private $plain_password;                               // ログインページで入力したパスワードを保持  
    private $hashed_password;                              // userテーブルの暗号化されたパスワードを保持  
    private $pass_indicate_debug;                          // 認証結果　Ok:'Authentication_OK' NG:'Authentication_NG'  

    /******************************************************
     * コンストラクタ
     *****************************************************/
    public function __construct() {
        require_once(_MODEL_REQUIRE_PATH . 'DbConnectionModel.php');
        require_once(_MODEL_REQUIRE_PATH . 'UserTableModel.php');
        require_once(_MODEL_REQUIRE_PATH . 'AuthLogicModel.php');        

        $this->user_table_model = new UserTableModel();    // UserTableModelクラスのインスタンスを生成
        $this->auth_logic_model = new AuthLogicModel();    // AuthLogicModelクラスのインスタンスを生成        
    }

    /******************************************************
     * ログインチェック
     * 認証結果　Ok:'Authentication_OK' NG:'Authentication_NG'
     *****************************************************/
    public function handleRequest() {

        $this->pass_indicate_debug='Authentication_NG';                                            // 認証結果初期値セット

        $this->auth_logic_model->session_start();                                                  // セッションを再開します

        /*<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<< 
         * リクエストパラメーターを受け取る
         * パラメーターの内容チェック 
         *<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<</
        if (isset($_POST['login']) && $_POST['login'] === "ログイン") {

            if (isset($_POST['uid']) && isset($_POST['password'])) {

                /*
                 * ユーザーIDとパスワードチェック
                 * userテーブルとの照合
                 */
                $this->user_table_model->db_connect();                                             // データベース接続

                $this->uid = htmlspecialchars($_POST['uid'], ENT_QUOTES, 'UTF-8');

                $this->login_user = $this->user_table_model->select_UID($this->uid);               // Usreテーブル内を$uidをselect条件で検索

                /* 
                 * パスワードチェックの結果で処理分岐
                 */
                if (!empty($this->login_user)) {
                    // 認証OK
                    $this->hashed_password = trim(stripslashes($this->login_user['password']));    // テーブルの暗号化されたパスワード
                    $this->plain_password = htmlspecialchars($_POST['password'], ENT_QUOTES, 'UTF-8');  // ログインページで入力した平文パスワード

                    if($this->auth_logic_model->check_password($this->plain_password,$this->hashed_password)){
                        // パスワードチェックOKのとき
                        $this->auth_logic_model->set_login_user_to_session($this->login_user) ;    // ログインユーザー情報をセッションに保存
                        
                        $this->pass_indicate_debug='Authentication_OK';

                        /*<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<
                         * レスポンスヘッダー ： Content-Type: application/json
                         * JSON形式に変換してレスポンスを返す
                         *<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<</
                        header('Content-Type: application/json');                                  // Content-Type: application/jsonとする
                        echo json_encode(["status" => $this->pass_indicate_debug]);                // JSON形式でレスポンスを返す
                    } else {
                        // 認証NG
                        echo json_encode(["status" => $this->pass_indicate_debug]);                // 認証失敗を返す
                    }
                } else {
                    echo json_encode(["status" => $this->pass_indicate_debug]);                    // 認証失敗を返す
                }

            } else {
                echo json_encode(["status" => $this->pass_indicate_debug]);                        // 認証失敗を返す
            }
        }
    }
}

/********************************************************
* LoginChekクラスのインスタンスを作成し
* handleRequestメソッドを呼び出す
*********************************************************/
require_once(__DIR__ . "/BaseConfig.php");
$controller = new LoginCheck();                          // インスタンスを作成
$controller->handleRequest();                            // メソッドを呼び出す
?>
```