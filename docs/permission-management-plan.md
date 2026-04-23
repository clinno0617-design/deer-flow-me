# DeerFlow 權限管理系統實施建議報告

## 執行摘要

本報告針對 DeerFlow 專案提出完整的權限管理解決方案，實現多使用者隔離、登入認證與三級權限控制（admin、user、guest），確保使用者只能訪問自己的會話記錄。

---

## 1. 現狀分析

### 1.1 當前架構
- **後端**: FastAPI + LangGraph，無任何認證/授權機制
- **前端**: Next.js + React，使用 `better-auth` 套件但尚未啟用
- **資料持久化**: 支援 memory / SQLite / PostgreSQL Store
- **所有 API 端點公開訪問**，無使用者隔離

### 1.2 關鍵發現
1. 前端已安裝 `better-auth@^1.3`（第 58 行 package.json）
2. 後端 Store 架構支援 namespace 隔離（現用 `("threads",)` 命名空間）
3. Thread 記錄已存在 metadata 欄位，可擴展儲存使用者資訊

---

## 2. 解決方案設計

### 2.1 整體架構

```
┌─────────────────────────────────────────────────────────────┐
│                    Frontend (Next.js)                       │
│  ┌───────────────────────────────────────────────────────┐  │
│  │  better-auth (JWT + Session Management)              │  │
│  │  - Login / Register / Logout                          │  │
│  │  - Role-based UI rendering                            │  │
│  └───────────────────────────────────────────────────────┘  │
└──────────────────────┬──────────────────────────────────────┘
                       │ HTTP + JWT Token
                       ▼
┌─────────────────────────────────────────────────────────────┐
│              Backend (FastAPI Gateway)                      │
│  ┌───────────────────────────────────────────────────────┐  │
│  │  Authentication Dependency (verify JWT)              │  │
│  │  - Extract user_id & role from token                 │  │
│  │  - Inject into request state                         │  │
│  └───────────────────────────────────────────────────────┘  │
│  ┌───────────────────────────────────────────────────────┐  │
│  │  Authorization Middleware (role-based access)        │  │
│  │  - admin: full access                                 │  │
│  │  - user: own threads only                             │  │
│  │  - guest: read-only, limited features                │  │
│  └───────────────────────────────────────────────────────┘  │
│  ┌───────────────────────────────────────────────────────┐  │
│  │  Thread CRUD (filtered by user_id)                   │  │
│  │  Store namespace: ("threads", user_id)               │  │
│  └───────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────┐
│              Persistence Layer                              │
│  - SQLite / PostgreSQL with user_id indexing               │
│  - Thread metadata includes: { owner_user_id, created_at } │
└─────────────────────────────────────────────────────────────┘
```

### 2.2 使用者角色定義

| 角色 | 登入要求 | 會話訪問 | 功能權限 | 使用場景 |
|------|---------|---------|---------|---------|
| **admin** | ✓ 需要 | 所有使用者的會話 | 完整 CRUD、系統管理、用戶管理 | 系統管理員 |
| **user** | ✓ 需要 | 僅自己的會話 | 完整 CRUD（自己的）、模型選擇、技能啟用 | 一般使用者 |
| **guest** | ✗ 不需要 | 僅自己的臨時會話 | 讀取/發送訊息、有限功能、無持久化 | 訪客體驗 |

### 2.3 資料模型擴展

#### Thread Metadata Schema
```python
{
    "thread_id": "abc-123",
    "owner_user_id": "user_456",        # 新增：所有者 ID
    "created_at": 1713859200,
    "updated_at": 1713859500,
    "status": "idle",
    "metadata": {
        "title": "我的對話",
        "assistant_id": "lead-agent"
    },
    "values": {...},
    "permissions": {                      # 新增：權限元數據
        "can_edit": true,
        "can_delete": true,
        "visibility": "private"           # private / shared / public
    }
}
```

---

## 3. 實施步驟

### 階段一：後端認證基礎設施（2-3 天）

#### 3.1.1 新增依賴
```bash
cd backend
uv add python-jose[cryptography] passlib[bcrypt] python-multipart
```

#### 3.1.2 建立認證模組
**檔案**: `backend/deerflow/auth/models.py`
```python
from pydantic import BaseModel
from typing import Literal
from datetime import datetime

UserRole = Literal["admin", "user", "guest"]

class User(BaseModel):
    user_id: str
    username: str
    role: UserRole
    created_at: datetime
    is_active: bool = True

class TokenData(BaseModel):
    user_id: str
    role: UserRole
```

