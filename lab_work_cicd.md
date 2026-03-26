# Лабораторная работа №1

## 📌 Цель работы

1. Изучить принципы CI/CD и автоматизации сборки
2. Настроить автоматический pipeline для тестирования и сборки приложения
3. Создать Docker-образ и настроить его публикацию в registry
4. Настроить развертывание приложения в тестовую среду

## 📚 Теоретическая часть

### Краткие сведения

**CI/CD Pipeline** — это автоматизированная последовательность шагов, которая выполняется при каждом изменении кода.

**Основные этапы:**

```
┌─────────┐   ┌─────────┐   ┌─────────┐   ┌─────────┐   ┌─────────┐
│  Code   │ → │  Build  │ → │  Test   │ → │  Build  │ → │ Deploy  │
│  (Git)  │   │(npm i)  │   │(npm test)│  │ (Docker)│   │(staging)│
└─────────┘   └─────────┘   └─────────┘   └─────────┘   └─────────┘
```

**GitHub Actions** — платформа для автоматизации workflows, интегрированная в GitHub.

**Ключевые понятия:**

- **Workflow** — файл конфигурации pipeline (`.yml`)
- **Job** — набор шагов, выполняемых на одном runner
- **Step** — отдельная команда или action
- **Runner** — сервер, на котором выполняется job
- **Artifact** — файл, созданный в процессе выполнения (билд, лог и т.д.)

## 🛠️ Варианты заданий

### Вариант 1 (Базовый)

**Задача:** Настроить простой CI pipeline для Node.js приложения

**Требования:**

1. Создать репозиторий на GitHub
2. Добавить простое Express.js приложение
3. Настроить workflow с этапами:
   - Checkout кода
   - Установка Node.js
   - Установка зависимостей
   - Запуск тестов
4. Добавить сохранение артефактов сборки

**Ожидаемый результат:** При каждом push запускаются тесты

---

### Вариант 2 (Средний)

**Задача:** Настроить полный CI/CD pipeline с Docker

**Требования:**

1. Создать Express.js приложение с API
2. Написать unit-тесты (минимум 5 тестов)
3. Создать Dockerfile для приложения
4. Настроить workflow:
   - Линтинг кода (ESLint)
   - Запуск тестов
   - Сборка Docker образа
   - Push в Docker Hub
5. Настроить environment variables

**Ожидаемый результат:** Рабочий pipeline с Docker интеграцией

---

### Вариант 3 (Продвинутый)

**Задача:** Настроить production-ready pipeline с deployment

**Требования:**

1. Создать приложение с базой данных (PostgreSQL/MongoDB)
2. Написать тесты с coverage ≥ 80%
3. Настроить multi-stage Docker build
4. Настроить workflow:
   - Security scan зависимостей (npm audit, Snyk)
   - Параллельный запуск тестов
   - Build и push Docker образа с тегами
   - Deploy на staging среду
   - Manual deploy на production
5. Добавить уведомления (Slack/Telegram/Email)
6. Настроить health checks

**Ожидаемый результат:** Полноценный CI/CD pipeline с deployment

## 📝 Пошаговая инструкция

### Часть 1: Подготовка проекта

#### Шаг 1.1: Создание репозитория

```bash
# Создайте директорию для проекта
mkdir my-cicd-app
cd my-cicd-app

# Инициализируйте Git репозиторий
git init

# Создайте репозиторий на GitHub и добавьте remote
git remote add origin https://github.com/USERNAME/my-cicd-app.git
```

#### Шаг 1.2: Создание Express.js приложения

**Файл: `package.json`**

```json
{
  "name": "my-cicd-app",
  "version": "1.0.0",
  "description": "Приложение для демонстрации CI/CD",
  "main": "src/index.js",
  "scripts": {
    "start": "node src/index.js",
    "dev": "nodemon src/index.js",
    "test": "jest --coverage",
    "lint": "eslint src/",
    "build": "echo 'Build completed'"
  },
  "dependencies": {
    "express": "^4.18.2"
  },
  "devDependencies": {
    "jest": "^29.0.0",
    "eslint": "^8.0.0",
    "nodemon": "^3.0.0"
  },
  "engines": {
    "node": ">=18.0.0"
  }
}
```

