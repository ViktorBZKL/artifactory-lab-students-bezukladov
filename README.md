# Отчет

## task01-run
```
$ docker compose up -d
[+] Running 19/19
 ✔ artifactory Pulled                                                                                 186.3s
   ✔ 67ed6ac68c7a Pull complete                                                                         5.1s
   ✔ a016638a05ab Pull complete                                                                         5.2s
   ✔ 4f4fb700ef54 Pull complete                                                                         5.2s
   ✔ 03a93f61d5bc Pull complete                                                                         5.2s
   ✔ bfc6e5f6009f Pull complete                                                                         5.6s
   ✔ 26a8f088c268 Pull complete                                                                         5.7s
   ✔ bb8a18597d0f Pull complete                                                                         5.7s
   ✔ 25bba7788f4f Pull complete                                                                         5.7s
   ✔ 8d5cb9b58f57 Pull complete                                                                         5.7s
   ✔ 7b4ff975677c Pull complete                                                                         5.7s
   ✔ 87126bef2d60 Pull complete                                                                         5.8s
   ✔ 212f0ec9b067 Pull complete                                                                         5.9s
   ✔ 0aab46daad8b Pull complete                                                                        46.9s
   ✔ 800e54f99bc8 Pull complete                                                                       182.5s
   ✔ ca2388ea23e9 Pull complete                                                                       183.0s
   ✔ 72a7b0c3cfe1 Pull complete                                                                       183.1s
```

```
$ docker compose ps
NAME                   IMAGE                                                   COMMAND                  SERVICE       CREATED          STATUS                             PORTS
artifactory            releases-docker.jfrog.io/jfrog/artifactory-oss:latest   "/usr/local/bin/fips…"   artifactory   31 seconds ago   Up 24 seconds (health: starting)   0.0.0.0:8081-8082->8081-8082/tcp
artifactory-postgres   postgres:16-alpine                                      "docker-entrypoint.s…"   postgres      35 seconds ago   Up 30 seconds (healthy)            5432/tcp
```

## task02-health
```
$ curl http://localhost:8082/router/api/v1/system/health
{
        "router": {
                "node_id": "8e8d1eeafbce",
                "state": "HEALTHY",
                "message": "OK",
                "required_service_types": [
                        "jfrt",
                        "jfac",
                        "jfmd",
                        "jffe",
                        "jfob",
                        "jfcfg",
                        "jfevt",
                        "jftpl",
                        "jfbus"
                ]
        },
        "services": [
                {
                        "service_id": "jfac@01m8vcwkfrpy1f1naecard0410",
                        "node_id": "8e8d1eeafbce",
                        "state": "HEALTHY",
                        "message": "OK"
                },
                {
                        "service_id": "jfbus@01m8vcw44w9a5c0hwrf8fn12my",
                        "node_id": "8e8d1eeafbce",
                        "state": "HEALTHY",
                        "message": "OK"
                },
                {
                        "service_id": "jfcfg@01m8vcwkfrpy1f1naecard0410",
                        "node_id": "8e8d1eeafbce",
                        "state": "HEALTHY",
                        "message": "OK"
                },
                {
                        "service_id": "jfevt@01m8vcwkfrpy1f1naecard0410",
                        "node_id": "8e8d1eeafbce",
                        "state": "HEALTHY",
                        "message": "OK"
                },
                {
                        "service_id": "jffe@01m8vcwkfrpy1f1naecard0410",
                        "node_id": "8e8d1eeafbce",
                        "state": "HEALTHY",
                        "message": "OK"
                },
                {
                        "service_id": "jfmd@01m8vcwp93xd38zftzaeprkt0v",
                        "node_id": "8e8d1eeafbce",
                        "state": "HEALTHY",
                        "message": "OK"
                },
                {
                        "service_id": "jfob@01m8vcw44w9a5c0hwrf8fn12my",
                        "node_id": "8e8d1eeafbce",
                        "state": "HEALTHY",
                        "message": "OK"
                },
                {
                        "service_id": "jfrt@01m8vcwwz5tchz1zbv184a12pz",
                        "node_id": "8e8d1eeafbce",
                        "state": "HEALTHY",
                        "message": "OK"
                },
                {
                        "service_id": "jftpl@0000",
                        "node_id": "8e8d1eeafbce",
                        "state": "HEALTHY",
                        "message": "OK"
                }
        ]
}
```

