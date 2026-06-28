# AWS Pastebin Service

This is a simple pastebin built in Python. It is intended to run in AWS on the
following services:

* API Gateway - external API
* Lambda - API operations
* DynamoDB - Pastebin storage
* Amplify - static Web UI components

You can run this pastebin at low traffic entirely within the AWS free tier.

Note that this is an *intentionally* simple API-based service. It does not do
encryption - which would be more safely done on the client-side anyway.

## Installing dependencies

This project uses [Mise-En-Place][mise-en-place] to install and manage dependencies.
One of those dependencies is Python, which is set to be built rather
than installed from binary to better reflect the platforms on which
this distribution is installed. Below, you will find commands to
install dependencies that are required for the software that
Mise-En-Place builds.

* [mise-en-place]: https://mise.jdx.dev "Mise-En-Place"

### Debian

```sh
sudo apt install -y build-essential libssl-dev zlib1g-dev \
     libbz2-dev libreadline-dev libsqlite3-dev wget curl llvm \
     libncursesw5-dev xz-utils tk-dev libxml2-dev libxmlsec1-dev \
     libffi-dev liblzma-dev
```

### Fedora and derivatives

```sh
sudo dnf install -y make gcc patch zlib-devel bzip2 bzip2-devel \
     readline-devel sqlite sqlite-devel openssl-devel tk-devel \
     libffi-devel xz-devel libuuid-devel gdbm-libs
```

### MacOS

```sh
brew install openssl readline sqlite3 xz zlib tcl-tk
```