**Файл: `src/index.js`**

```javascript
const express = require('express');
const app = express();
const PORT = process.env.PORT || 3000;

app.use(express.json());

// Health check endpoint
app.get('/health', (req, res) => {
  res.status(200).json({ status: 'ok', timestamp: new Date().toISOString() });
});

// API endpoint
app.get('/api/info', (req, res) => {
  res.json({
    name: 'My CI/CD App',
    version: '1.0.0',
    environment: process.env.NODE_ENV || 'development'
  });
});

// Пример API с параметрами
app.get('/api/greet/:name', (req, res) => {
  const { name } = req.params;
  if (!name || name.length < 2) {
    return res.status(400).json({ error: 'Invalid name' });
  }
  res.json({ message: `Hello, ${name}!` });
});

// POST endpoint
app.post('/api/echo', (req, res) => {
  res.json({ received: req.body });
});

app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});

module.exports = app;
```

#### Шаг 1.3: Создание тестов

**Файл: `tests/app.test.js`**

```javascript
const app = require('../src/index');

describe('Express App API Tests', () => {
  let server;
  
  beforeAll(() => {
    server = app.listen(3001);
  });
  
  afterAll((done) => {
    server.close(done);
  });
  
  test('GET /health возвращает статус ok', async () => {
    const response = await fetch('http://localhost:3001/health');
    const data = await response.json();
    expect(response.status).toBe(200);
    expect(data.status).toBe('ok');
  });
  
  test('GET /api/info возвращает информацию о приложении', async () => {
    const response = await fetch('http://localhost:3001/api/info');
    const data = await response.json();
    expect(response.status).toBe(200);
    expect(data.name).toBe('My CI/CD App');
    expect(data.version).toBe('1.0.0');
  });
  
  test('GET /api/greet/:name возвращает приветствие', async () => {
    const response = await fetch('http://localhost:3001/api/greet/Aliya');
    const data = await response.json();
    expect(response.status).toBe(200);
    expect(data.message).toBe('Hello, Aliya!');
  });
  
  test('GET /api/greet/:name с пустым именем возвращает ошибку', async () => {
    const response = await fetch('http://localhost:3001/api/greet/');
    expect(response.status).toBe(400);
  });
  
  test('POST /api/echo возвращает полученные данные', async () => {
    const response = await fetch('http://localhost:3001/api/echo', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ test: 'data' })
    });
    const data = await response.json();
    expect(response.status).toBe(200);
    expect(data.received.test).toBe('data');
  });
});
```

**Файл: `jest.config.js`**

```javascript
module.exports = {
  testEnvironment: 'node',
  coverageDirectory: 'coverage',
  collectCoverageFrom: ['src/**/*.js'],
  testMatch: ['**/tests/**/*.test.js'],
  verbose: true,
  forceExit: true,
  detectOpenHandles: true
};
```

#### Шаг 1.4: Создание Dockerfile

**Файл: `Dockerfile`**

```dockerfile
# Stage 1: Build
FROM node:18-alpine AS builder

WORKDIR /app

# Копируем файлы зависимостей
COPY package*.json ./

# Устанавливаем зависимости
RUN npm ci --only=production

# Копируем исходный код
COPY src/ ./src/

# Stage 2: Production
FROM node:18-alpine

# Создаем non-root пользователя
RUN addgroup -g 1001 -S nodejs && \
    adduser -S nodejs -u 1001

WORKDIR /app

# Копируем из builder stage
COPY --from=builder --chown=nodejs:nodejs /app/node_modules ./node_modules
COPY --from=builder --chown=nodejs:nodejs /app/src ./src

# Переключаемся на non-root пользователя
USER nodejs

# Открываем порт
EXPOSE 3000

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD wget --no-verbose --tries=1 --spider http://localhost:3000/health || exit 1

# Запускаем приложение
CMD ["node", "src/index.js"]
```

**Файл: `.dockerignore`**