```
$ curl -o /dev/null -w "%{http_code}\n" http://localhost:8082/ui/
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100 24853    0 24853    0     0  1457k      0 --:--:-- --:--:-- --:--:-- 1516k
200
```

## task03-login
![task03-login](image.png)

## task04-repo-ui
![task04-repo-ui](image1.png)

## task05-repo-api
```
$ curl -u admin:password http://localhost:8081/artifactory/api/repositories
[ {
  "key" : "example-repo-local",
  "description" : "Example artifactory repository",
  "type" : "LOCAL",
  "url" : "http://localhost:8081/artifactory/example-repo-local",
  "packageType" : "Generic"
}, {
  "key" : "myapp-local",
  "description" : "",
  "type" : "LOCAL",
  "url" : "http://localhost:8081/artifactory/myapp-local",
  "packageType" : "Generic"
} ]
```

## task06-build-app
```
$ tar -tzf myapp-1.0.0.tar.gz
./
./main.py
./VERSION
```

## task07-upload
```
$ ./upload.sh
{
  "repo" : "myapp-local",
  "path" : "/myapp/1.0.0/myapp-1.0.0.tar.gz",
  "created" : "2026-12-03T13:21:59.718Z",
  "createdBy" : "admin",
  "downloadUri" : "http://localhost:8081/artifactory/myapp-local/myapp/1.0.0/myapp-1.0.0.tar.gz",
  "mimeType" : "application/x-gzip",
  "size" : "221",
  "checksums" : {
    "sha1" : "efe4018c1a2c92b446eac7b9d01d71a684286c77",
    "md5" : "2e95babb4a1578bf06561ac9234d37c8",
    "sha256" : "c7dfb7d1c42d89e01cabf78af9ea5b61ab6fb9ed2a6c171fc4ba4f2bdedc6295"
  },
  "originalChecksums" : {
    "sha256" : "c7dfb7d1c42d89e01cabf78af9ea5b61ab6fb9ed2a6c171fc4ba4f2bdedc6295"
  },
  "uri" : "http://localhost:8081/artifactory/myapp-local/myapp/1.0.0/myapp-1.0.0.tar.gz"
}
```

## task08-ui-artifacts

![task08-ui-artifacts](image2.png)

## task09-download

```
$ ls -la myapp-1.0.0.tar.gz
-rw-r--r-- 1 vikto 197121 221 Dec  3 16:44 myapp-1.0.0.tar.gz
```

## task10-verify
```
$ shasum -a 256 myapp-1.0.0.tar.gz
c7dfb7d1c42d89e01cabf78af9ea5b61ab6fb9ed2a6c171fc4ba4f2bdedc6295 *myapp-1.0.0.tar.gz
```

```
$ curl -s -u admin:password \
  http://localhost:8081/artifactory/api/storage/myapp-local/myapp/1.0.0/myapp-1.0.0.tar.gz \
  | grep sha256
    "sha256" : "c7dfb7d1c42d89e01cabf78af9ea5b61ab6fb9ed2a6c171fc4ba4f2bdedc6295"
    "sha256" : "c7dfb7d1c42d89e01cabf78af9ea5b61ab6fb9ed2a6c171fc4ba4f2bdedc6295"
```

## task11-new-version
![task11-new-version](image3.png)

