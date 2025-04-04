## VSCodeのインストール
以下のページからVSCodeをインストールしてください。

https://code.visualstudio.com/download

## SSH接続の方法

### 初回接続時
1. VSCodeを開きます。
1. まず、アクティビティバー（一番左の色々なアイコンがあるところ）のExtensionsボタンを押します。Extensionsボタンは、□が2x2になっているアイコンです。
次に、検索欄に`Remote ssh`と検索します。
![スクリーンショット 2025-04-04 14 10 07](https://github.com/user-attachments/assets/6822be5f-90df-4218-b617-c1fdeee0dc9f)
1. Remote SSHをInstallします。
![スクリーンショット 2025-04-04 14 10 38](https://github.com/user-attachments/assets/e354fe3d-f557-4e41-b78d-b425575fbc70)
1. インストールが完了したら、アクティビティバーにRemote SSHのアイコンが追加されているはずです。
Remote SSHのアイコンを押して、「SSH」の右側にある「+」ボタンを押します。
![スクリーンショット 2025-04-04 14 11 02](https://github.com/user-attachments/assets/aff9f5d5-fa3d-4e47-8dca-a17fa935434f)
1. 「+」ボタンを押したら、SSH Connection Commandが求められます。以下を入力してください。

    ```bash
    ssh ubuntu@IPアドレス
    
    # ipが192.168.1.201の場合
    ssh ubuntu@192.168.1.201
    
    # ipが192.168.1.202の場合
    ssh ubuntu@192.168.1.202
    ```

    ![スクリーンショット 2025-04-04 14 11 46](https://github.com/user-attachments/assets/24c92344-50d1-4f15-a84d-f812485b8308)
1. SSHコマンドを保存するファイルを選択します。特に問題がなければ、一番上の`/home/ユーザー名/.ssh/config`を選択してください。
![スクリーンショット 2025-04-04 14 13 09](https://github.com/user-attachments/assets/e8246894-8d51-4910-b682-88e6415747fe)
1. 画面右下に、`Host added!`と出てくるので、Connectを押します。
![スクリーンショット 2025-04-04 14 13 21](https://github.com/user-attachments/assets/a0d41dcc-702c-42cf-9b18-13708901791c)
1. すると、接続が開始されます。"192.168.1.201" has fingerprint "....."と表示されるので、`Continue`を押します。
![スクリーンショット 2025-04-04 14 13 40](https://github.com/user-attachments/assets/003c1f67-4eeb-48e1-b9c4-81b9137f10bf)
1. gcl-pendulumのログインパスワードを入力します。
![スクリーンショット 2025-04-04 14 13 45](https://github.com/user-attachments/assets/5d5f4ccb-109e-4b69-9b14-50cdc515b01a)
1. その後、接続されます。接続がうまくいくと、画面左下に`SSH: 192.168.1.201`と表示されます。
![スクリーンショット 2025-04-04 14 14 53](https://github.com/user-attachments/assets/0d4ca3b7-3995-4e69-9e69-234e8770a7cf)
1. 次に、アクティブティーバーの一番上のファイルマークを押し、`Open Folder`を押します。
![スクリーンショット 2025-04-04 14 15 58](https://github.com/user-attachments/assets/3827a1f6-c506-4a5d-a16f-4b876a21b42b)
1. その後、`/home/ubuntu/gcl-pendulum`を入力すると、gcl-pendulumディレクトリが開きます。
この際、再度パスワードを求められるかもしれませんので、その際は再度パスワードを入力してください。
![スクリーンショット 2025-04-04 14 16 13](https://github.com/user-attachments/assets/1c537e83-daa1-4172-8bd5-398dfd9ea349)


***


### 2回目以降の接続時

2回目接続時は、IPアドレスなどの登録は不要です。
アクティビティバーの`Remote SSH`アイコンを押すと、`SSH`という部分に、先ほど登録したIPアドレスが表示されます。
IPアドレス（この場合`192.168.1.201`）の右側の→を押すと、接続が開始されます。

![スクリーンショット 2025-04-04 14 15 44](https://github.com/user-attachments/assets/8bbcb191-5d2b-4759-9228-5da5217b43cd)

その後、初回接続時の手順9から再度行います。
パスワードを入力し、`Open Folder`から`/home/ubuntu/gcl-pendulum`を開くと完了です。