**檔案**: `backend/deerflow/auth/jwt.py`
```python
from datetime import datetime, timedelta
from typing import Optional
from jose import JWTError, jwt
import os

SECRET_KEY = os.getenv("DEERFLOW_SECRET_KEY", "change-this-in-production")
ALGORITHM = "HS256"
ACCESS_TOKEN_EXPIRE_MINUTES = 60 * 24  # 24 小時

def create_access_token(data: dict, expires_delta: Optional[timedelta] = None):
    to_encode = data.copy()
    expire = datetime.utcnow() + (expires_delta or timedelta(minutes=15))
    to_encode.update({"exp": expire})
    return jwt.encode(to_encode, SECRET_KEY, algorithm=ALGORITHM)

def decode_token(token: str) -> Optional[TokenData]:
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
        user_id: str = payload.get("sub")
        role: UserRole = payload.get("role", "user")
        if user_id is None:
            return None
        return TokenData(user_id=user_id, role=role)
    except JWTError:
        return None
```

**檔案**: `backend/deerflow/auth/dependencies.py`
```python
from fastapi import Request, HTTPException, status
from deerflow.auth.jwt import decode_token

async def get_current_user(request: Request):
    """從 Authorization header 提取並驗證使用者"""
    auth_header = request.headers.get("Authorization")
    if not auth_header or not auth_header.startswith("Bearer "):
        return None  # 允許 guest 訪問
    
    token = auth_header.split(" ", 1)[1]
    token_data = decode_token(token)
    
    if token_data is None:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Invalid authentication credentials"
        )
    
    return {
        "user_id": token_data.user_id,
        "role": token_data.role,
        "token": token
    }

async def require_auth(request: Request):
    """要求必須登入"""
    user = await get_current_user(request)
    if not user or user["role"] == "guest":
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Authentication required"
        )
    return user

async def require_admin(request: Request):
    """要求 admin 權限"""
    user = await require_auth(request)
    if user["role"] != "admin":
        raise HTTPException(
            status_code=status.HTTP_403_FORBIDDEN,
            detail="Admin privileges required"
        )
    return user
```

#### 3.1.3 建立使用者管理 API
**檔案**: `backend/app/gateway/routers/auth.py`（新增）
```python
from fastapi import APIRouter, HTTPException, Request
from pydantic import BaseModel
import bcrypt

from deerflow.auth.jwt import create_access_token
from deerflow.auth.dependencies import get_current_user

router = APIRouter(prefix="/api/auth", tags=["authentication"])

class RegisterRequest(BaseModel):
    username: str
    password: str
    role: str = "user"  # admin 需要特殊處理

class LoginRequest(BaseModel):
    username: str
    password: str

# 簡化版：使用 SQLite 儲存（生產環境應使用 PostgreSQL）
USERS_NS = ("users",)

@router.post("/register")
async def register(body: RegisterRequest, request: Request):
    """註冊新使用者"""
    store = get_store(request)
    
    # 檢查用戶名是否存在
    existing = await store.get(USERS_NS, body.username)
    if existing is not None:
        raise HTTPException(status_code=400, detail="Username already exists")
    
    # 哈希密碼
    hashed_pw = bcrypt.hashpw(body.password.encode(), bcrypt.gensalt()).decode()
    
    # 儲存用戶（簡化：實際應使用獨立的使用者資料庫）
    user_id = f"user_{len(list(store.search(USERS_NS))) + 1}"
    await store.put(USERS_NS, body.username, {
        "user_id": user_id,
        "username": body.username,
        "password_hash": hashed_pw,
        "role": body.role if body.role in ["admin", "user"] else "user",
        "created_at": time.time()
    })
    
    return {"message": "User registered successfully"}

@router.post("/login")
async def login(body: LoginRequest, request: Request):
    """使用者登入"""
    store = get_store(request)
    
    user_record = await store.get(USERS_NS, body.username)
    if not user_record:
        raise HTTPException(status_code=401, detail="Invalid credentials")
    
    # 驗證密碼
    if not bcrypt.checkpw(body.password.encode(), user_record["password_hash"].encode()):
        raise HTTPException(status_code=401, detail="Invalid credentials")
    
    # 生成 JWT token
    access_token = create_access_token({
        "sub": user_record["user_id"],
        "role": user_record["role"]
    })
    
    return {
        "access_token": access_token,
        "token_type": "bearer",
        "user_id": user_record["user_id"],
        "role": user_record["role"],
        "username": user_record["username"]
    }

@router.get("/me")
async def get_me(request: Request):
    """獲取當前使用者資訊"""
    user = await get_current_user(request)
    if not user:
        raise HTTPException(status_code=401, detail="Not authenticated")
    
    store = get_store(request)
    # 從 username 查詢（簡化實現）
    # 實際應通過 user_id 查詢
    return {
        "user_id": user["user_id"],
        "role": user["role"]
    }
```

