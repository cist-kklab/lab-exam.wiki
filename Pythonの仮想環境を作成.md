Pythonの環境構築の手順を説明します。対象のOSはWindows 10とMac OSです。

## Mac OS

　Homebrew（以下brew）と呼ばれるパッケージマネージャを使用します。ターミナルを開き、以下のコマンドを実行してください。（紙面の都合で改行されていますが、実行に改行は必要ありません。）

```shell
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"
```

　brewのインストールが完了したら、Pythonをインストールします。今回は、pyenvと呼ばれるPythonの実行環境を管理するツールを用います。以下のコマンドを実行してください。

```shell
brew install pyenv
```

　pyenvのインストールが完了したら、pyenvでPython 3.xをダウンロードします。以下のコマンドを実行してください。

```she
pyenv install 3.6.8
```

　これでインストールは完了です。これでインストールしたPythonへのパスは、次のコマンドで取得できます。PyCharmで利用するPythonを指定するときは、これを参考にしてください。

```shell
pyenv global 3.6.8
pyenv which python
```

## Windows 10

　Chocolatey [^1]（以下choco）と呼ばれるパッケージマネージャを使用します。PowerShellを管理者権限で開き、以下のコマンドを実行してください。（紙面の都合で改行されていますが、実行に改行は必要ありません。）

```powershell
Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))
```

　インストールが完了したら、**PCを再起動してください。** 

　次に、Pythonをインストールします。今回は、pyenvと呼ばれるPythonの実行環境を管理するツールを用います。以下のコマンドを実行してください。

```pow
choco install -y pyenv-win
```

　インストールが完了したら、**PCを再起動してください。**

　pyenvでPython 3.xをダウンロードします。以下のコマンドを実行してください。

```powershell
pyenv install 3.6.8
```

　これでインストールしたPythonへのパスは、次のコマンドで取得できます。PyCharmで利用するPythonを指定するときは、これを参考にしてください。

```powershell
pyenv global 3.8.2
pyenv which python
```

---

[^1]: Chocolateyは正式リリースされていません。そのため、本来必要ない再起動をする必要があります。