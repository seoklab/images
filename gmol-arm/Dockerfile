# gmol-arm: aarch64 (GH200) variant of boltz-playground for KISTI hangang,
# with the HPE Slingshot 11 user-space stack (libcxi + libfabric CXI provider
# + aws-ofi-nccl) built in, so NCCL can use Slingshot without host injection.
#
# Component versions are pinned to what hangang runs (SHS 14.0.1,
# libfabric 2.3.1, SLES 15 SP6 aarch64). Bump them together with the host.
FROM nvidia/cuda:13.1.1-cudnn-devel-ubuntu24.04

ARG TARGETARCH
ARG SHS_BRANCH=release/shs-14.0.1
ARG LIBFABRIC_VERSION=2.3.1
ARG AWS_OFI_NCCL_VERSION=1.22.0
ARG SLINGSHOT_PREFIX=/opt/slingshot

ENV LANGUAGE=en_US.UTF-8 LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8 TZ=Asia/Seoul

RUN export DEBIAN_FRONTEND=noninteractive; apt-get update && \
    apt-get install -y ca-certificates && update-ca-certificates
# Same package set as boltz-playground, minus gcc-multilib (not available on arm64).
RUN export DEBIAN_FRONTEND=noninteractive; /bin/yes | unminimize && \
    apt-get update && apt-get upgrade -y && apt-get autoremove --purge -y && \
    apt-get install -y ubuntu-minimal ubuntu-standard ubuntu-server-minimal ubuntu-server \
    build-essential gfortran gdb valgrind cmake python3 python3-pip \
    linux-tools-common linux-tools-generic tcsh csh php-cli \
    lm-sensors libboost-all-dev libcgicc3 libgdbm-dev libgoogle-perftools4 \
    libjemalloc2 libjsoncpp25 libomp5 libqt5core5a libswitch-perl libsz2 \
    libglu1-mesa libgl1 net-tools r-base-core zsh gh nvtop parallel lbzip2 pv rsync

RUN sed -i -e 's/# en_US.UTF-8 UTF-8/en_US.UTF-8 UTF-8/' /etc/locale.gen && \
    dpkg-reconfigure -f noninteractive locales && \
    update-locale LANG=en_US.UTF-8

