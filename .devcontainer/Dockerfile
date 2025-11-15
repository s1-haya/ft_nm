# Ubuntu 22.04をベースにC開発環境を作る
FROM ubuntu:22.04

# 非対話モードでaptを使う
ENV DEBIAN_FRONTEND=noninteractive

# 必要なパッケージをインストール
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        build-essential \
        gdb \
        valgrind \
        vim \
        git \
        man \
        pkg-config \
        libc6-dev \
        && rm -rf /var/lib/apt/lists/*

# 作業ディレクトリ
WORKDIR /workspace

# 権限の問題を避けるために非rootユーザー作成
RUN useradd -ms /bin/bash dev
USER dev
