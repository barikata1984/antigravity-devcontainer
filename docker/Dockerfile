FROM mcr.microsoft.com/devcontainers/python:3.12

# 1. 高速なパッケージマネージャ 'uv' をインストール
COPY --from=ghcr.io/astral-sh/uv:latest /uv /bin/uv

# 2. 作業ディレクトリ設定
WORKDIR /workspace

# 3. pyproject.toml をコピーして依存関係をインストール
# キャッシュを効かせるため、ソースコードより先に依存定義だけコピーします
COPY ../pyproject.toml /workspace/

# 4. 依存関係のインストール (システム環境にインストール)
# --system: 仮想環境を作らずコンテナのPythonに直接入れる設定
RUN uv pip install --system -r pyproject.toml

# (オプション) OpenCVなどで必要なライブラリがあればここで apt-get
# RUN apt-get update && apt-get install -y libgl1-mesa-glx && rm -rf /var/lib/apt/lists/*