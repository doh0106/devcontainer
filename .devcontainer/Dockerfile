# ==============================================================================
# 베이스 이미지 및 전역 환경 변수 설정
# ==============================================================================
FROM ubuntu:24.04

ENV LANG=C.UTF-8 \
    LC_ALL=C.UTF-8

# 반복 사용을 피하기 위해 사용자 이름과 홈 디렉토리를 변수로 정의
ENV USERNAME=dh \
    USER_HOME=/home/dh

# uv와 같은 사용자 설치 도구를 위해 PATH 환경 변수 설정
ENV PATH=${USER_HOME}/.local/bin:${PATH}


# ==============================================================================
# 시스템 레벨 설정 (root 권한)
# ==============================================================================
# apt-packages.txt를 먼저 복사하여 빌드 캐시 효율성 증대
COPY .devcontainer/apt-packages.txt /tmp/apt-packages.txt

# 시스템 설정 및 모든 패키지 설치를 단일 RUN 레이어로 통합
RUN apt update && \
    # apt-packages.txt에 명시된 모든 패키지를 apt 명령어로 설치
    apt install -y --no-install-recommends \
        $(sed 's/#.*//' /tmp/apt-packages.txt | grep -vE '^\s*$' | tr '\n' ' ') && \
    # 개발용 사용자 생성 (기본 쉘을 zsh로 지정)
    useradd -m -s /bin/zsh -d ${USER_HOME} ${USERNAME} && \
    # 패스워드 없이 sudo 명령어 사용 권한 부여
    echo "${USERNAME} ALL=(ALL) NOPASSWD:ALL" >> /etc/sudoers && \
    # 작업 공간 디렉토리 생성 및 소유권 설정
    mkdir -p /workspaces && \
    chown -R ${USERNAME}:${USERNAME} /workspaces && \
    # 이미지 용량을 줄이기 위해 APT 캐시 및 임시 파일 정리
    rm -rf /var/lib/apt/lists/* && \
    rm /tmp/apt-packages.txt


# ==============================================================================
# 사용자 레벨 설정 (dh 사용자 권한)
# ==============================================================================
# .ssh 키 복사 시, --chown 플래그로 dh 사용자의 소유로 만듦
COPY --chown=${USERNAME}:${USERNAME} .devcontainer/.ssh ${USER_HOME}/.ssh
# SSH 키 파일 권한 설정 (id_rsa 파일이 있을 경우에만 실행하여 오류 방지)
RUN chmod 700 ${USER_HOME}/.ssh && \
    if [ -f "${USER_HOME}/.ssh/id_rsa" ]; then chmod 600 ${USER_HOME}/.ssh/id_rsa; fi

# 이후 명령어는 dh 사용자로 실행
USER ${USERNAME}
WORKDIR ${USER_HOME}

# 사용자 홈 디렉토리에 도구 설치 및 개인 설정 구성
RUN \
    # Python 패키지 매니저 'uv' 설치
    curl -LsSf https://astral.sh/uv/install.sh | sh && \
    \
    # Oh My Zsh 비대화형(unattended) 모드로 설치
    sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)" "" --unattended && \
    \
    # .zshrc에 uv alias 추가
    echo "alias pip='uv pip'" >> ${USER_HOME}/.zrc && \
    \
    # Git 및 Git LFS 사용자 전역 설정
    git config --global filter.lfs.required true && \
    git config --global filter.lfs.clean "git-lfs clean -- %f" && \
    git config --global filter.lfs.smudge "git-lfs smudge -- %f" && \
    git config --global filter.lfs.process "git-lfs filter-process" && \
    git config --global core.pager cat && \
    git config --global alias.st status && \
    git config --global alias.co checkout


# ==============================================================================
# 컨테이너 실행 설정
# ==============================================================================
# 기본 작업 디렉토리를 워크스페이스로 설정
WORKDIR /workspaces

# 컨테이너가 바로 종료되지 않도록 유지
CMD ["tail", "-f", "/dev/null"]