FROM zmkfirmware/zmk-build-arm:stable

ENV ZEPHYR_TOOLCHAIN_VARIANT=zephyr
WORKDIR /opt/zmk-env

# Fetch the ZMK fork and the projects in its west.yml. Keep the revision the
# same as in config/west.yml.
# (west init only takes a branch or tag, hence the separate checkout.)
RUN west init -m https://github.com/wlo2/zmk --mr totem-dongle-battery --mf app/west.yml . && \
    git -C zmk checkout --detach 7866ee5021107dd47e629564bd5f4f3f5d89f0b5 && \
    west update --fetch-opt=--filter=tree:0

# Ensure Zephyr SDK paths are available
ENV ZEPHYR_BASE=/opt/zmk-env/zephyr
ENV CMAKE_PREFIX_PATH=${ZEPHYR_BASE}