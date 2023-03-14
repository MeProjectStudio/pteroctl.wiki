You need curl to be installed on the system.

To install latest version of pteroctl you can run following commands:

```commandline
export PTEROCTL_VERSION=$(curl --silent "https://api.github.com/repos/MeProjectStudio/pteroctl/releases/latest" | grep '"tag_name":' | sed -E 's/.*"([^"]+)".*/\1/' | cut -c2-)
curl -L https://github.com/MeProjectStudio/pteroctl/releases/download/${PTEROCTL_VERSION}/pteroctl_linux_glibc_amd64 --output pteroctl
chmod +x pteroctl
```

You can replace `PTEROCTL_VERSION` with appropriate tag to get specific version of pteroctl.

## Gitlab CI/CD job example (alpine)
This job expects pteroctl.json to be availbe as File variable in CI/CD

```yaml
deploy-client:
  image: instrumentisto/rsync-ssh:alpine
  stage: deploy
  before_script: |
    apk add curl --no-cache
    export PTEROCTL_VERSION=$(curl --silent "https://api.github.com/repos/MeProjectStudio/pteroctl/releases/latest" | grep '"tag_name":' | sed -E 's/.*"([^"]+)".*/\1/' | cut -c2-)
    curl -L https://github.com/MeProjectStudio/pteroctl/releases/download/${PTEROCTL_VERSION}/pteroctl_linux_glibc_amd64 --output pteroctl
    chmod +x pteroctl
    cp "${PTEROCTL_CONFIG}" pteroctl.json
  script: |
    pteroctl upload -s 45f3349b build/libs/plugin.jar plugins/
  tags:
    - docker
    - linux

```