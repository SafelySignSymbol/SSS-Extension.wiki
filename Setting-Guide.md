# SSS Extension Setting Guide (v.1.1.4)

SSS Extensionをインストールすると下図のような画面が開きます。
これが SSS Extensionのオプションページ(設定ページ)です。

![image](https://user-images.githubusercontent.com/58153817/169674976-e4abdd4a-7d76-4e9d-bbe3-e2d7b4007d07.png)

# 設定ページの開き方

## アイコンから開く
SSS Extensionのアイコンを右クリックすると開くメニューからオプションを選択すると設定ページがひらきます。
![image](https://user-images.githubusercontent.com/58153817/169676962-c0361d31-fa28-4e2d-8ba2-334aa1b9dfe7.png)

## ポップアップから開く
SSS Extensionのアイコンを左クリックするとSSS Extensionのポップアップが開きます。
![image](https://user-images.githubusercontent.com/58153817/169677032-30911ae6-bb6e-47a0-b53a-e1d52bcd463d.png)

設定したパスワードを入力し、SSS Extensionにログインしてください。
ログインするとポップアップは以下のような画面になります。
ポップアップ内右上の歯車アイコンを押すと設定ページが開きます。

![image](https://user-images.githubusercontent.com/58153817/169677044-000c840f-d208-4b32-b89a-4915fa1a33ef.png)

# アカウントの追加

まず、ユーザーの登録を行います。追加したいアカウントの情報を入力します。

- 名前 : ユーザーがアカウントを区別するための名前を自由に設定
- アドレス : 登録する Symbol ブロックチェーンアカウントのアドレスを入力
- 秘密鍵 : 登録する Symbol ブロックチェーンアカウントの秘密鍵を入力
- パスワード : SSS Extension にログインする際のパスワードです

これらの入力された情報を元に、 **アドレス** や **公開鍵** 、パスワードによって暗号化された **暗号化秘密鍵** 等の情報を SSS Extension に保存します。

秘密鍵とパスワードの欄は右の目のアイコンを押すと内容を確認することができます。

```
* SSS Extensionは秘密鍵、パスワードを保存しません
* パスワードを忘れるとSSS Extension上では秘密鍵を復元できません
```

入力後図
![image](https://user-images.githubusercontent.com/58153817/169675513-e93892c5-1d70-4011-bb0c-c8ab93136dc2.png)

# アカウントの変更・登録解除

![image](https://user-images.githubusercontent.com/58153817/169676472-aecfadfd-8aee-416d-a849-b22c2a822e2c.png)

歯車アイコンを押してメニューを開くと、Account の変更と登録解除ができます。

## アクティブアカウントの変更

メニューから`Active Accountに変更する`を選択するとアクティブアカウントが変更されます。

## アカウントの登録解除

登録されているアカウントが 1 つのみの場合、メニューから`Accountの登録を解除する`を選択するとアカウントの登録が解除されます、2 つ以上登録されている場合は、登録を解除したいアカウントがアクティブアカウント出ない場合、そのまま登録を解除することができます。しかし、登録を解除したいアカウントがアクティブアカウントの場合、アクティブアカウントを他のアカウントへと変更してからアカウントを削除する必要があります。

アクティブアカウントの登録を解除しようとした場合、画面左下に`Active Accountを変更してください`とエラーが表示されます。
![image](https://user-images.githubusercontent.com/58153817/169676644-49e5b431-26d8-4902-b98f-5625e9f72516.png)

# dApps と SSS Extension を連携する

SSS Extension はユーザーが許可した dApps と連携します。dApps との連携には 2 つの方法があります。

## dApps ページから連携する

連携したい dApps のページで右クリックをするとメニューが開きます。
メニューから `Link to SSS` を選択すると連携できます。

![image](https://user-images.githubusercontent.com/58153817/169676828-564c26b6-c5a8-4f7e-ba66-d168a2e70eda.png)

## 設定ページから連携する

![image](https://user-images.githubusercontent.com/58153817/169676776-d9a64829-791c-41d5-a1d7-507c06351429.png)
ALLOW LIST タブを開きテキストボックスに連携したい dApps の URL を入力し、+アイコンを押すと追加できます。

## 連携を解除する

dApps と SSS Extension の連携を解除したい場合、右側の × アイコンを押すと連携を解除することができます。
![image](https://user-images.githubusercontent.com/58153817/169676862-3aec36d1-3a6a-4c4c-90d5-1a15a40e3e94.png)

## 連携したページを開く

dApps と SSS Extension の連携を解除したい場合、左側の ↗ アイコンを押すと連携したページを新しく開くことができます。
![image](https://user-images.githubusercontent.com/58153817/169676862-3aec36d1-3a6a-4c4c-90d5-1a15a40e3e94.png)