## task12-file-info
```
$ curl -s -u admin:password \
  http://localhost:8081/artifactory/api/storage/myapp-local/myapp/1.0.0/myapp-1.0.0.tar.gz
{
  "repo" : "myapp-local",
  "path" : "/myapp/1.0.0/myapp-1.0.0.tar.gz",
  "created" : "2026-12-03T13:21:59.718Z",
  "createdBy" : "admin",
  "lastModified" : "2026-12-03T13:21:59.718Z",
  "modifiedBy" : "admin",
  "lastUpdated" : "2026-12-03T13:21:59.815Z",
  "downloadUri" : "http://localhost:8081/artifactory/myapp-local/myapp/1.0.0/myapp-1.0.0.tar.gz",
  "mimeType" : "application/x-gzip",
  "size" : "221",
  "checksums" : {
    "sha1" : "efe4018c1a2c92b446eac7b9d01d71a684286c77",
    "md5" : "2e95babb4a1578bf06561ac9234d37c8",
    "sha256" : "c7dfb7d1c42d89e01cabf78af9ea5b61ab6fb9ed2a6c171fc4ba4f2bdedc6295"
  },
  "originalChecksums" : {
    "sha256" : "c7dfb7d1c42d89e01cabf78af9ea5b61ab6fb9ed2a6c171fc4ba4f2bdedc6295"
  },
  "uri" : "http://localhost:8081/artifactory/api/storage/myapp-local/myapp/1.0.0/myapp-1.0.0.tar.gz"
}
```

## task13-pipe

```
$ ./info.sh
c7dfb7d1c42d89e01cabf78af9ea5b61ab6fb9ed2a6c171fc4ba4f2bdedc6295
```

## task14-checksum
```
$ ./checked-upload.sh
{
  "repo" : "myapp-local",
  "path" : "/myapp/1.0.1-checked/myapp-1.0.1.tar.gz",
  "created" : "2026-12-03T14:31:58.193Z",
  "createdBy" : "admin",
  "downloadUri" : "http://localhost:8081/artifactory/myapp-local/myapp/1.0.1-checked/myapp-1.0.1.tar.gz",
  "mimeType" : "application/x-gzip",
  "size" : "225",
  "checksums" : {
    "sha1" : "bba447a24dfb11a6db2722a31956fcc60dc580aa",
    "md5" : "6d5a0db788f61093c1a4ce2c866de65c",
    "sha256" : "48543244ecf458060ab056d2d8ef3c554a5aafe0a9feec6c5ee97d723b97471e"
  },
  "originalChecksums" : {
    "sha256" : "48543244ecf458060ab056d2d8ef3c554a5aafe0a9feec6c5ee97d723b97471e"
  },
  "uri" : "http://localhost:8081/artifactory/myapp-local/myapp/1.0.1-checked/myapp-1.0.1.tar.gz"
}
HTTP-ъюф: 201
```

```
$ ./checked-upload.sh
{
  "errors" : [ {
    "status" : 409,
    "message" : "Checksum policy 'LocalRepoChecksumPolicy: CLIENT' rejected the artifact 'myapp-local:myapp/1.0.1-checked/myapp-1.0.1.tar.gz'. Checksums info: ChecksumsInfo{checksums={SHA-1=ChecksumInfo{type=SHA-1, original='null', actual='bba447a24dfb11a6db2722a31956fcc60dc580aa'}, MD5=ChecksumInfo{type=MD5, original='null', actual='6d5a0db788f61093c1a4ce2c866de65c'}, SHA-256=ChecksumInfo{type=SHA-256, original='0000', actual='48543244ecf458060ab056d2d8ef3c554a5aafe0a9feec6c5ee97d723b97471e'}}}"
  } ]
}
HTTP-ъюф: 409
```

