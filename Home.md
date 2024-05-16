##  ハードコーディング部分をクラス変数に
**Before**
```java
public class Main {

    static Connection conn;

               :

    public static void connectDB() {
    	
        try {
		Class.forName("com.mysql.cj.jdbc.Driver");
	        String url = "jdbc:mysql://localhost:3306/testdb";
	        conn = DriverManager.getConnection(url, "root", "root");
	        
		} catch (Exception e) {
			// TODO 自動生成された catch ブロック
			e.printStackTrace();
		}

    }
```
**After**
```java

public class Main {

    static Connection conn;
    static final String userName = "root";
    static final String password = "root";
    static String dbName = "testdb";

               :

    public static void connectDB() {
    	
        try {
		Class.forName("com.mysql.cj.jdbc.Driver");
	        String url = "jdbc:mysql://localhost:3306/" + dbName;
	        conn = DriverManager.getConnection(url, userName, password);
	        
		} catch (Exception e) {
			// TODO 自動生成された catch ブロック
			e.printStackTrace();
		}

    }
```

## PreparedStatementの活用
```java
    String sql = "SELECT * FROM testtbl where name like ?";
    PreparedStatement pstmt = conn.prepareStatement(sql);
    pstmt.setString(1, "%" + findName + "%");
    ResultSet rs = pstmt.executeQuery();
```
まず、SQLクエリを文字列として定義します。このクエリは"SELECT * FROM testtbl where name like ?"という形式で、testtblテーブルからname列が特定のパターンに一致するすべてのレコードを選択します。ここでの?はプレースホルダーで、後で具体的な値に置き換えられます。

次に、[conn.prepareStatement(sql)](vscode-file://vscode-app/c:/Users/jinma/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html)を使用してSQLクエリを準備します。[conn](vscode-file://vscode-app/c:/Users/jinma/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html)はデータベースへの接続を表すオブジェクトで、[prepareStatement](vscode-file://vscode-app/c:/Users/jinma/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html)メソッドはSQLクエリをデータベースに送信するための[PreparedStatement](vscode-file://vscode-app/c:/Users/jinma/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html)オブジェクトを作成します。

[pstmt.setString(1, "%" + findName + "%")](vscode-file://vscode-app/c:/Users/jinma/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html)は、先ほどのプレースホルダー?を具体的な値に置き換えます。ここでは[findName](vscode-file://vscode-app/c:/Users/jinma/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html)という変数の値を使用し、その前後に%を追加しています。これはSQLのLIKE演算子の特性を利用したもので、%は任意の文字列を表します。つまり、このコードはname列の値が[findName](vscode-file://vscode-app/c:/Users/jinma/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html)を含む任意のレコードを検索します。

最後に、[pstmt.executeQuery()](vscode-file://vscode-app/c:/Users/jinma/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html)を呼び出してSQLクエリを実行し、結果を[ResultSet](vscode-file://vscode-app/c:/Users/jinma/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html)オブジェクトとして取得します。この[ResultSet](vscode-file://vscode-app/c:/Users/jinma/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html)は後でループを使って一行ずつ処理することができます。

### SQLインジェクションの例
ユーザー名とパスワードを入力してログインするシステムがあるとします。
ユーザー名とパスワードを検証するためのSQLクエリが以下のように書かれているとします。
```java
String username = request.getParameter("username");
String password = request.getParameter("password");
String sql = "SELECT * FROM users WHERE username='" + username + "' AND password='" + password + "'";
Statement statement = connection.createStatement();
ResultSet resultSet = statement.executeQuery(sql);
```
この例では、ユーザーが入力したユーザー名とパスワードがそのままSQLクエリに組み込まれています。悪意のあるユーザーが、ユーザー名やパスワードの入力フィールドにSQLクエリを注入することができます。例えば、パスワードの入力欄に' OR '1'='1' --と入力すると、SQLクエリは次のようになります。
```sql
SELECT * FROM users WHERE username='' OR '1'='1' --' AND password=''
```
このSQLクエリは、常に真を返す条件'1'='1'を追加し、コメント--で残りのSQLを無効化します。その結果、'1'='1'はtrueを結果とすることから、認証をバイパスして、すべてのユーザーの情報が取得されてしまいます。

このように、SQLインジェクションは、不正なSQLコードを注入することによって、アプリケーションの脆弱性を悪用します。この攻撃を防ぐためには、プレースホルダーを使用したパラメータ化されたクエリや、適切な入力検証とエスケープ処理を行うことが重要です。