```
node_modules
npm-debug.log
.git
.gitignore
*.md
.env
.env.*
tests/
coverage/
.dockerignore
Dockerfile

```

### Часть 2: Настройка CI/CD Pipeline

#### Шаг 2.1: Создание базового workflow

**Файл: `.github/workflows/ci.yml`**

```yaml
name: CI Pipeline

# Триггеры запуска
on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

# Основная задача
jobs:
  build-and-test:
    runs-on: ubuntu-latest
  
    steps:
      # 1. Checkout кода
      - name: Checkout repository
        uses: actions/checkout@v4
  
      # 2. Установка Node.js
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '18'
          cache: 'npm'
  
      # 3. Установка зависимостей
      - name: Install dependencies
        run: npm ci
  
      # 4. Линтинг
      - name: Run ESLint
        run: npm run lint
        continue-on-error: true
  
      # 5. Запуск тестов
      - name: Run tests
        run: npm test
  
      # 6. Сохранение артефактов
      - name: Upload coverage artifacts
        uses: actions/upload-artifact@v4
        with:
          name: coverage-report
          path: coverage/
          retention-days: 7
```

#### Шаг 2.2: Добавление Docker workflow

**Файл: `.github/workflows/docker.yml`**

```yaml
name: Docker Build and Push

on:
  push:
    branches: [ main ]
    tags:
      - 'v*'
  pull_request:
    branches: [ main ]

env:
  REGISTRY: docker.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  docker:
    runs-on: ubuntu-latest
  
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
  
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '18'
          cache: 'npm'
  
      - name: Install dependencies
        run: npm ci
  
      - name: Run tests before build
        run: npm test
  
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3
  
      - name: Login to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}
        # Только если не pull request
        if: github.event_name != 'pull_request'
  
      - name: Extract metadata
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
          tags: |
            type=ref,event=branch
            type=ref,event=pr
            type=semver,pattern={{version}}
            type=sha,prefix=sha-
  
      - name: Build and push Docker image
        uses: docker/build-push-action@v5
        with:
          context: .
          push: ${{ github.event_name != 'pull_request' }}
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
```

#### Шаг 2.3: Продвинутый workflow с deployment

**Файл: `.github/workflows/full-cicd.yml`**