RUN ln -sf /usr/share/zoneinfo/Asia/Seoul /etc/localtime && \
    dpkg-reconfigure -f noninteractive tzdata && \
    chmod -x /etc/update-motd.d/*reboot*

# ---------------------------------------------------------------------------
# Slingshot user-space stack -> ${SLINGSHOT_PREFIX}
# ---------------------------------------------------------------------------
RUN export DEBIAN_FRONTEND=noninteractive; apt-get update && \
    apt-get install -y git autoconf automake libtool pkg-config \
    libconfig-dev libuv1-dev libfuse-dev libyaml-dev libnl-3-dev libnl-route-3-dev \
    libnuma-dev libsensors-dev libcurl4-openssl-dev libjson-c-dev libhwloc-dev

# libcxi: expects the Cassini and CXI driver headers as sibling checkouts.
RUN mkdir -p /tmp/shs && cd /tmp/shs && \
    git clone --depth 1 -b ${SHS_BRANCH} https://github.com/HewlettPackard/shs-cassini-headers.git cassini-headers && \
    git clone --depth 1 -b ${SHS_BRANCH} https://github.com/HewlettPackard/shs-cxi-driver.git cxi-driver && \
    git clone --depth 1 -b ${SHS_BRANCH} https://github.com/HewlettPackard/shs-libcxi.git libcxi && \
    mkdir -p cassini-headers/install && ln -s ../include cassini-headers/install/include && \
    ln -s ../share cassini-headers/install/share && \
    mkdir -p ${SLINGSHOT_PREFIX}/include ${SLINGSHOT_PREFIX}/share && \
    cp -r cassini-headers/include/. ${SLINGSHOT_PREFIX}/include/ && \
    cp -r cassini-headers/share/. ${SLINGSHOT_PREFIX}/share/ && \
    cp -r cxi-driver/include/. ${SLINGSHOT_PREFIX}/include/ && \
    cd libcxi && ./autogen.sh && \
    ./configure --prefix=${SLINGSHOT_PREFIX} --with-cuda=/usr/local/cuda \
        --with-udevrulesdir=${SLINGSHOT_PREFIX}/lib/udev/rules.d \
        --with-systemdsystemunitdir=${SLINGSHOT_PREFIX}/lib/systemd/system && \
    make -j"$(nproc)" && make install && \
    cd / && rm -rf /tmp/shs

# libfabric with the CXI provider (matches host libfabric 2.3.1).
RUN mkdir -p /tmp/ofi && cd /tmp/ofi && \
    curl -fsSL https://github.com/ofiwg/libfabric/releases/download/v${LIBFABRIC_VERSION}/libfabric-${LIBFABRIC_VERSION}.tar.bz2 | tar xj && \
    cd libfabric-${LIBFABRIC_VERSION} && \
    ./configure --prefix=${SLINGSHOT_PREFIX} \
        CPPFLAGS="-I${SLINGSHOT_PREFIX}/include" LDFLAGS="-L${SLINGSHOT_PREFIX}/lib" \
        --enable-cxi=${SLINGSHOT_PREFIX} \
        --with-cassini-headers=${SLINGSHOT_PREFIX} --with-cxi-uapi-headers=${SLINGSHOT_PREFIX} \
        --with-cuda=/usr/local/cuda --enable-cuda-dlopen \
        --enable-shm --enable-tcp --enable-rxm \
        --disable-verbs --disable-efa --disable-psm3 --disable-opx && \
    grep -q '^#define HAVE_CXI 1' config.h && \
    make -j"$(nproc)" && make install && \
    cd / && rm -rf /tmp/ofi

# aws-ofi-nccl: NCCL net plugin over libfabric. Only libnccl-net-ofi.so is
# installed (no generic libnccl-net.so), so NCCL uses it only when asked
# (NCCL_NET_PLUGIN=ofi). Single-node jobs without a Slingshot VNI stay unaffected.
RUN mkdir -p /tmp/nccl-ofi && cd /tmp/nccl-ofi && \
    curl -fsSL https://github.com/aws/aws-ofi-nccl/releases/download/v${AWS_OFI_NCCL_VERSION}/aws-ofi-nccl-${AWS_OFI_NCCL_VERSION}.tar.gz | tar xz && \
    cd aws-ofi-nccl-${AWS_OFI_NCCL_VERSION} && \
    ./configure --prefix=${SLINGSHOT_PREFIX} \
        --with-libfabric=${SLINGSHOT_PREFIX} --with-cuda=/usr/local/cuda \
        --enable-platform-aws=no --disable-tests --disable-nccl-net-library && \
    make -j"$(nproc)" && make install && \
    test -f ${SLINGSHOT_PREFIX}/lib/libnccl-net-ofi.so && \
    cd / && rm -rf /tmp/nccl-ofi

RUN echo "${SLINGSHOT_PREFIX}/lib" > /etc/ld.so.conf.d/00-slingshot.conf && ldconfig
ENV PATH=${SLINGSHOT_PREFIX}/bin:$PATH

COPY --from=ghcr.io/astral-sh/uv:latest /uv /uvx /usr/local/bin/

# miniforge (includes mamba)
RUN curl -L -o Miniforge3.sh "https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-Linux-$(uname -m).sh" && \
    bash Miniforge3.sh -b -p /opt/miniforge && \
    rm Miniforge3.sh && \
    /opt/miniforge/bin/conda init zsh && \
    /opt/miniforge/bin/conda init bash

ENV PATH=/opt/miniforge/bin:$PATH

# kubectl
RUN curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/${TARGETARCH:-arm64}/kubectl" && \
    install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl && \
    rm -f kubectl

COPY shared/etc/ /etc/
RUN chmod 660 /etc/sudoers.d/*
RUN useradd -u 500 -ms /bin/zsh -p '' seoklab

RUN apt-get update && apt-get upgrade -y && apt-get autoremove --purge -y

ENV XDG_CACHE_HOME=/home/seoklab/output/.cache NETRC=/home/seoklab/output/.netrc XDG_CONFIG_HOME=/home/seoklab/output/.config

USER seoklab
WORKDIR /home/seoklab
ENTRYPOINT [ "/bin/zsh", "-il" ]