## task15-aql
```
$ curl -s -u admin:password -X POST \
  -H "Content-Type: text/plain" \
  -d 'items.find({"repo": "myapp-local", "path": {"$match": "myapp/1.0.0*"}})' \
  http://localhost:8081/artifactory/api/search/aql

{
"results" : [ {
  "repo" : "myapp-local",
  "path" : "myapp/1.0.0",
  "name" : "myapp-1.0.0.tar.gz",
  "type" : "file",
  "size" : 221,
  "created" : "2026-12-03T13:21:59.718Z",
  "created_by" : "admin",
  "modified" : "2026-12-03T13:21:59.718Z",
  "modified_by" : "admin",
  "updated" : "2026-12-03T13:21:59.815Z"
} ],
"range" : {
  "start_pos" : 0,
  "end_pos" : 1,
  "total" : 1
}
}
```

## pro01-cleanup

```bash
#!/usr/bin/env bash
# cleanup.sh — оставляет 2 последние версии myapp, остальные удаляет
set -euo pipefail

PASSWORD="password"   # ВПИШИТЕ пароль
REPO="myapp-local"
ART_URL="http://localhost:8081/artifactory"
KEEP=2

versions=$(curl -fsS -u "admin:$PASSWORD" "$ART_URL/api/storage/$REPO/myapp/" \
  | grep -o '"uri" : "/[^"]*"' \
  | sed 's#"uri" : "/##; s#"##' \
  | sort -V)

total=$(echo "$versions" | wc -l | tr -d ' ')
echo "Найдено версий: $total, оставляем последние $KEEP"

to_delete=$(echo "$versions" | head -n "$((total - KEEP))")

for v in $to_delete; do
  # ВПИШИТЕ HTTP-метод удаления:
  curl -fsS -u "admin:$PASSWORD" -X DELETE -o /dev/null "$ART_URL/$REPO/myapp/$v/"
  echo "Удалено: $v"
done
```

```
$ curl -s -u admin:password \
  http://localhost:8081/artifactory/api/storage/myapp-local/myapp/ | grep uri
    "uri" : "/1.0.3",
    "uri" : "/1.0.4",
  "uri" : "http://localhost:8081/artifactory/api/storage/myapp-local/myapp"
```

## pro02-publish
```bash
#!/usr/bin/env bash
# publish.sh — упаковка и публикация артефакта с проверкой результата
# Использование: ./publish.sh <версия>
set -euo pipefail

VERSION="${1:?Использование: ./publish.sh <версия>}"
PASSWORD="password"   # ВПИШИТЕ пароль
REPO="myapp-local"
ART_URL="http://localhost:8081/artifactory"
ART_NAME="myapp-$VERSION.tar.gz"

# 1. ВПИШИТЕ команду упаковки каталога myapp в архив $ART_NAME
#    (вы делали это в задании 6):
tar -czf "$ART_NAME" -C ../task06-build-app/myapp .

# 2. Загружаем и запоминаем HTTP-код ответа
CODE=$(curl -s -u "admin:$PASSWORD" -o /dev/null -w "%{http_code}" \
  -T "$ART_NAME" \
  "$ART_URL/$REPO/myapp/$VERSION/$ART_NAME")

# 3. ВПИШИТЕ код успешной загрузки:
if [[ "$CODE" == "201" ]]; then
  echo "Опубликовано: $REPO/myapp/$VERSION/$ART_NAME"
else
  echo "Ошибка публикации: HTTP $CODE" >&2
  exit 1
fi
```

```
$ ./publish.sh 1.1.0
Опубликовано: myapp-local/myapp/1.1.0/myapp-1.1.0.tar.gz
```