#### 3.1.4 修改 Thread API 加入使用者隔離
**檔案**: `backend/app/gateway/routers/threads.py`（修改）

在現有函數中加入使用者過濾：

```python
from deerflow.auth.dependencies import get_current_user, require_auth

@router.post("", response_model=ThreadResponse)
async def create_thread(body: ThreadCreateRequest, request: Request):
    """創建新的會話線程"""
    user = await get_current_user(request)
    
    # Guest 只能創建臨時線程（不持久化）
    if user and user["role"] == "guest":
        # Guest 邏輯：使用臨時 ID，不儲存 metadata
        thread_id = body.thread_id or f"guest_{uuid.uuid4()}"
        # ... guest 專用邏輯
    else:
        thread_id = body.thread_id or str(uuid.uuid4())
    
    store = get_store(request)
    
    # 在 metadata 中記錄所有者
    metadata = body.metadata or {}
    if user:
        metadata["owner_user_id"] = user["user_id"]
        metadata["created_by_role"] = user["role"]
    
    await _store_upsert(store, thread_id, metadata=metadata)
    # ... 其餘邏輯
```

修改線程列表查詢：

```python
@router.post("/search", response_model=list[ThreadResponse])
async def search_threads(body: ThreadSearchRequest, request: Request):
    """搜索線程（加入使用者隔離）"""
    user = await get_current_user(request)
    
    store = get_store(request)
    if not store:
        return []
    
    # 根據角色過濾
    if user and user["role"] == "admin":
        # Admin 可以看到所有線程
        search_filter = body.metadata or {}
    elif user and user["role"] == "user":
        # User 只能看到自己的線程
        search_filter = {**body.metadata, "owner_user_id": user["user_id"]}
    else:
        # Guest 看不到歷史線程（或只看到自己的臨時線程）
        raise HTTPException(status_code=403, detail="Guest cannot search threads")
    
    results = []
    async for item in store.search(THREADS_NS, filter=search_filter):
        thread_data = item.value
        # 過濾結果...
    
    return results
```

### 階段二：前端認證整合（2-3 天）

#### 3.2.1 配置 better-auth
**檔案**: `frontend/src/server/auth.ts`（新增）
```typescript
import { betterAuth } from "better-auth";
import { createAuthClient } from "better-auth/react";

export const auth = betterAuth({
  database: {
    type: "sqlite",
    path: "./auth.db"
  },
  emailAndPassword: {
    enabled: true,
  },
  session: {
    expiresIn: 60 * 60 * 24 * 7, // 7 days
    updateAge: 60 * 60 * 24, // 1 day
  },
});

export const authClient = createAuthClient({
  baseURL: process.env.NEXT_PUBLIC_APP_URL || "http://localhost:3000",
});
```

#### 3.2.2 建立認證 API Routes
**檔案**: `frontend/src/app/api/auth/[...all]/route.ts`（新增）
```typescript
import { auth } from "@/server/auth";
import { toNextJsHandler } from "better-auth/next-js";

export const { GET, POST } = toNextJsHandler(auth);
```

