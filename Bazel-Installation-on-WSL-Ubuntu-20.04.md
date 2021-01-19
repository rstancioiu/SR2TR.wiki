Bazel configuration (Ubuntu 20.04)

1. `sudo apt install curl gnupg`
2. `curl -fsSL https://bazel.build/bazel-release.pub.gpg | gpg --dearmor > bazel.gpg`
3. `sudo mv bazel.gpg /etc/apt/trusted.gpg.d/`
4. `echo "deb [arch=amd64] https://storage.googleapis.com/bazel-apt stable jdk1.8" | sudo tee /etc/apt/sources.list.d/bazel.list`
5. `sudo apt update && sudo apt install bazel`
6. `sudo apt update && sudo apt full-upgrade`
7. `bazel --version`

For more details please check: https://docs.bazel.build/versions/3.7.0/install-ubuntu.html