## pro03-deploy
```bash
#!/usr/bin/env bash
# deploy.sh — находит последнюю версию myapp и распаковывает в deploy/
set -euo pipefail

PASSWORD="password"   # ВПИШИТЕ пароль
REPO="myapp-local"
ART_URL="http://localhost:8081/artifactory"

versions=$(curl -fsS -u "admin:$PASSWORD" "$ART_URL/api/storage/$REPO/myapp/" \
  | grep -o '"uri" : "/[^"]*"' \
  | sed 's#"uri" : "/##; s#"##' \
  | sort -V)

# 1. ВПИШИТЕ: как взять последнюю строку списка:
latest=$(echo "$versions" | tail -n 1)
echo "Последняя версия: $latest"

file="myapp-$latest.tar.gz"
curl -fsS -u "admin:$PASSWORD" -o "/tmp/$file" \
  "$ART_URL/$REPO/myapp/$latest/$file"

rm -rf deploy && mkdir deploy
# 2. ВПИШИТЕ команду распаковки /tmp/$file в каталог deploy:
tar -xzf "/tmp/$file" -C deploy

echo "Развёрнута версия: $(cat deploy/VERSION)"
```

```
$ ./deploy.sh
Последняя версия: 1.1.0
Развёрнута версия: 1.0.4
```

```
$ ./deploy.sh
Последняя версия: 1.1.1
Развёрнута версия: 1.1.1
```

## pro04-permissions
```
$ curl -u developer:Developer123 -T test.txt \
  -w "\nHTTP-код: %{http_code}\n" \
  http://localhost:8081/artifactory/myapp-local/developer-test/test.txt
{
  "repo" : "myapp-local",
  "path" : "/developer-test/test.txt",
  "created" : "2026-12-04T11:12:24.981Z",
  "createdBy" : "developer",
  "downloadUri" : "http://localhost:8081/artifactory/myapp-local/developer-test/test.txt",
  "mimeType" : "text/plain",
  "size" : "5",
  "checksums" : {
    "sha1" : "4e1243bd22c66e76c2ba9eddc1f91394e57f9f83",
    "md5" : "d8e8fca2dc0f896fd7cb4cb0031ba249",
    "sha256" : "f2ca1bb6c7e907d06dafe4687e579fce76b37e4e93b7605022da52e6ccc26fd2"
  },
  "originalChecksums" : {
    "sha256" : "f2ca1bb6c7e907d06dafe4687e579fce76b37e4e93b7605022da52e6ccc26fd2"
  },
  "uri" : "http://localhost:8081/artifactory/myapp-local/developer-test/test.txt"
}
HTTP-ъюф: 201
```

```
$ curl -u developer:Developer123 -X DELETE \
  -w "\nHTTP-код: %{http_code}\n" \
  http://localhost:8081/artifactory/myapp-local/developer-test/test.txt
{
  "errors" : [ {
    "status" : 403,
    "message" : "Artifact deletion error: Not enough permissions to delete/overwrite all artifacts under 'myapp-local/developer-test/test.txt' (user: 'developer' needs DELETE permission)."
  } ]
}
HTTP-ъюф: 403
```

Почему CI-пользователю не дают право удалять?
Существует принцип согласно которому пользователю нужно выдать только необходимые для задачи права. В CI-пайплане обычно происходит загрузка, тестирование, сброка, загрузка в хранилище. Для выполнения этих действий не нужны права на удаление

## pro05-secrets
```
PASSWORD="${ART_PASSWORD:?Задайте переменную ART_PASSWORD}"
```

```
$ curl -n http://localhost:8081/artifactory/api/repositories
[ {
  "key" : "example-repo-local",
  "description" : "Example artifactory repository",
  "type" : "LOCAL",
  "url" : "http://localhost:8081/artifactory/example-repo-local",
  "packageType" : "Generic"
}, {
  "key" : "myapp-local",
  "description" : "",
  "type" : "LOCAL",
  "url" : "http://localhost:8081/artifactory/myapp-local",
  "packageType" : "Generic"
} ]
```

```
$ curl -n
curl: (2) no URL specified!
curl: try 'curl --help' or 'curl --manual' for more information
```

Какой из способов выбрали бы для CI-сервера и почему?
Я бы использовал метод с переменной окружения, пароль можно записать в хранилище секретов CI и использовать его при необходимости.