```yaml
name: Full CI/CD Pipeline

on:
  push:
    branches: [ main, develop ]
    tags: [ 'v*' ]
  pull_request:
    branches: [ main ]

env:
  REGISTRY: docker.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  # ========== SECURITY & QUALITY ==========
  security-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
  
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '18'
          cache: 'npm'
  
      - name: Install dependencies
        run: npm ci
  
      - name: Run security audit
        run: npm audit --audit-level=high
        continue-on-error: true
  
      - name: Snyk Security Scan
        uses: snyk/actions/node@master
        continue-on-error: true
        env:
          SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}

  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
  
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '18'
          cache: 'npm'
  
      - name: Install dependencies
        run: npm ci
  
      - name: Run ESLint
        run: npm run lint

  # ========== TESTS ==========
  test:
    runs-on: ubuntu-latest
    needs: [security-scan, lint]
  
    strategy:
      matrix:
        node-version: [16, 18, 20]
      fail-fast: false
  
    steps:
      - uses: actions/checkout@v4
  
      - name: Setup Node.js ${{ matrix.node-version }}
        uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}
          cache: 'npm'
  
      - name: Install dependencies
        run: npm ci
  
      - name: Run tests
        run: npm test
        env:
          CI: true
  
      - name: Upload coverage
        uses: actions/upload-artifact@v4
        if: matrix.node-version == 18
        with:
          name: coverage-node-${{ matrix.node-version }}
          path: coverage/
          retention-days: 7

  # ========== BUILD ==========
  build:
    runs-on: ubuntu-latest
    needs: [test]
    outputs:
      version: ${{ steps.version.outputs.version }}
  
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
  
      - name: Get version
        id: version
        run: echo "version=$(node -p "require('./package.json').version")" >> $GITHUB_OUTPUT
  
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '18'
          cache: 'npm'
  
      - name: Install dependencies
        run: npm ci
  
      - name: Build application
        run: npm run build
  
      - name: Upload build artifacts
        uses: actions/upload-artifact@v4
        with:
          name: dist
          path: |
            src/
            package.json
            package-lock.json
          retention-days: 7
  
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3
  
      - name: Login to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}
        if: github.event_name != 'pull_request'
  
      - name: Extract metadata
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
          tags: |
            type=ref,event=branch
            type=semver,pattern={{version}}
            type=semver,pattern={{major}}.{{minor}}
            type=sha,prefix=sha-
            type=raw,value=latest,enable=${{ github.ref == 'refs/heads/main' }}
  
      - name: Build and push Docker image
        uses: docker/build-push-action@v5
        with:
          context: .
          push: ${{ github.event_name != 'pull_request' }}
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

  # ========== DEPLOY TO STAGING ==========
  deploy-staging:
    runs-on: ubuntu-latest
    needs: [build]
    if: github.ref == 'refs/heads/develop'
    environment: staging
  
    steps:
      - name: Deploy to staging
        run: |
          echo "🚀 Deploying to staging environment..."
          echo "Image: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:${{ needs.build.outputs.version }}"
          # Здесь будет команда деплоя (kubectl, docker-compose, и т.д.)
          echo "✅ Staging deployment completed!"
  
      - name: Health check
        run: |
          echo "🏥 Running health checks..."
          # curl -f https://staging.your-app.com/health || exit 1
          echo "✅ Health checks passed!"

  # ========== DEPLOY TO PRODUCTION ==========
  deploy-production:
    runs-on: ubuntu-latest
    needs: [deploy-staging, build]
    if: startsWith(github.ref, 'refs/tags/v')
    environment: production
  
    steps:
      - name: Deploy to production
        run: |
          echo "🚀 Deploying to PRODUCTION environment..."
          echo "Image: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:${{ needs.build.outputs.version }}"
          echo "✅ Production deployment completed!"
  
      - name: Create GitHub Release
        uses: actions/create-release@v1
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        with:
          tag_name: ${{ github.ref }}
          release_name: Release ${{ github.ref }}
          draft: false
          prerelease: false

  # ========== NOTIFICATIONS ==========
  notify:
    runs-on: ubuntu-latest
    needs: [deploy-production]
    if: always()
  
    steps:
      - name: Send notification
        run: |
          echo "📧 Sending notification..."
          echo "Status: ${{ needs.deploy-production.result }}"
          echo "Repository: ${{ github.repository }}"
          echo "Branch: ${{ github.ref }}"
          echo "Commit: ${{ github.sha }}"
```

### Часть 3: Настройка секретов и окружений

#### Шаг 3.1: Добавление secrets

1. Перейдите в репозиторий на GitHub
2. **Settings** → **Secrets and variables** → **Actions**
3. Добавьте следующие secrets:


| Secret            | Описание                                | Пример                  |
| ----------------- | ----------------------------------------------- | ----------------------------- |
| `DOCKER_USERNAME` | Логин Docker Hub                           | `myusername`                  |
| `DOCKER_PASSWORD` | Пароль/токен Docker Hub              | `ghp_xxxx...`                 |
| `SNYK_TOKEN`      | Токен для Snyk (опционально) | Получите на snyk.io |

#### Шаг 3.2: Настройка environments

1. **Settings** → **Environments**
2. Создайте environment **staging**:
   - Branch: `develop`
3. Создайте environment **production**:
   - Branch: `main`
   - Required reviewers: добавьте ревьюеров
   - Wait timer: 5 минут (опционально)

### Часть 4: Тестирование pipeline

#### Шаг 4.1: Проверка CI workflow

```bash
# Сделайте коммит и push
git add .
git commit -m "feat: initial commit with CI setup"
git push origin main

# Проверьте Actions tab на GitHub
```

#### Шаг 4.2: Чеклист проверки

- [ ]  Workflow запустился автоматически
- [ ]  Все шаги выполнены успешно (зелёные галочки)
- [ ]  Тесты прошли
- [ ]  Артефакты сохранены
- [ ]  Docker образ собран (если не PR)
- [ ]  Docker образ отправлен в registry