#### 3.2.3 建立認證 Context
**檔案**: `frontend/src/core/auth/context.tsx`（新增）
```typescript
"use client";

import React, { createContext, useContext, useEffect, useState } from "react";
import { authClient } from "@/server/auth";

interface User {
  user_id: string;
  username: string;
  role: "admin" | "user" | "guest";
}

interface AuthContextType {
  user: User | null;
  isLoading: boolean;
  login: (username: string, password: string) => Promise<void>;
  register: (username: string, password: string) => Promise<void>;
  logout: () => Promise<void>;
  isGuest: boolean;
}

const AuthContext = createContext<AuthContextType | undefined>(undefined);

export function AuthProvider({ children }: { children: React.ReactNode }) {
  const [user, setUser] = useState<User | null>(null);
  const [isLoading, setIsLoading] = useState(true);

  useEffect(() => {
    // 檢查現有會話
    const checkSession = async () => {
      try {
        const session = await authClient.getSession();
        if (session.data) {
          setUser(session.data.user as User);
        }
      } catch (error) {
        console.error("Session check failed:", error);
      } finally {
        setIsLoading(false);
      }
    };
    checkSession();
  }, []);

  const login = async (username: string, password: string) => {
    const result = await authClient.signIn.email({
      email: username,
      password,
    });
    if (result.data?.user) {
      setUser(result.data.user as User);
    }
  };

  const register = async (username: string, password: string) => {
    await authClient.signUp.email({
      email: username,
      password,
      name: username,
    });
  };

  const logout = async () => {
    await authClient.signOut();
    setUser(null);
  };

  return (
    <AuthContext.Provider value={{ 
      user, 
      isLoading, 
      login, 
      register, 
      logout,
      isGuest: !user 
    }}>
      {children}
    </AuthContext.Provider>
  );
}

export function useAuth() {
  const context = useContext(AuthContext);
  if (context === undefined) {
    throw new Error("useAuth must be used within an AuthProvider");
  }
  return context;
}
```

#### 3.2.4 修改 Layout 加入 Auth Provider
**檔案**: `frontend/src/app/layout.tsx`（修改）
```typescript
import { AuthProvider } from "@/core/auth/context";

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <body>
        <AuthProvider>
          {children}
        </AuthProvider>
      </body>
    </html>
  );
}
```

#### 3.2.5 建立登入/註冊頁面
**檔案**: `frontend/src/app/workspace/login/page.tsx`（新增）
```typescript
"use client";

import { useState } from "react";
import { useRouter } from "next/navigation";
import { useAuth } from "@/core/auth/context";

export default function LoginPage() {
  const [isLogin, setIsLogin] = useState(true);
  const [username, setUsername] = useState("");
  const [password, setPassword] = useState("");
  const [error, setError] = useState("");
  
  const { login, register } = useAuth();
  const router = useRouter();

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    setError("");

    try {
      if (isLogin) {
        await login(username, password);
      } else {
        await register(username, password);
        setIsLogin(true); // 註冊後切換回登入表單
      }
      router.push("/workspace");
    } catch (err) {
      setError("操作失敗，請重試");
    }
  };

  return (
    <div className="min-h-screen flex items-center justify-center bg-gray-50">
      <div className="max-w-md w-full space-y-8 p-10 bg-white rounded-xl shadow-lg">
        <h2 className="text-3xl font-bold text-center">
          {isLogin ? "登入" : "註冊"}
        </h2>
        
        <form onSubmit={handleSubmit} className="space-y-6">
          <input
            type="text"
            placeholder="使用者名稱"
            value={username}
            onChange={(e) => setUsername(e.target.value)}
            className="w-full px-4 py-3 border rounded-lg focus:ring-2 focus:ring-blue-500"
          />
          
          <input
            type="password"
            placeholder="密碼"
            value={password}
            onChange={(e) => setPassword(e.target.value)}
            className="w-full px-4 py-3 border rounded-lg focus:ring-2 focus:ring-blue-500"
          />
          
          {error && <p className="text-red-500 text-sm">{error}</p>}
          
          <button
            type="submit"
            className="w-full bg-blue-600 text-white py-3 rounded-lg hover:bg-blue-700 transition"
          >
            {isLogin ? "登入" : "註冊"}
          </button>
        </form>

        <p className="text-center">
          {isLogin ? "沒有帳號？" : "已有帳號？"}{" "}
          <button
            onClick={() => setIsLogin(!isLogin)}
            className="text-blue-600 hover:underline"
          >
            {isLogin ? "註冊新帳號" : "登入現有帳號"}
          </button>
        </p>

        {!isLogin && (
          <p className="text-center text-sm text-gray-500">
            或{" "}
            <button
              onClick={() => router.push("/workspace")}
              className="text-blue-600 hover:underline"
            >
              以訪客身份繼續
            </button>
          </p>
        )}
      </div>
    </div>
  );
}
```

