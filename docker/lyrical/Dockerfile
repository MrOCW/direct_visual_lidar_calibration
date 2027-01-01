FROM ros:lyrical-ros-base

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update \
  && apt-get install -y --no-install-recommends \
    build-essential \
    cmake \
    git \
    libeigen3-dev \
    libgl-dev \
    libglfw3-dev \
    libglm-dev \
    libjpeg-dev \
    libpng-dev \
    python3-colcon-common-extensions \
    python3-rosdep \
  && rm -rf /var/lib/apt/lists/*

WORKDIR /root
RUN git clone --branch v1.1.3 --depth 1 --recurse-submodules --shallow-submodules \
    https://github.com/koide3/iridescence.git \
  && cmake -S iridescence -B iridescence/build \
    -DCMAKE_BUILD_TYPE=Release \
    -DBUILD_SHARED_LIBS=ON \
    -DBUILD_EXAMPLES=OFF \
    -DBUILD_PYTHON_BINDINGS=OFF \
    -DBUILD_EXT_TESTS=OFF \
    -DBUILD_WITH_MARCH_NATIVE=OFF \
  && cmake --build iridescence/build --parallel "$(nproc)" \
  && cmake --install iridescence/build \
  && ldconfig \
  && rm -rf /root/iridescence

COPY . /root/ros2_ws/src/direct_visual_lidar_calibration

WORKDIR /root/ros2_ws

RUN apt-get update \
  && (rosdep init || true) \
  && rosdep update --rosdistro lyrical \
  && rosdep install --from-paths src --ignore-src --rosdistro lyrical -r -y \
  && rm -rf /var/lib/apt/lists/*

RUN /bin/bash -c "source /opt/ros/lyrical/setup.bash && colcon build --cmake-args -DCMAKE_BUILD_TYPE=Release"

RUN printf '#!/bin/bash\nset -e\nsource /opt/ros/lyrical/setup.bash\nsource /root/ros2_ws/install/setup.bash\nexec "$@"\n' \
    > /ros_entrypoint.sh \
  && chmod a+x /ros_entrypoint.sh

WORKDIR /root/ros2_ws/src/direct_visual_lidar_calibration

ENTRYPOINT ["/ros_entrypoint.sh"]
CMD ["bash"]
