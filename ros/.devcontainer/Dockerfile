# Taken from this repository: https://github.com/osrf/docker_images/tree/master/ros/lyrical/ubuntu/resolute

# This is an auto generated Dockerfile for ros:ros-core
# generated from docker_images_ros2/create_ros_core_image.Dockerfile.em
FROM ubuntu:resolute

# setup timezone
RUN echo 'Etc/UTC' > /etc/timezone && \
    ln -s /usr/share/zoneinfo/Etc/UTC /etc/localtime && \
    apt-get update && \
    apt-get install -q -y --no-install-recommends tzdata && \
    rm -rf /var/lib/apt/lists/*

# install packages
RUN apt-get update && apt-get install -q -y --no-install-recommends \
    ca-certificates \
    curl \
    dirmngr \
    gnupg2 \
    && rm -rf /var/lib/apt/lists/*


# Setup ROS Apt sources
RUN curl -L -s -f -o /tmp/ros2-apt-source.deb https://github.com/ros-infrastructure/ros-apt-source/releases/download/1.2.0/ros2-apt-source_1.2.0.resolute_all.deb \
    && echo "a275b9b819874e745a928e83e39c429fa4d607159285c4ef3ebcf75afa732ee3 */tmp/ros2-apt-source.deb" | sha256sum --strict --check \
    && apt-get update \
    && apt-get install /tmp/ros2-apt-source.deb \
    && rm -f /tmp/ros2-apt-source.deb \
    && rm -rf /var/lib/apt/lists/*

# setup environment
ENV LANG=C.UTF-8
ENV LC_ALL=C.UTF-8
# For rviz2 in a Wayland session
ENV QT_QPA_PLATFORM=xcb

ENV ROS_DISTRO=lyrical

# install ros2 packages (and git to remove gitlens error)
RUN apt-get update && apt-get install -y --no-install-recommends \
    ros-lyrical-desktop \
    ros-lyrical-xacro \
    ros-lyrical-joint-state-publisher-gui \
    ros-lyrical-ros-gz \
    python3-rosdep \
    python3-colcon-common-extensions \
    git \
    clang \
    build-essential \
    && rm -rf /var/lib/apt/lists/*

# Since rosdep just installed, need to initialize first before usage
RUN rosdep init

# setup entrypoint
COPY ./ros_entrypoint.sh /

ENTRYPOINT ["/ros_entrypoint.sh"]
CMD ["bash"]