#### 3.2.6 修改 Workspace 加入權限控制
**檔案**: `frontend/src/app/workspace/page.tsx`（修改）
```typescript
"use client";

import { useAuth } from "@/core/auth/context";
import Link from "next/link";

export default function WorkspacePage() {
  const { user, isGuest } = useAuth();

  return (
    <div className="min-h-screen bg-gray-50">
      {/* Header with user info */}
      <header className="bg-white shadow-sm">
        <div className="max-w-7xl mx-auto px-4 py-4 flex justify-between items-center">
          <h1 className="text-2xl font-bold">DeerFlow Workspace</h1>
          
          <div className="flex items-center space-x-4">
            {user ? (
              <>
                <span className="text-gray-600">
                  {user.username} 
                  <span className={`ml-2 px-2 py-1 text-xs rounded-full ${
                    user.role === "admin" ? "bg-red-100 text-red-800" :
                    user.role === "user" ? "bg-blue-100 text-blue-800" :
                    "bg-gray-100 text-gray-800"
                  }`}>
                    {user.role}
                  </span>
                </span>
                <Link 
                  href="/workspace/settings"
                  className="text-blue-600 hover:underline"
                >
                  設定
                </Link>
              </>
            ) : (
              <span className="text-gray-500">訪客模式</span>
            )}
          </div>
        </div>
      </header>

      {/* Main content */}
      <main className="max-w-7xl mx-auto px-4 py-8">
        {isGuest && (
          <div className="mb-6 p-4 bg-yellow-50 border-l-4 border-yellow-400">
            <p className="text-yellow-800">
              您正在以訪客身份使用。登入後可以保存會話記錄並訪問更多功能。{" "}
              <Link href="/workspace/login" className="text-blue-600 font-semibold hover:underline">
                立即登入
              </Link>
            </p>
          </div>
        )}

        {/* Thread list with role-based filtering */}
        <ThreadList />
      </main>
    </div>
  );
}
```

### 階段三：資料庫擴展（1-2 天）

#### 3.3.1 SQLite 索引優化
如果使用 SQLite Store，添加使用者 ID 索引以提升查詢效能：

```sql
-- 在 store.db 中添加索引
CREATE INDEX idx_threads_owner ON threads(metadata->>'owner_user_id');
CREATE INDEX idx_threads_role ON threads(metadata->>'created_by_role');
```

#### 3.3.2 PostgreSQL Schema（可選）
如果使用 PostgreSQL，建立專門的使用者表：

```sql
-- 使用者表
CREATE TABLE users (
    user_id VARCHAR(50) PRIMARY KEY,
    username VARCHAR(100) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    role VARCHAR(20) NOT NULL DEFAULT 'user',
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    is_active BOOLEAN DEFAULT TRUE
);

-- 線程表擴展
ALTER TABLE threads ADD COLUMN owner_user_id VARCHAR(50);
ALTER TABLE threads ADD CONSTRAINT fk_threads_owner 
    FOREIGN KEY (owner_user_id) REFERENCES users(user_id);

-- 索引
CREATE INDEX idx_threads_owner ON threads(owner_user_id);
```

---

## 4. 安全考量

### 4.1 JWT 安全
- **SECRET_KEY**: 必須使用強隨機字串（至少 32 位元組）
- **Token 過期**: Access token 設定 24 小時，實現 refresh token 機制
- **HTTPS**: 生產環境強制 HTTPS

### 4.2 密碼安全
- 使用 bcrypt 哈希（cost factor = 12）
- 不儲存明文密碼
- 實施密碼強度要求（最小長度、特殊字元等）

### 4.3 API 安全
- CORS 配置限制來源域名
- Rate limiting 防止暴力破解
- SQL injection 防護（使用參數化查詢）

### 4.4 Guest 模式限制
- Guest 線程標記為臨時，定期清理（例如 7 天後）
- Guest 無法訪問管理功能
- Guest 線程不支援分享/協作

---

## 5. 測試策略

### 5.1 單元測試
```python
# backend/tests/test_auth.py
import pytest
from deerflow.auth.jwt import create_access_token, decode_token

def test_token_creation():
    token = create_access_token({"sub": "user_123", "role": "admin"})
    data = decode_token(token)
    assert data.user_id == "user_123"
    assert data.role == "admin"

def test_guest_isolation(client):
    """測試 guest 無法訪問其他用戶的線程"""
    # 創建兩個用戶的線程
    # Guest 嘗試訪問，應返回 403
```

### 5.2 整合測試
```typescript
// frontend/tests/e2e/auth.spec.ts
import { test, expect } from "@playwright/test";

test("guest cannot see other users threads", async ({ page }) => {
  // 以 guest 身份訪問
  await page.goto("/workspace");
  
  // 創建線程 A
  await createThread(page, "Test Thread A");
  
  // 登出，以另一個用戶登入
  await logout(page);
  await login(page, "user2", "password");
  
  // 嘗試訪問線程 A，應被拒絕
  await expect(page).not.toHaveText("Test Thread A");
});
```