## pro06-secrets
```
$ time curl -s -u admin:password -o /dev/null \
  http://localhost:8081/artifactory/maven-central/junit/junit/4.13.2/junit-4.13.2.jar

real    0m0.854s
user    0m0.015s
sys     0m0.061s
```

```
$ time curl -s -u admin:password -o /dev/null \
  http://localhost:8081/artifactory/maven-central/junit/junit/4.13.2/junit-4.13.2.jar

real    0m0.097s
user    0m0.030s
sys     0m0.030s
```

![pro06-secrets](image4.png)

Чем remote-репозиторий отличается от local?

Remote-репозиторий хранится на удаленном/другом сервере/компьютере, local хранится на устройстве, с которого идет работа.

## pro07-virtual

```
$ curl -s -u admin:password -o /dev/null -w "%{http_code}\n" \
  http://localhost:8081/artifactory/myapp-all/junit/junit/4.13.2/junit-4.13.2.jar
200
```

Что будет, если в local и в remote лежит файл с одинаковым путём, и почему порядок важен для безопасности (ключевые слова: dependency confusion)?

Если в local и в remote лежит файл с одинаковым путём, то будет загружаться из local. Dependency confusion это тип атаки, суть которой в подмене пакетов, поэтому порядок обеспечивает безопасность.

## pro08-promotion

```
$ curl -u admin:password -T myapp-1.2.0.tar.gz \
  http://localhost:8081/artifactory/myapp-dev-local/myapp/1.2.0/myapp-1.2.0.tar.gz
{
  "repo" : "myapp-dev-local",
  "path" : "/myapp/1.2.0/myapp-1.2.0.tar.gz",
  "created" : "2026-12-04T12:26:39.032Z",
  "createdBy" : "admin",
  "downloadUri" : "http://localhost:8081/artifactory/myapp-dev-local/myapp/1.2.0/myapp-1.2.0.tar.gz",
  "mimeType" : "application/x-gzip",
  "size" : "225",
  "checksums" : {
    "sha1" : "2257683b7595089fab96a988f1d9290179c1250f",
    "md5" : "074f8018d29f93d13e08901808b842a6",
    "sha256" : "e40e8ebb8901d0d5b45227235aee1d583c5b414e543e0752612a5e0c8a16708d"
  },
  "originalChecksums" : {
    "sha256" : "e40e8ebb8901d0d5b45227235aee1d583c5b414e543e0752612a5e0c8a16708d"
  },
  "uri" : "http://localhost:8081/artifactory/myapp-dev-local/myapp/1.2.0/myapp-1.2.0.tar.gz"
}

$ curl -u admin:password -T promo.tar.gz \
  http://localhost:8081/artifactory/myapp-prod-local/myapp/1.2.0/myapp-1.2.0.tar.gz
{
  "repo" : "myapp-prod-local",
  "path" : "/myapp/1.2.0/myapp-1.2.0.tar.gz",
  "created" : "2026-12-04T12:27:32.902Z",
  "createdBy" : "admin",
  "downloadUri" : "http://localhost:8081/artifactory/myapp-prod-local/myapp/1.2.0/myapp-1.2.0.tar.gz",
  "mimeType" : "application/x-gzip",
  "size" : "225",
  "checksums" : {
    "sha1" : "2257683b7595089fab96a988f1d9290179c1250f",
    "md5" : "074f8018d29f93d13e08901808b842a6",
    "sha256" : "e40e8ebb8901d0d5b45227235aee1d583c5b414e543e0752612a5e0c8a16708d"
  },
  "originalChecksums" : {
    "sha256" : "e40e8ebb8901d0d5b45227235aee1d583c5b414e543e0752612a5e0c8a16708d"
  },
  "uri" : "http://localhost:8081/artifactory/myapp-prod-local/myapp/1.2.0/myapp-1.2.0.tar.gz"
}

$ shasum -a 256 promo.tar.gz
e40e8ebb8901d0d5b45227235aee1d583c5b414e543e0752612a5e0c8a16708d *promo.tar.gz
```

