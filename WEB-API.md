## WEB API（非同期通信） クライアント側

以下のサンプルコードは、JavaScriptでWEB API（LoginCheck.php）を呼び出してログイン認証を行う非同期処理の例です。  

  
1. **非同期関数の定義** WEB APIを呼び出す処理は非同期で動作するため、関数定義には async キーワードを付けて、await を使った待機制御が可能なようにします。
2. **送信データの準備** ユーザーIDやパスワードなどの送信データは、FormData オブジェクトに <キー:値> の形式で追加します。これにより、multipart/form-data 形式でサーバーに送信できます。  
3. **WEB APIの呼び出し** fetch メソッドを使って、LoginCheck.php に対して POST リクエストを送信します。fetch は非同期関数なので、レスポンス取得まで待機するために await を付けます。  
4. **レスポンスの受信とパース** サーバーからのレスポンスは JSON 形式で返されるため、response.json() を使ってパースします。この処理も非同期であるため、await を使って完了を待ちます。  
5. **認証結果に応じた処理分岐** パースされた JSON データの status プロパティを確認し、認証成功であればメニュー画面に遷移し、失敗であればアラートを表示します。  
6. **エラーハンドリング** 通信エラーやサーバーエラーが発生した場合は、try...catch 構文で例外を捕捉し、ログに出力します。



```
async function login_check(){    //非同期関数の定義　async キーワードを付けて、await を使った待機制御が可能なようにします

    /* 送信データの準備　ユーザーIDとパスワードをFormDataオブジェクトにセットします */
    const formData = new FormData();
    formData.append('uid', usernameField.value);
    formData.append('password', passwordField.value);
    formData.append('login', 'ログイン');

    try {
        /* WEB APIの呼び出し（LoginCheckプログラム（非同期処理）の完了を待ちます）　*/
        const response = await fetch('../LoginCheck.php', {
            method: 'POST',
            body: formData
        });

        /* レスポンスの受信とパース　受け取ったJSON形式データをパース（非同期処理）します
        const data = await response.json();

        /* 認証結果に応じた処理分岐　ログイン成功＞メニュー画面表示　ログイン失敗：ログイン失敗のアラート表示 */
        if (data.status === "Authentication_OK") {
            window.location.href = '../view/TopMenuView.html';
        } else {
            alert('ログイン失敗。');
        }
    } catch (error) {
        /* エラーハンドリング */
        console.error('Fetchエラー:', error);
    }
};
```