---

## 6. 部署建議

### 6.1 環境變數配置
```bash
# .env.production
DEERFLOW_SECRET_KEY=your-super-secret-key-min-32-chars
DEERFLOW_JWT_EXPIRY_HOURS=24
DEERFLOW_ALLOW_REGISTRATION=true
DEERFLOW_GUEST_MODE_ENABLED=true

# 資料庫
DEERFLOW_STORE_TYPE=postgres
DEERFLOW_POSTGRES_CONNECTION_STRING=postgresql://user:pass@localhost/deerflow
```

### 6.2 Docker Compose 配置
```yaml
version: '3.8'
services:
  backend:
    build: ./backend
    environment:
      - DEERFLOW_SECRET_KEY=${DEERFLOW_SECRET_KEY}
      - DEERFLOW_STORE_TYPE=postgres
      - DATABASE_URL=postgresql://deerflow:password@db:5432/deerflow
    depends_on:
      - db
  
  frontend:
    build: ./frontend
    environment:
      - NEXT_PUBLIC_APP_URL=http://localhost:3000
    ports:
      - "3000:3000"
  
  db:
    image: postgres:15
    environment:
      POSTGRES_DB: deerflow
      POSTGRES_USER: deerflow
      POSTGRES_PASSWORD: password
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

---

## 7. 時間估算與資源需求

| 階段 | 任務 | 預計時數 | 優先級 |
|------|------|---------|--------|
| 1 | 後端認證模組開發 | 16h | 高 |
| 2 | Thread API 隔離修改 | 8h | 高 |
| 3 | 前端 Auth Context | 12h | 高 |
| 4 | 登入/註冊 UI | 8h | 中 |
| 5 | Workspace 權限整合 | 8h | 高 |
| 6 | 資料庫擴展與索引 | 4h | 中 |
| 7 | 測試撰寫 | 12h | 高 |
| 8 | 文件與部署配置 | 4h | 低 |
| **總計** | | **72h** | |

---

## 8. 風險與緩解措施

### 8.1 技術風險
- **現有會話資料遷移**: 舊線程沒有 `owner_user_id`，需執行資料遷移腳本
- **性能影響**: 每個請求增加 JWT 驗證，建議使用 Redis 快取驗證結果
- **Guest 模式濫用**: 實施 IP 限制和臨時線程自動清理

### 8.2 業務風險
- **使用者體驗下降**: 提供「快速登入」選項，減少摩擦
- **訪客轉換率**: 在關鍵功能點提示登入好處（保存會話、跨裝置同步）

---

## 9. 結論與建議

本方案提供完整的權限管理實施路徑，核心優勢：

1. **最小侵入性**: 利用現有 better-auth 和 Store 架構
2. **彈性擴展**: 角色模型支援未來新增權限級別
3. **安全合規**: JWT + bcrypt 業界標準實踐
4. **使用者體驗**: Guest 模式保持無縫體驗

**建議實施順序**:
1. 優先完成階段一（後端認證）和階段二的前端 Auth Context
2. 立即實施 Thread API 的使用者隔離（高風險項目）
3. 逐步完善登入 UI 和管理功能
4. 最後優化性能和添加進階功能（如雙重驗證）

---

## 附錄：關鍵程式碼片段

### A.1 JWT Middleware 完整實作
```python
# backend/deerflow/auth/middleware.py
from fastapi import Request, HTTPException
from deerflow.auth.jwt import decode_token

class AuthMiddleware:
    def __init__(self, app):
        self.app = app
    
    async def __call__(self, scope, receive, send):
        request = Request(scope)
        user = await get_current_user(request)
        
        # 注入使用者資訊到 state
        request.state.user = user
        
        return await self.app(scope, receive, send)
```

### A.2 Guest 線程自動清理任務
```python
# backend/deerflow/tasks/cleanup.py
import asyncio
from datetime import time

async def cleanup_guest_threads():
    """每天凌晨 3 點清理超過 7 天的 guest 線程"""
    store = get_store()
    
    async for item in store.search(THREADS_NS):
        thread_data = item.value
        if thread_data.get("metadata", {}).get("created_by_role") == "guest":
            created_at = thread_data.get("created_at", 0)
            if time.time() - created_at > 7 * 24 * 60 * 60:
                await store.delete(THREADS_NS, item.id)

# 使用 asyncio 調度器設定定時任務
```

---

**報告完成日期**: 2026-04-23  
**版本**: 1.0  
**作者**: AI Assistant
