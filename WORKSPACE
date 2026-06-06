# Setup bazel repository.
workspace(name = "coralnpu_sim")

load("@bazel_tools//tools/build_defs/repo:http.bzl", "http_archive", "http_file")

# Predeclare mpact-sim so the downstream mpact-riscv repo reuses this patched
# definition instead of instantiating its own unpatched archive.
http_archive(
    name = "com_google_mpact-sim",
    sha256 = "e4115bbe5c5039d442378da745fc7401c79f9e52df590191d872354c7a999c58",
    strip_prefix = "mpact-sim-4a9e8505f3a02719b076fdee5a838217d770ad89",
    url = "https://github.com/google/mpact-sim/archive/4a9e8505f3a02719b076fdee5a838217d770ad89.tar.gz",
    patch_cmds = [
        "perl -pi -e 's/std::max\\(shift, 3\\)/std::max(shift, static_cast<int>(3))/g' mpact/sim/decoder/encoding_group.cc",
        "perl -pi -e 's/std::max\\(shift, 3\\)/std::max(shift, static_cast<int>(3))/g' mpact/sim/decoder/format.cc",
        "perl -pi -e 's/std::max\\(shift, 3\\)/std::max(shift, static_cast<int>(3));/g' mpact/sim/decoder/overlay.cc",
]
)

# MPACT-RiscV repo
http_archive(
    name = "com_google_mpact-riscv",
    sha256 = "38faef26745f34a82de0daf3b65a207c8d2ecf825f37484a4a27132512583574",
    strip_prefix = "mpact-riscv-cb68bd4a2cb80dea24d9760dc6397b5854ea41bd",
    url = "https://github.com/google/mpact-riscv/archive/cb68bd4a2cb80dea24d9760dc6397b5854ea41bd.tar.gz",
)

# Download only the single svdpi.h file.
http_file(
    name = "svdpi_h_file",
    downloaded_file_path = "svdpi.h",
    sha256 = "2528c8e529b66dd8e795c8a0fee326166cc51f7dee8fc6a0c6c930534fc780a6",
    urls = ["https://raw.githubusercontent.com/verilator/verilator/v5.028/include/vltstd/svdpi.h"],
)

load("@com_google_mpact-riscv//:repos.bzl", "mpact_riscv_repos")

mpact_riscv_repos()

load("@com_google_mpact-riscv//:dep_repos.bzl", "mpact_riscv_dep_repos")

mpact_riscv_dep_repos()

load("@com_google_mpact-riscv//:deps.bzl", "mpact_riscv_deps")

mpact_riscv_deps()

http_archive(
    name = "rules_python",
    sha256 = "9d04041ac92a0985e344235f5d946f71ac543f1b1565f2cdbc9a2aaee8adf55b",
    strip_prefix = "rules_python-0.26.0",
    url = "https://github.com/bazelbuild/rules_python/releases/download/0.26.0/rules_python-0.26.0.tar.gz",
)

load("@rules_python//python:repositories.bzl", "py_repositories", "python_register_toolchains")

py_repositories()

python_register_toolchains(
    name = "python3",
    python_version = "3.11",
)

http_file(
    name = "cc_static_library_external",
    downloaded_file_path = "cc_static_libarary.bzl",
    sha256 = "1287ce9f7e5fe31ad1b5937781531e4ab3f4656edabf650cca9ca720ceb31806",
    urls = ["https://raw.githubusercontent.com/project-oak/oak/fcceea755f0274d3a0eb7c0461b30af3dc28e40a/cc/build_defs.bzl"],
)
