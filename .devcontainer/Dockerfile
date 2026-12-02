FROM ruby:3.3.4

RUN echo 'Acquire::Retries "100";' > /etc/apt/apt.conf.d/99custom \
  && DEBIAN_FRONTEND=noninteractive apt-get update -qq \
  && DEBIAN_FRONTEND=noninteractive apt-get upgrade -qq \
  && DEBIAN_FRONTEND=noninteractive apt-get clean -qq \
  && rm -rf /var/lib/apt/lists/*
RUN DEBIAN_FRONTEND=noninteractive apt-get update -qq \
  && DEBIAN_FRONTEND=noninteractive apt-get install -q -y build-essential git gnupg2 less sudo \
  && DEBIAN_FRONTEND=noninteractive apt-get clean -qq \
  && rm -rf /var/lib/apt/lists/*



ARG USERNAME=mcartoixa
ARG USER_UID=1000
ARG USER_GID=$USER_UID
RUN addgroup --gid $USER_GID $USERNAME \
  && adduser --uid $USER_UID --gid $USER_GID --disabled-password --gecos '' $USERNAME \
  && adduser $USERNAME sudo \
  && echo '%sudo ALL=(ALL) NOPASSWD:ALL' >> /etc/sudoers

USER $USERNAME
ENV BUNDLE_APP_CONFIG=.bundle
RUN echo "PS1='\${debian_chroot:+(\$debian_chroot)}🐳 \[\\\\033[1;32m\]\u\[\\\\033[0m\]:\[\\\\033[1;34m\]\w\[\\\\033[0m\]|\[\\\\033[38;5;197m\] v\$(ruby --version | awk \"{ print \\\$2 }\")\[\\\\033[0m\]\$\[\\\\033[40;36m\]\$(git rev-parse --abbrev-ref HEAD 2>/dev/null)\[\\\\033[0m\]> '" >> ~/.bashrc \
  && mkdir -p ~/mnt ~/src
WORKDIR /home/$USERNAME/mnt


EXPOSE 4000
CMD ["/bin/sh"]
