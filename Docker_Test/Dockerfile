FROM ubuntu:22.04
ENV DEBIAN_FRONTEND=noninteractive
# ── Only what's needed to build ATF + U-Boot ─────────────────────
RUN apt-get update && apt-get install -y \
bc \
bison \
build-essential \
device-tree-compiler \
flex \
git \
libncurses-dev \
libssl-dev \
python3 \
python3-dev \
python3-pip \
python3-pyelftools \
python3-setuptools \
swig \
gcc-aarch64-linux-gnu \
&& rm -rf /var/lib/apt/lists/*
# ── Cross-compilation environment ────────────────────────────────
ENV CROSS_COMPILE=aarch64-linux-gnu-
ENV ARCH=arm64
# ── Pin the release tag for reproducibility ──────────────────────
ENV RELEASE_TAG=QPDS25.1_REL_GSRD_PR
# ── Clone ATF (U-Boot needs bl31.bin) ────────────────────────────
RUN git clone -b ${RELEASE_TAG} --depth 1 \
https://github.com/altera-opensource/arm-trusted-firmware \
/build/arm-trusted-firmware
# ── Clone U-Boot ─────────────────────────────────────────────────
RUN git clone -b ${RELEASE_TAG} --depth 1 \
https://github.com/altera-opensource/u-boot-socfpga \
/build/u-boot-socfpga
WORKDIR /build
RUN echo "export PS1='\[\033[01;35m\]uboot-build\[\033[00m\]:\w\$ '" >> /root/.bashrc
CMD ["/bin/bash"]