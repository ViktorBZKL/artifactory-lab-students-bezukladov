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