Что плохого в схеме «для прода пересоберём заново»?
Тогда в прод могут пройти изменения, которые не были проверены до этого.

## pro09-pipeline
```bash
#!/usr/bin/env bash
# pipeline.sh — мини-CI/CD: публикация → деплой → проверка
# Использование: ./pipeline.sh <версия>
set -euo pipefail

VERSION="${1:?Использование: ./pipeline.sh <версия>}"

echo "=== Этап 1: публикация $VERSION ==="
# 1. ВПИШИТЕ вызов скрипта публикации из pro02 с передачей версии:
SOURCE_VERSION=$(cat ../task06-build-app/myapp/VERSION)

if [[ "$SOURCE_VERSION" != "$VERSION" ]]; then
  echo "Ошибка публикации: запрошена $VERSION, в myapp/VERSION указана $SOURCE_VERSION" >&2
  exit 1
fi

cd ../pro02-publish
./publish.sh "$VERSION"


echo "=== Этап 2: деплой ==="
# 2. ВПИШИТЕ вызов скрипта деплоя из pro03:
cd ../pro03-deploy
./deploy.sh

echo "=== Этап 3: проверка ==="
ACTUAL=$(cat ../pro03-deploy/deploy/VERSION)
# 3. ВПИШИТЕ условие: развёрнутая версия должна равняться запрошенной:
if [[ "$ACTUAL" == "$VERSION" ]]; then
  echo "OK: в продуктиве версия $ACTUAL"
else
  echo "ПРОВАЛ: просили $VERSION, а развернулась $ACTUAL" >&2
  exit 1
fi
```

```
$ ./pipeline.sh 1.3.0
=== Этап 1: публикация 1.3.0 ===
Опубликовано: myapp-local/myapp/1.3.0/myapp-1.3.0.tar.gz
=== Этап 2: деплой ===
Последняя версия: 1.3.0
Развёрнута версия: 1.3.0
=== Этап 3: проверка ===
OK: в продуктиве версия 1.3.0
```

```
$ ./pipeline.sh 9.9.9
=== Этап 1: публикация 9.9.9 ===
Ошибка публикации: запрошена 9.9.9, в myapp/VERSION указана 1.3.0
```

## pro10-ci
```yml
name: publish

on:
  push:
    branches: [main]

jobs:
  build-and-publish:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Подготовить приложение
        run: |
          mkdir myapp
          echo "print('hello from CI')" > myapp/main.py
          echo "${{ github.run_number }}" > myapp/VERSION

      - name: Упаковать артефакт
        # 1. ВПИШИТЕ команду упаковки myapp в myapp-<номер>.tar.gz:
        run: tar -czf myapp-${{ github.run_number }}.tar.gz -C myapp .

      - name: Опубликовать в Artifactory
        run: |
          # 2. ВПИШИТЕ флаг curl для загрузки файла:
          CODE=$(curl -s -o /dev/null -w "%{http_code}" \
            -u "${{ secrets.ART_USER }}:${{ secrets.ART_PASSWORD }}" \
            -T myapp-${{ github.run_number }}.tar.gz \
            "${{ secrets.ART_URL }}/myapp-local/myapp/${{ github.run_number }}/myapp-${{ github.run_number }}.tar.gz")
          # 4. ВПИШИТЕ код успешной загрузки:
          if [ "$CODE" != "201" ]; then
            echo "Публикация не удалась: HTTP $CODE"
            exit 1
          fi
          echo "Опубликовано, код $CODE"
```

Чем запуск пайплайна в CI отличается от запуска `publish.sh` на своём ноутбуке (подумайте про воспроизводимость и «у меня работало»)?

Локально могут использоваться одни версии инструментов и переменные окружения, которых может не быть в Git. В CI всё это можно зафиксировать так, чтобы запуск было легко воспроизвести.