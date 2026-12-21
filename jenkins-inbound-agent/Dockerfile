FROM jenkins/inbound-agent:alpine-jdk25

USER root

ARG TARGETARCH

ARG VAULT_VERSION=1.21.4
ARG PACKER_VERSION=1.16.3
ARG TERRAFORM_1_VERSION=1.17.3
ARG KUBECTL_VERSION=1.38.0
ARG HELM_VERSION=4.3.3
ARG ANSIBLE_VERSION=11.13.0
ARG C3X_VERSION=0.3.21
ARG COSIGN_VERSION=2.6.6
ARG SENTRY_CLI_VERSION=2.58.6
ARG CHECKOV_VERSION=3.4.15
ARG VAULT_CRD_RENDERER_VERSION=1.0.10
ARG PIP_HVAC_VERSION=2.4.0
ARG KYVERNO_CLI_VERSION=1.20.0
ARG NIXOS_CHANNEL=nixos-25.11
ARG TENV_VERSION=4.16.9

ENV PIP_BREAK_SYSTEM_PACKAGES=1

ENV NIXPKGS_ALLOW_UNFREE=1

RUN mkdir -p /etc/nix && echo "sandbox = false" >> /etc/nix/nix.conf
RUN echo "filter-syscalls = false" >> /etc/nix/nix.conf

