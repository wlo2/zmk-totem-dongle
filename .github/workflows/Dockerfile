FROM zmkfirmware/zmk-build-arm:stable

ENV ZEPHYR_TOOLCHAIN_VARIANT=zephyr
WORKDIR /opt/zmk-env

# Fetch the ZMK fork and the projects in its west.yml. Keep the revision the
# same as in config/west.yml.
# (west init only takes a branch or tag, hence the separate checkout.)
RUN west init -m https://github.com/wlo2/zmk --mr feat/slow-split-advertising --mf app/west.yml . && \
    git -C zmk checkout --detach 69dc0f5616d2aa40061daf7ab6fa3569b4a67e68 && \
    west update --fetch-opt=--filter=tree:0

# Ensure Zephyr SDK paths are available
ENV ZEPHYR_BASE=/opt/zmk-env/zephyr
ENV CMAKE_PREFIX_PATH=${ZEPHYR_BASE}