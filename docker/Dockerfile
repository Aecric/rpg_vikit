# syntax=docker/dockerfile:1.6
ARG ROS_DISTRO=humble
FROM ros:${ROS_DISTRO}-perception AS builder

ARG ROS_DISTRO
ARG UBUNTU_CODENAME=jammy
ARG TARGETARCH
ARG BUILD_JOBS=4
ARG PACKAGE_VERSION=0.0.0

ENV DEBIAN_FRONTEND=noninteractive \
    LANG=C.UTF-8

RUN --mount=type=cache,target=/var/cache/apt,sharing=locked,id=vikit-apt-${TARGETARCH}-${UBUNTU_CODENAME} \
    --mount=type=cache,target=/var/lib/apt,sharing=locked,id=vikit-aptlib-${TARGETARCH}-${UBUNTU_CODENAME} \
    apt-get update && apt-get install -y --no-install-recommends \
      build-essential cmake dpkg-dev \
      libeigen3-dev libfmt-dev libopencv-dev \
      ros-${ROS_DISTRO}-sophus \
      ros-${ROS_DISTRO}-ament-cmake \
      ros-${ROS_DISTRO}-rclcpp \
      ros-${ROS_DISTRO}-rosidl-default-generators \
      ros-${ROS_DISTRO}-tf2 \
      ros-${ROS_DISTRO}-tf2-geometry-msgs \
      ros-${ROS_DISTRO}-tf2-ros \
      ros-${ROS_DISTRO}-visualization-msgs

WORKDIR /src/rpg_vikit
COPY . .

RUN set -eux; \
    cmake -S vikit_common -B /tmp/build-vikit-common \
      -DCMAKE_BUILD_TYPE=Release \
      -DBUILD_TESTING=OFF \
      -DCMAKE_INSTALL_PREFIX=/opt/ros/${ROS_DISTRO}; \
    cmake --build /tmp/build-vikit-common --parallel ${BUILD_JOBS}; \
    DESTDIR=/tmp/pkg-vikit-common cmake --install /tmp/build-vikit-common; \
    mkdir -p /tmp/pkg-vikit-common/DEBIAN; \
    ARCH="$(dpkg --print-architecture)"; \
    INSTALLED_SIZE="$(du -sk /tmp/pkg-vikit-common/opt | cut -f1)"; \
    printf 'Package: ros-%s-vikit-common\nVersion: %s-0%s\nArchitecture: %s\nMaintainer: Aecric <dev@livoxtech.com>\nInstalled-Size: %s\nDepends: libc6, libstdc++6, libeigen3-dev, libfmt-dev, libopencv-dev, ros-%s-sophus\nSection: misc\nPriority: optional\nDescription: Vikit common vision utilities for ROS 2\n' \
      "${ROS_DISTRO}" "${PACKAGE_VERSION}" "${UBUNTU_CODENAME}" "${ARCH}" "${INSTALLED_SIZE}" "${ROS_DISTRO}" \
      > /tmp/pkg-vikit-common/DEBIAN/control; \
    dpkg-deb --root-owner-group --build /tmp/pkg-vikit-common \
      "/tmp/ros-${ROS_DISTRO}-vikit-common_${PACKAGE_VERSION}-0${UBUNTU_CODENAME}_${ARCH}.deb"; \
    dpkg -i "/tmp/ros-${ROS_DISTRO}-vikit-common_${PACKAGE_VERSION}-0${UBUNTU_CODENAME}_${ARCH}.deb"

RUN /bin/bash -c 'set -ex; \
    source /opt/ros/${ROS_DISTRO}/setup.bash; \
    set -u; \
    sed -i -E "s|<version>[^<]*</version>|<version>${PACKAGE_VERSION}</version>|" vikit_ros/package.xml; \
    cmake -S vikit_ros -B /tmp/build-vikit-ros \
      -DCMAKE_BUILD_TYPE=Release \
      -DCMAKE_INSTALL_PREFIX=/opt/ros/${ROS_DISTRO}; \
    cmake --build /tmp/build-vikit-ros --parallel ${BUILD_JOBS}; \
    DESTDIR=/tmp/pkg-vikit-ros cmake --install /tmp/build-vikit-ros; \
    mkdir -p /tmp/pkg-vikit-ros/DEBIAN; \
    ARCH="$(dpkg --print-architecture)"; \
    INSTALLED_SIZE="$(du -sk /tmp/pkg-vikit-ros/opt | cut -f1)"; \
    printf "Package: ros-%s-vikit-ros\nVersion: %s-0%s\nArchitecture: %s\nMaintainer: Aecric <dev@livoxtech.com>\nInstalled-Size: %s\nDepends: ros-%s-vikit-common (= %s-0%s), ros-%s-rclcpp, ros-%s-tf2, ros-%s-tf2-geometry-msgs, ros-%s-tf2-ros, ros-%s-visualization-msgs\nSection: misc\nPriority: optional\nDescription: ROS 2 integration for Vikit\n" \
      "${ROS_DISTRO}" "${PACKAGE_VERSION}" "${UBUNTU_CODENAME}" "${ARCH}" "${INSTALLED_SIZE}" \
      "${ROS_DISTRO}" "${PACKAGE_VERSION}" "${UBUNTU_CODENAME}" "${ROS_DISTRO}" "${ROS_DISTRO}" "${ROS_DISTRO}" "${ROS_DISTRO}" "${ROS_DISTRO}" \
      > /tmp/pkg-vikit-ros/DEBIAN/control; \
    dpkg-deb --root-owner-group --build /tmp/pkg-vikit-ros \
      "/tmp/ros-${ROS_DISTRO}-vikit-ros_${PACKAGE_VERSION}-0${UBUNTU_CODENAME}_${ARCH}.deb"'

RUN mkdir -p /output && cp /tmp/ros-*.deb /output/ && ls -lh /output

FROM scratch AS export
COPY --from=builder /output/*.deb /