RUN set -eux; \
    apk upgrade --no-cache && \
    apk add --no-cache \
        curl \
        ca-certificates \
        gnupg \
        openssh \
        git \
        unzip \
        tar \
        libffi-dev \
        jq \
        yq \
        xxd \
        xz \
        python3 \
        py3-pip \
        aws-cli \
        gcompat \
        bash \
        findutils \
        coreutils \
        postgresql-client && \
    apk add --no-cache \
        --repository="https://dl-cdn.alpinelinux.org/alpine/edge/main" \
        --repository="https://dl-cdn.alpinelinux.org/alpine/edge/community" \
        nix && \
    rm -rf /var/cache/apk/*

RUN set -eux; \
  ARCH="$(uname -m | sed 's/x86_64/amd64/;s/aarch64/arm64/')"; \
  case "${ARCH}" in \
  arm64) \
  VAULT_DOWNLOAD_URL="https://releases.hashicorp.com/vault/${VAULT_VERSION}/vault_${VAULT_VERSION}_linux_arm64.zip"; \
  PACKER_DOWNLOAD_URL="https://releases.hashicorp.com/packer/${PACKER_VERSION}/packer_${PACKER_VERSION}_linux_arm64.zip"; \
  KUBECTL_DOWNLOAD_URL="https://dl.k8s.io/release/v${KUBECTL_VERSION}/bin/linux/arm64/kubectl"; \
  HELM_DOWNLOAD_URL="https://get.helm.sh/helm-v${HELM_VERSION}-linux-arm64.tar.gz"; \
  C3X_DOWNLOAD_URL="https://github.com/c3xdev/c3x/releases/download/v${C3X_VERSION}"; \
  COSIGN_DOWNLOAD_URL="https://github.com/sigstore/cosign/releases/download/v${COSIGN_VERSION}/cosign-linux-arm64"; \
  SENTRY_DOWNLOAD_URL="https://release-registry.services.sentry.io/apps/sentry-cli/${SENTRY_CLI_VERSION}?response=download&arch=aarch64&platform=Linux&package=sentry-cli"; \
  SENTRY_HASHSUM=$(curl "https://release-registry.services.sentry.io/apps/sentry-cli/${SENTRY_CLI_VERSION}" | jq -r '.files."sentry-cli-Linux-aarch64".checksums."sha256-hex"');\
  KYVERNO_CLI_DOWNLOAD_URL="https://github.com/kyverno/kyverno/releases/download/v${KYVERNO_CLI_VERSION}/kyverno-cli_v${KYVERNO_CLI_VERSION}_linux_arm64.tar.gz"; \
  TENV_DOWNLOAD_URL="https://github.com/tofuutils/tenv/releases/download/v${TENV_VERSION}/tenv_v${TENV_VERSION}_Linux_arm64.tar.gz" \
  ;; \
  amd64) \
  VAULT_DOWNLOAD_URL="https://releases.hashicorp.com/vault/${VAULT_VERSION}/vault_${VAULT_VERSION}_linux_amd64.zip"; \
  PACKER_DOWNLOAD_URL="https://releases.hashicorp.com/packer/${PACKER_VERSION}/packer_${PACKER_VERSION}_linux_amd64.zip"; \
  KUBECTL_DOWNLOAD_URL="https://dl.k8s.io/release/v${KUBECTL_VERSION}/bin/linux/amd64/kubectl"; \
  HELM_DOWNLOAD_URL="https://get.helm.sh/helm-v${HELM_VERSION}-linux-amd64.tar.gz"; \
  C3X_DOWNLOAD_URL="https://github.com/c3xdev/c3x/releases/download/v${C3X_VERSION}"; \
  COSIGN_DOWNLOAD_URL="https://github.com/sigstore/cosign/releases/download/v${COSIGN_VERSION}/cosign-linux-amd64"; \
  SENTRY_DOWNLOAD_URL="https://release-registry.services.sentry.io/apps/sentry-cli/${SENTRY_CLI_VERSION}?response=download&arch=x86_64&platform=Linux&package=sentry-cli"; \
  SENTRY_HASHSUM=$(curl "https://release-registry.services.sentry.io/apps/sentry-cli/${SENTRY_CLI_VERSION}" | jq -r '.files."sentry-cli-Linux-x86_64".checksums."sha256-hex"');\
  KYVERNO_CLI_DOWNLOAD_URL="https://github.com/kyverno/kyverno/releases/download/v${KYVERNO_CLI_VERSION}/kyverno-cli_v${KYVERNO_CLI_VERSION}_linux_x86_64.tar.gz" \
  TENV_DOWNLOAD_URL="https://github.com/tofuutils/tenv/releases/download/v${TENV_VERSION}/tenv_v${TENV_VERSION}_Linux_x86_64.tar.gz" \
  ;; \
  *) \
  echo "Unsupported arch: ${ARCH}"; \
  exit 1; \
  ;; \
  esac; \
  #### install boto3, checkov, ansible, hvac and pre-commit. Pin setuptools for distutils Ansible issue
  pip3 install --no-cache-dir -U "setuptools<81" boto3 checkov==${CHECKOV_VERSION} ansible==${ANSIBLE_VERSION} hvac==${PIP_HVAC_VERSION} pre-commit jc; \
  #### install vault
  _vault_tmp_dir=$(mktemp -d) && cd "${_vault_tmp_dir}"; \
  curl -L "${VAULT_DOWNLOAD_URL}" -o "${_vault_tmp_dir}/vault.zip"; \
  unzip "${_vault_tmp_dir}/vault.zip" && mv "${_vault_tmp_dir}/vault" /usr/bin && cd ;\
  rm -rf "${_vault_tmp_dir}"; \
  #### install packer
  _packer_tmp_dir=$(mktemp -d) && cd "${_packer_tmp_dir}"; \
  curl -L "${PACKER_DOWNLOAD_URL}" -o "${_packer_tmp_dir}/packer.zip"; \
  unzip "${_packer_tmp_dir}/packer.zip" && mv packer /usr/bin && cd ; \
  rm -rf "${_packer_tmp_dir}"; \
  #### install kubectl
  curl -L "${KUBECTL_DOWNLOAD_URL}" -o "kubectl"; \
  chmod +x kubectl && mv kubectl /usr/bin; \
  #### install helm
  HELM_FOLDER="linux-${ARCH}"; \
  _helm_tmp_dir=$(mktemp -d) && cd "${_helm_tmp_dir}"; \
  curl -L "${HELM_DOWNLOAD_URL}" -o "${_helm_tmp_dir}/helm.tar.gz"; \
  tar -xvzf "${_helm_tmp_dir}/helm.tar.gz" && chmod +x "${_helm_tmp_dir}/${HELM_FOLDER}/helm" && mv "${_helm_tmp_dir}/${HELM_FOLDER}/helm" /usr/bin; \
  cd && rm -rf "${_helm_tmp_dir}"; \
  #### install c3x
  C3X_DOWNLOAD_FILE="c3x_${C3X_VERSION}_linux_${ARCH}"; \
  curl -L -f "${C3X_DOWNLOAD_URL}/${C3X_DOWNLOAD_FILE}.tar.gz" -o "${C3X_DOWNLOAD_FILE}.tar.gz"; \
  curl -L -f "${C3X_DOWNLOAD_URL}/checksums.txt" -o "${C3X_DOWNLOAD_FILE}.tar.gz.sha256"; \
  sha256sum --ignore-missing -c "${C3X_DOWNLOAD_FILE}.tar.gz.sha256"; \
  tar xf "${C3X_DOWNLOAD_FILE}.tar.gz" -C /tmp/; \
  rm "${C3X_DOWNLOAD_FILE}.tar.gz" "${C3X_DOWNLOAD_FILE}.tar.gz.sha256"; \
  mv /tmp/c3x /usr/local/bin/c3x; \
  chmod +x /usr/local/bin/c3x; \
  #### install sentry-cli
  curl -L "${SENTRY_DOWNLOAD_URL}" -o sentry-cli; \
  echo "${SENTRY_HASHSUM}  sentry-cli" | sha256sum -c; \
  mv sentry-cli /usr/local/bin/sentry-cli; \
  chmod +x /usr/local/bin/sentry-cli; \
  #### install cosign
  curl -L "${COSIGN_DOWNLOAD_URL}" -o cosign; \
  chmod +x cosign; \
  mv cosign /usr/bin/cosign; \
  #### install tenv
  _tenv_tmp_dir=$(mktemp -d) && cd "${_tenv_tmp_dir}"; \
  curl -L "${TENV_DOWNLOAD_URL}" -o "tenv.tar.gz"; \
  tar -xvzf "tenv.tar.gz" && chmod +x "tenv" && mv "tenv" /usr/bin; \
  cd && rm -rf "${_tenv_tmp_dir}"; \
  #### install kyverno cli
  _kyverno_cli_tmp_dir=$(mktemp -d) && cd "${_kyverno_cli_tmp_dir}"; \
  curl -L "${KYVERNO_CLI_DOWNLOAD_URL}" -o "${_kyverno_cli_tmp_dir}/kyverno_cli.tar.gz"; \
  tar xzf "${_kyverno_cli_tmp_dir}/kyverno_cli.tar.gz"; \
  mv "${_kyverno_cli_tmp_dir}/kyverno" /usr/local/bin; \
  chmod +x /usr/local/bin/kyverno; \
  rm -rf "${_kyverno_cli_tmp_dir}"; \
  #### nix installation permissions
  mkdir -p /nix/var/nix/profiles /nix/var/nix/gcroots /nix/var/nix/db; \
  chown -R jenkins:jenkins /nix;

COPY --chown=jenkins:jenkins jenkins-inbound-agent/bin/check-default-namespace.sh /usr/bin/

USER jenkins

#### install helm diff
RUN curl -sL https://github.com/databus23.gpg | gpg --dearmor > /tmp/helm-diff.gpg && \
    helm version && gpg --version && \
    helm plugin install https://github.com/databus23/helm-diff/releases/latest/download/helm-diff-linux-${TARGETARCH}.tgz --keyring /tmp/helm-diff.gpg && \
    rm /tmp/helm-diff.gpg && \
    helm diff version

#### install helm vault-crd postrenderer plugin
RUN helm plugin install --verify=false https://github.com/DaspawnW/vault-crd-helm-renderer && \
  cd /tmp && helm create test-chart && \
  VAULT_ADDR='http://localhost' VAULT_TOKEN='asdasd' helm template test-chart \
    --post-renderer "vault-crd-helm-renderer" && \
  rm -rf /tmp/test-chart

#### install helm kustomize postrender plugin
RUN wget https://github.com/camaeel/helm-kustomize-plugin/raw/refs/heads/master/helm-kustomize-plugin.gpg && \
  helm plugin install --keyring helm-kustomize-plugin.gpg oci://ghcr.io/camaeel/helm-kustomize-plugin/kustomize:latest && \
  rm helm-kustomize-plugin.gpg && \
  cd /tmp && helm create test-chart && \
  mkdir -p /tmp/test/kustomization && echo -e 'apiVersion: kustomize.config.k8s.io/v1beta1\nkind: Kustomization\nresources:\n- base.yaml' > /tmp/test/kustomization/kustomization.yaml && \
  cat /tmp/test/kustomization/kustomization.yaml && \
  helm template test-chart --debug --post-renderer "kustomize" --post-renderer-args "/tmp/test/kustomization" && \
  rm -rf /tmp/test-chart /tmp/test/kustomization


#### nix setup
ENV PATH="/home/jenkins/.nix-profile/bin:$PATH"
ENV NIX_PROFILES="/nix/var/nix/profiles/default /home/jenkins/.nix-profile"
ENV NIX_SSL_CERT_FILE="/etc/ssl/certs/ca-certificates.crt"
ENV XDG_DATA_DIRS="/home/jenkins/.nix-profile/share:/nix/var/nix/profiles/default/share"

RUN nix-channel --add https://nixos.org/channels/${NIXOS_CHANNEL} nixpkgs && \
    nix-channel --update

#### install terraform with tenv
RUN tenv tf install ${TERRAFORM_1_VERSION} \
  && tenv tf use ${TERRAFORM_1_VERSION}
ENV PATH="/home/jenkins/.tenv/Terraform/${TERRAFORM_1_VERSION}:$PATH"

#### test CLIs
RUN kubectl version --client && \
  helm version && \
  packer version && \
  vault version && \
  c3x --version && \
  cosign version && \
  sentry-cli --version && \
  kyverno version && \
  checkov --version && \
  ansible --version && \
  nix --version && \
  aws --version && \
  tenv --version && \
  terraform -version
