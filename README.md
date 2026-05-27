# Laravel Docker Compose 테스트 환경

로컬에서 Laravel + Nginx + MariaDB + Redis를 컨테이너로 띄우는 최소 구성.

## 사전 준비

- Docker Desktop 설치 (Mac/Windows) 또는 Docker Engine (Linux)
- 8080, 3307, 6380 포트가 비어있어야 함

## 디렉토리 구조

```
laravel-docker-test/
├── docker-compose.yml
├── docker/
│   ├── nginx/default.conf
│   └── php/Dockerfile
└── src/                    ← Laravel 코드가 들어갈 곳
```

## 실행 순서

### 1. 컨테이너 빌드 + 시작

```bash
docker compose up -d --build
```

처음에는 이미지 다운로드와 PHP 확장 컴파일 때문에 5분 정도 걸립니다.

### 2. 컨테이너 상태 확인

```bash
docker compose ps
```

모두 `running` 또는 `Up`이어야 함.

### 3. Laravel 프로젝트 생성

src 폴더가 비어있다면 컨테이너 안에서 새로 만듭니다.

```bash
docker compose exec app composer create-project laravel/laravel .
```

기존 Laravel 프로젝트를 쓸 거면 그냥 src/ 폴더에 코드를 복사해 넣고 아래로 진행.

### 4. .env 설정

src/.env 파일을 열어서 DB와 Redis 부분만 수정:

```
DB_CONNECTION=mysql
DB_HOST=db
DB_PORT=3306
DB_DATABASE=laravel
DB_USERNAME=laravel
DB_PASSWORD=secret

REDIS_HOST=redis
REDIS_PORT=6379

CACHE_STORE=redis
SESSION_DRIVER=redis
QUEUE_CONNECTION=redis
```

DB_HOST가 `db`, REDIS_HOST가 `redis`인 게 핵심. localhost 아님.

### 5. Laravel 초기화

```bash
docker compose exec app php artisan key:generate
docker compose exec app php artisan migrate
```

### 6. 브라우저에서 확인

http://localhost:8080

Laravel 시작 화면이 나오면 성공.

## 동작 확인 명령어

DB 접속 테스트:
```bash
docker compose exec app php artisan tinker
>>> DB::connection()->getPdo();
>>> exit
```

Redis 접속 테스트:
```bash
docker compose exec app php artisan tinker
>>> Redis::set('test', 'hello');
>>> Redis::get('test');
>>> exit
```

## 자주 쓰는 명령어

```bash
# 컨테이너 중지
docker compose stop

# 다시 시작
docker compose start

# 완전히 제거 (볼륨 유지)
docker compose down

# 볼륨까지 모두 제거 (DB 데이터 날아감)
docker compose down -v

# 로그 보기
docker compose logs -f nginx
docker compose logs -f app

# app 컨테이너 안으로 들어가기
docker compose exec app sh

# Laravel artisan 명령
docker compose exec app php artisan migrate
docker compose exec app php artisan tinker

# composer 명령
docker compose exec app composer install
docker compose exec app composer require spatie/laravel-permission
```

## 외부 DB 클라이언트로 접속

TablePlus, DBeaver 등에서:

- Host: 127.0.0.1
- Port: 3307 (호스트 측 포트)
- User: laravel
- Password: secret
- Database: laravel

## 트러블슈팅

**Permission denied 에러**

```bash
docker compose exec app sh
chmod -R 775 storage bootstrap/cache
```

**포트 충돌**

8080, 3307, 6380 중 하나가 이미 쓰이고 있다면 docker-compose.yml에서 호스트 포트 부분만 바꾸세요. 예: `"8081:80"`.

**MariaDB 연결 실패**

DB 컨테이너가 완전히 뜨기 전에 Laravel이 접속을 시도하면 실패합니다. 30초 정도 기다린 후 다시 시도.

**파일이 컨테이너에 안 보임**

Docker Desktop의 Settings → Resources → File Sharing에서 프로젝트 폴더가 공유돼 있는지 확인 (Mac/Windows).