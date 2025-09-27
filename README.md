# Travel-Cat 旅遊規劃系統

一個基於微服務架構的旅遊規劃系統，幫助用戶整合第三方旅遊平台資料並規劃行程。

## 技術棧

- **前端**: Angular 17+ + Angular Material + PWA
- **後端**: Go + Gin + GORM
- **資料庫**: MySQL 8.0
- **開發環境**: Docker Compose

## 專案結構

```
travel-cat/
├── frontend/                 # Angular PWA
├── services/
│   ├── api-gateway/          # API 閘道
│   ├── user-service/        # 用戶服務
│   └── shared/              # 共用程式碼
├── database/
│   ├── migrations/          # 資料庫遷移
│   └── seeds/              # 初始資料
├── docker-compose.yml       # 開發環境
└── README.md
```

## 快速開始

### 使用 Makefile (推薦)

```bash
# 啟動開發環境
make dev

# 停止所有服務
make down

# 查看服務日誌
make logs

# 清理所有容器和卷
make clean
```

### 手動啟動

```bash
# 開發環境
docker-compose -f docker-compose.dev.yml up -d

# 生產環境
docker-compose up -d

# 查看服務狀態
docker-compose ps

# 查看日誌
docker-compose logs -f
```

### 服務端口

- **前端**: http://localhost:4200
- **API Gateway**: http://localhost:8080
- **User Service**: http://localhost:8081
- **MySQL**: localhost:3306

## 開發指南

### 本地開發 (不使用 Docker)

#### 前端開發
```bash
cd frontend
npm install
npm start
```

#### 後端開發
```bash
# 啟動 MySQL (需要先安裝 MySQL)
# 或使用 Docker: docker run -d -p 3306:3306 -e MYSQL_ROOT_PASSWORD=password mysql:8.0

# API Gateway
cd services/api-gateway
cp .env.example .env
go mod tidy
go run main.go

# User Service
cd services/user-service
cp .env.example .env
go mod tidy
go run main.go
```

### 資料庫管理

```bash
# 重置資料庫
make db-reset

# 連接到 MySQL
docker exec -it travel-cat-mysql mysql -u root -p travel_cat
```

## API 文檔

### 用戶管理 API

- `POST /api/auth/register` - 用戶註冊
- `POST /api/auth/login` - 用戶登入
- `GET /api/user/profile` - 取得用戶資料
- `PUT /api/user/profile` - 更新用戶資料

## 第一階段功能 (POC)

- [x] 專案架構建立
- [x] 微服務架構 (API Gateway + User Service)
- [x] Docker 開發環境
- [x] 用戶註冊/登入 (JWT 認證)
- [x] 基本個人資料管理
- [x] 響應式手機介面 (Angular Material)
- [x] MySQL 資料庫整合
- [ ] 第三方旅遊資料整合 (Klook)
- [ ] 行程規劃功能
- [ ] 費用估算功能

## 專案特色

- **微服務架構**: 易於擴展和維護
- **容器化開發**: 一鍵啟動完整開發環境
- **JWT 認證**: 安全的用戶認證機制
- **響應式設計**: 手機優先的用戶介面
- **熱重載**: 開發時自動重載服務
- **資料庫遷移**: 自動化的資料庫結構管理

## 測試帳號

系統預設提供以下測試帳號：

- **管理員**: admin@travel-cat.com / password123
- **測試用戶**: user@travel-cat.com / password123# travel-cat
