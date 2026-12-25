# GitLab Omnibus на РЕД ОС: пошаговый план
qvCBQpYqD2Y88bU

Dec 24, 2026 · @Mike\_Parkour

## Исходные решения и ограничения

**РЕД ОС нет в списке поддерживаемых GitLab систем.** Официально заявлены RHEL, AlmaLinux, Oracle Linux 8–10 и [совместимые с ними дистрибутивы](https://docs.gitlab.com/install/package/almalinux/). Совместимость РЕД ОС проверяется на практике, для прода это отдельный риск.

| Параметр | Выбор для стенда |
| --- | --- |
| Редакция | gitlab-ce, Omnibus, ветка 19.x ([19.6.4 от 15.12.2026](https://docs.gitlab.com/releases/patches/patch-release-gitlab-19-6-4-released)) |
| Адрес GitLab | https://gitlab.lab, IP 192.168.56.10 |
| Registry | https://gitlab.lab:5050 (тот же сертификат) |
| TLS | собственный учебный CA |
| Runner | отдельная маленькая ВМ (2 ядра, 4 ГБ) |

4 ядра и 8 ГБ для учёбы хватит, но это нижняя граница. Базовый минимум GitLab сейчас [8 vCPU и 16 ГБ](https://docs.gitlab.com/install/requirements/), а 8 ГБ допустимы как режим с ограниченной памятью. Для прода планируйте по базовому минимуму.

## 1. Виртуалка и ОС

Проверьте в Vagrantfile статический IP и ресурсы. Диск нужен от 50 ГБ: у многих box он маленький.

```ruby
config.vm.hostname = "gitlab.lab"
config.vm.network "private_network", ip: "192.168.56.10"
config.vm.provider "virtualbox" do |vb|
  vb.cpus = 4
  vb.memory = 8192
end
```

На ВМ:

```bash
cat /etc/os-release      # версия РЕД ОС
ldd --version            # версия glibc, нужна на шаге 3
df -h /                  # свободное место

sudo dnf upgrade -y && sudo reboot
# после перезагрузки
sudo hostnamectl set-hostname gitlab.lab
echo "192.168.56.10 gitlab.lab" | sudo tee -a /etc/hosts
sudo timedatectl set-timezone Europe/Moscow
sudo dnf install -y curl openssh-server perl policycoreutils openssl chrony firewalld
sudo systemctl enable --now sshd chronyd firewalld
```

На своём компьютере тоже добавьте строку `192.168.56.10 gitlab.lab` в hosts. Сделайте снапшот: `vagrant snapshot save clean-os`.

## 2. Сертификаты (до установки)

Let’s Encrypt для домена .lab не выдаст сертификат, поэтому создаём свой CA. Сертификаты кладём заранее, чтобы установка сразу прошла по HTTPS.

```bash
mkdir -p ~/ca && cd ~/ca && umask 077

openssl req -x509 -newkey rsa:4096 -nodes -days 1825 \
  -keyout ca.key -out ca.crt -subj "/CN=Lab Root CA" \
  -addext "basicConstraints=critical,CA:TRUE" \
  -addext "keyUsage=critical,keyCertSign,cRLSign"

openssl req -newkey rsa:2048 -nodes \
  -keyout gitlab.lab.key -out gitlab.lab.csr -subj "/CN=gitlab.lab"

printf "subjectAltName=DNS:gitlab.lab,IP:192.168.56.10\nextendedKeyUsage=serverAuth\n" > san.ext

openssl x509 -req -in gitlab.lab.csr -CA ca.crt -CAkey ca.key \
  -CAcreateserial -days 397 -extfile san.ext -out gitlab.lab.crt

sudo mkdir -p /etc/gitlab/ssl /etc/gitlab/trusted-certs
sudo chmod 755 /etc/gitlab
sudo cp gitlab.lab.crt gitlab.lab.key /etc/gitlab/ssl/
sudo chmod 600 /etc/gitlab/ssl/gitlab.lab.key
sudo cp ca.crt /etc/gitlab/trusted-certs/lab-ca.crt
sudo cp ca.crt /etc/pki/ca-trust/source/anchors/lab-ca.crt
sudo update-ca-trust
```

`ca.crt` импортируйте в доверенные на своём компьютере. `ca.key` унесите с сервера и храните отдельно.

## 3. Установка GitLab

Скрипт репозитория не знает РЕД ОС, поэтому ОС указываем вручную. Выберите `dist` по glibc из шага 1:

- glibc 2.34 и новее: `dist=9` (обычно РЕД ОС 8);
- glibc 2.28–2.33: `dist=8` (обычно РЕД ОС 7.3).

```bash
curl -fsSL https://packages.gitlab.com/install/repositories/gitlab/gitlab-ce/script.rpm.sh -o gitlab-repo.sh
less gitlab-repo.sh                      # посмотреть, что запускаете
sudo os=el dist=9 bash gitlab-repo.sh

sudo EXTERNAL_URL="https://gitlab.lab" dnf install -y gitlab-ce

sudo gitlab-ctl status
sudo cat /etc/gitlab/initial_root_password
sudo firewall-cmd --add-service=http --add-service=https --permanent && sudo firewall-cmd --reload
```

Войдите под `root` и сразу смените пароль. Файл с начальным паролем [удаляется при первом reconfigure после 24 часов](https://docs.gitlab.com/install/package/almalinux/).

Экономия памяти: добавьте в `/etc/gitlab/gitlab.rb` и выполните `sudo gitlab-ctl reconfigure`.

```ruby
puma['worker_processes'] = 2
sidekiq['concurrency'] = 10
postgresql['shared_buffers'] = '256MB'
prometheus_monitoring['enable'] = false   # только для стенда
```

Если dnf ругается на зависимости, не используйте `--nodeps`. Проверьте значение `dist`; если не помогло, запасные варианты: GitLab в Docker или отдельная ВМ на AlmaLinux 9.

## 4. Container Registry

Добавьте в `/etc/gitlab/gitlab.rb`:

```ruby
external_url 'https://gitlab.lab'
letsencrypt['enable'] = false
nginx['redirect_http_to_https'] = true
nginx['ssl_certificate']     = "/etc/gitlab/ssl/gitlab.lab.crt"
nginx['ssl_certificate_key'] = "/etc/gitlab/ssl/gitlab.lab.key"

registry_external_url 'https://gitlab.lab:5050'
registry_nginx['ssl_certificate']     = "/etc/gitlab/ssl/gitlab.lab.crt"
registry_nginx['ssl_certificate_key'] = "/etc/gitlab/ssl/gitlab.lab.key"
# путь хранения; для прода лучше отдельный диск
gitlab_rails['registry_path'] = "/var/opt/gitlab/gitlab-rails/shared/registry"
```

```bash
sudo gitlab-ctl reconfigure
sudo gitlab-ctl status registry
```

Вариант 2: Добавить недостающий тип gitlab_shell_t (если SELinux должен остаться в Enforcing)

Если отключать SELinux нельзя, можно вручную зарегистрировать недостающий контекст в политике:
1. Создайте файл модуля gitlab_shell_fix.te:bash
cat << 'EOF' > gitlab_shell_fix.te
module gitlab_shell_fix 1.0;

require {
    type ssh_home_t;
    attribute file_type;
}

type gitlab_shell_t, file_type;
EOF
Use code with caution.
2. Скомпилируйте и загрузите модуль в SELinux (если команды checkmodule нет, предварительно установите пакет policycoreutils-python-utils или checkpolicy):bash
checkmodule -M -m -o gitlab_shell_fix.mod gitlab_shell_fix.te
semodule_package -o gitlab_shell_fix.pp -m gitlab_shell_fix.mod
sudo semodule -i gitlab_shell_fix.pp
Use code with caution.
3. Запустите реконфигурацию заново:bash
sudo gitlab-ctl reconfigure
Проверка с машины, где есть Docker (нужны hosts и CA):

```bash
sudo mkdir -p /etc/docker/certs.d/gitlab.lab:5050
sudo cp ca.crt /etc/docker/certs.d/gitlab.lab:5050/ca.crt
docker login gitlab.lab:5050
docker pull alpine
docker tag alpine gitlab.lab:5050/<группа>/<проект>/alpine:test
docker push gitlab.lab:5050/<группа>/<проект>/alpine:test
```

После включения 2FA вместо пароля используйте токен с правами `read_registry` и `write_registry`.

**Очистка.** В новых установках 19.x registry по умолчанию [использует базу метаданных](https://docs.gitlab.com/administration/packages/container_registry_metadata_database/), и сборка мусора идёт автоматически. Старый `registry-garbage-collect` по cron не нужен. Настройте только политику очистки тегов: проект → Settings → Packages and registries.

## 5. Безопасность

### Файрвол

```bash
sudo firewall-cmd --permanent --add-service={ssh,http,https}
sudo firewall-cmd --permanent --add-port=5050/tcp
sudo firewall-cmd --reload
sudo firewall-cmd --list-all   # уберите всё лишнее
```

### SSH

Сначала убедитесь, что вход по ключу работает. Не закрывайте текущую сессию, пока не проверите новую. Пользователь `git` обязателен в AllowUsers, иначе сломается clone по SSH.

```bash
grep -i '^Include' /etc/ssh/sshd_config   # если пусто, впишите строки в начало sshd_config
sudo tee /etc/ssh/sshd_config.d/00-hardening.conf <<'EOF'
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
MaxAuthTries 3
X11Forwarding no
AllowUsers vagrant git
EOF
sudo sshd -t && sudo systemctl reload sshd
```

### SELinux

Не отключайте. Проверьте `getenforce` и при странных отказах смотрите `sudo ausearch -m avc -ts recent`. На РЕД ОС политики пакета могут встать не полностью.

### GitLab (Admin area → Settings)

- [ ] General → Sign-up restrictions: выключить регистрацию
- [ ] General → Sign-in restrictions: обязательная 2FA (сначала настройте её себе и сохраните recovery-коды)
- [ ] General → Sign-up restrictions: минимальная длина пароля 14
- [ ] General → Visibility: проекты и группы Private по умолчанию, уровень Public запретить
- [ ] General → Account and limit: уменьшить длительность сессии
- [ ] Network → User and IP rate limits: включить лимиты
- [ ] Network → Outbound requests: запретить webhooks в локальную сеть, нужные адреса добавить в allowlist
- [ ] Завести личного администратора, `root` оставить как аварийного

### Проекты и CI/CD

- [ ] Ветка main защищена, изменения только через merge request
- [ ] Секреты только в CI/CD Variables с флагами Masked и Protected
- [ ] Деплой-джобы только из защищённых веток и тегов
- [ ] Доступы по минимуму: разработчикам Developer, не Maintainer

### Проверка

```bash
sudo gitlab-rake gitlab:check SANITIZE=true
sudo ss -tlnp
```

## 6. Runner и проверка пайплайна

Runner ставьте на отдельную ВМ: джобы выполняют произвольный код и не должны жить рядом с GitLab. На ней пропишите `gitlab.lab` в hosts, добавьте `ca.crt` в системные доверенные и в `/etc/docker/certs.d/gitlab.lab:5050/`.

```bash
sudo dnf install -y docker-ce docker-ce-cli    # пакеты из репозитория РЕД ОС; если не найдены: dnf search docker
sudo systemctl enable --now docker
curl -fsSL https://packages.gitlab.com/install/repositories/runner/gitlab-runner/script.rpm.sh -o runner-repo.sh
sudo os=el dist=9 bash runner-repo.sh           # dist тот же, что на шаге 3
sudo dnf install -y gitlab-runner
```

Создайте runner в интерфейсе (Admin → CI/CD → Runners → Create), скопируйте токен `glrt-...`:

```bash
sudo gitlab-runner register --non-interactive \
  --url https://gitlab.lab --token glrt-XXXX \
  --executor docker --docker-image alpine:latest \
  --tls-ca-file /etc/pki/ca-trust/source/anchors/lab-ca.crt
```

В `/etc/gitlab-runner/config.toml`, секция `[runners.docker]`:

```toml
extra_hosts = ["gitlab.lab:192.168.56.10"]
volumes = ["/var/run/docker.sock:/var/run/docker.sock", "/cache"]
```

Доступ к docker.sock равен root на хосте runner. Это допустимо только на выделенной машине с доверенными проектами.

`.gitlab-ci.yml` для проверки (в проекте нужен Dockerfile):

```yaml
build:
  image: docker:cli
  script:
    - echo "$CI_REGISTRY_PASSWORD" | docker login -u "$CI_REGISTRY_USER" --password-stdin "$CI_REGISTRY"
    - docker build -t "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA" .
    - docker push "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA"
```

## 7. Бэкапы, обновления, переход в прод

### Бэкапы

```bash
sudo gitlab-backup create      # данные, включая локальный registry и его базу
sudo gitlab-ctl backup-etc     # gitlab.rb, секреты, сертификаты
```

`sudo crontab -e`:

```
0 2 * * * /opt/gitlab/bin/gitlab-backup create CRON=1
30 2 * * * /opt/gitlab/bin/gitlab-ctl backup-etc --delete-old-backups
```

В `gitlab.rb` задайте `gitlab_rails['backup_keep_time'] = 604800`. Копии уносите с сервера; архив `/etc/gitlab` храните отдельно от данных. Без `gitlab-secrets.json` восстановление будет неполным.

### Обновления

GitLab выпускает плановые патчи [дважды в месяц](https://docs.gitlab.com/releases/patches/patch-release-gitlab-19-6-3-released/). Чтобы общий `dnf upgrade` не обновил GitLab случайно, добавьте `exclude=gitlab-ce` в `/etc/yum.repos.d/gitlab_gitlab-ce.repo`. Обновляйте осознанно:

```bash
sudo gitlab-backup create
sudo dnf upgrade gitlab-ce --disableexcludes=all
```

Между версиями соблюдайте обязательные промежуточные остановки (upgrade path в документации).

### Перед продом

- [ ] Восстановление из бэкапа проверено на чистой ВМ с той же версией GitLab
- [ ] Решён вопрос поддержки РЕД ОС (или выбрана поддерживаемая ОС)
- [ ] 8 vCPU и 16 ГБ, отдельные диски для данных, registry и бэкапов
- [ ] Настоящий домен и сертификат (корпоративный CA или Let’s Encrypt)
- [ ] SMTP для писем и сброса паролей
- [ ] Доступ только из внутренней сети или VPN
- [ ] Мониторинг включён (не отключайте Prometheus без замены), настроены алерты на диск
- [ ] Подписка на security-релизы GitLab
