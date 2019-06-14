# 概要

- サンプルは以下の３つのアカウント管理及びログイン方法を想定した。
- https://vue-firebase-auth-test-43f9c.firebaseapp.com/signin

## ３つのログイン方法

### 1. 誰もがサインアップとサインインが可能

- https://vue-firebase-auth-test-43f9c.firebaseapp.com/signinup

### 2. 特定のホストのGoogleアカウントを持つ人がサインアップとサインインが可能

- https://vue-firebase-auth-test-43f9c.firebaseapp.com/google-signin

### 3. 管理者が配布したメールアドレスとパスワードでサインインが可能

- https://vue-firebase-auth-test-43f9c.firebaseapp.com/mail-signin

#### 3. の補足

- 新規ユーザは、 `firebase authentification` の管理ページよりGUI上で「ユーザを追加する」

## テストアカウント

- https://vue-firebase-auth-test-43f9c.firebaseapp.com/mail-signin
  - email: test@test.com
  - pass : testtest