## 📄 Требования к отчету

### Структура отчета

1. **Титульный лист**

   - Название ВУЗа
   - Тема лабораторной работы
   - ФИО студента, группа
   - ФИО преподавателя
   - Дата
2. **Цель работы** (1-2 предложения)
3. **Ход работы**

   - Скриншоты workflow (успешное выполнение)
   - Скриншоты тестов с coverage
   - Скриншот Docker Hub с образом
   - Скриншоты environments
4. **Листинг кода**

   - Основные файлы проекта
   - Конфигурация workflow
   - Dockerfile
5. **Выводы**

   - Что изучили
   - Какие возникли проблемы и как решили
   - Что можно улучшить

### Пример выводов

> В ходе выполнения лабораторной работы я изучил принципы CI/CD и настроил автоматический pipeline для веб-приложения.
>
> **Что было сделано:**
>
> - Создано Express.js приложение с API endpoints
> - Написано 5 unit-тестов с coverage 85%
> - Настроен GitHub Actions workflow с этапами: lint, test, build
> - Создан multi-stage Dockerfile
> - Настроена публикация образов в Docker Hub
> - Настроены environments для staging и production
>
> **Проблемы и решения:**
>
> - Проблема: Тесты не запускались в CI. Решение: Добавил флаг CI=true
> - Проблема: Docker образ не пушился. Решение: Настроил secrets для Docker Hub
>
> **Что можно улучшить:**
>
> - Добавить integration тесты с базой данных
> - Настроить уведомления в Telegram
> - Добавить auto-deploy при создании тега

---

## 🔧 Дополнительные задания (по желанию)

### Задание A: Интеграция с базой данных

Добавьте PostgreSQL и настройте integration тесты:

```yaml
# В workflow добавьте сервисы
services:
  postgres:
    image: postgres:15
    env:
      POSTGRES_USER: test
      POSTGRES_PASSWORD: test
      POSTGRES_DB: test_db
    options: >-
      --health-cmd pg_isready
      --health-interval 10s
      --health-timeout 5s
      --health-retries 5
```

### Задание B: Уведомления в Telegram

```yaml
- name: Telegram Notification
  uses: appleboy/telegram-action@master
  with:
    to: ${{ secrets.TELEGRAM_CHAT_ID }}
    token: ${{ secrets.TELEGRAM_TOKEN }}
    message: |
      Deployment ${{ job.status }}
      Repository: ${{ github.repository }}
      Branch: ${{ github.ref }}
```

### Задание C: Auto-merge для Dependabot

```yaml
# .github/dependabot.yml
version: 2
updates:
  - package-ecosystem: "npm"
    directory: "/"
    schedule:
      interval: "weekly"
    open-pull-requests-limit: 5
```

---

## 📚 Полезные ресурсы

### Документация

- [GitHub Actions Docs](https://docs.github.com/en/actions)
- [Docker Documentation](https://docs.docker.com/)
- [Jest Documentation](https://jestjs.io/)
- [Express.js Guide](https://expressjs.com/)

### Примеры репозиториев

- [actions/starter-workflows](https://github.com/actions/starter-workflows)
- [docker/build-push-action](https://github.com/docker/build-push-action)

### Инструменты

- [Docker Hub](https://hub.docker.com/)
- [Snyk](https://snyk.io/) — security scan
- [Codecov](https://codecov.io/) — coverage reports
- [Shield.io](https://shields.io/) — badges для README

---

## ❓ Контрольные вопросы

1. Что такое CI/CD и в чём разница между Continuous Integration и Continuous Deployment?
2. Какие основные этапы CI/CD pipeline вы знаете?
3. Для чего нужен Dockerfile и что такое multi-stage build?
4. Как в GitHub Actions передавать секретные данные?
5. Что такое environments и зачем они нужны?
6. Как кэшировать зависимости в GitHub Actions?
7. В чём разница между `npm install` и `npm ci`?
8. Как настроить ручной запуск workflow?
9. Что такое artifacts и для чего они используются?
10. Как настроить автоматический деплой только для тегов?

*
