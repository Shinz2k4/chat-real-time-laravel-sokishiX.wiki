# SokishiX - Real-time Chat Application Wiki

## 📋 Mục lục
1. [Tổng quan dự án](#tổng-quan-dự-án)
2. [Kiến trúc hệ thống](#kiến-trúc-hệ-thống)
3. [Tính năng chính](#tính-năng-chính)
4. [Công nghệ sử dụng](#công-nghệ-sử-dụng)
5. [Hướng dẫn cài đặt](#hướng-dẫn-cài-đặt)
6. [API Documentation](#api-documentation)
7. [WebSocket Events](#websocket-events)
8. [Quy trình Sprint Meeting](#quy-trình-sprint-meeting)
9. [Hướng dẫn phát triển](#hướng-dẫn-phát-triển)
10. [Troubleshooting](#troubleshooting)
11. [Ảnh demo](#ảnh-demo)
---

## 🎯 Tổng quan dự án

**SokishiX** là một ứng dụng chat real-time hiện đại được xây dựng với Laravel và Vue.js. Ứng dụng cung cấp trải nghiệm trò chuyện mượt mà, an toàn và đơn giản trên mọi thiết bị.

### Mục tiêu dự án
- Tạo nền tảng chat real-time hiệu suất cao
- Cung cấp giao diện người dùng thân thiện và hiện đại
- Đảm bảo bảo mật và quyền riêng tư
- Hỗ trợ đa nền tảng (web, mobile-responsive)

### Đối tượng người dùng
- Cá nhân muốn trò chuyện với bạn bè
- Nhóm nhỏ cần giao tiếp nhanh chóng
- Tổ chức cần giải pháp chat nội bộ

---

## 🏗️ Kiến trúc hệ thống

### Backend Architecture
```
Laravel 9.x
├── API Controllers (RESTful)
├── WebSocket Service (Pusher)
├── MongoDB Database
├── Event Broadcasting
└── Authentication (Sanctum)
```

### Frontend Architecture
```
Vue.js 3.x
├── Component-based UI
├── Real-time WebSocket
├── State Management
└── Responsive Design
```

### Database Schema
- **Users**: Thông tin người dùng và xác thực
- **Messages**: Tin nhắn và metadata
- **FriendRequests**: Yêu cầu kết bạn
- **Sessions**: Quản lý phiên đăng nhập

### Real-time Communication
- **Pusher WebSocket**: Kết nối real-time
- **Private Channels**: Bảo mật tin nhắn
- **Presence Channels**: Trạng thái online/offline
- **Event Broadcasting**: Laravel Events

---

## ✨ Tính năng chính

### 🔐 Xác thực và Bảo mật
- Đăng ký/Đăng nhập với email
- Xác thực 2 lớp (có thể mở rộng)
- Quản lý phiên đăng nhập an toàn
- Bảo vệ CSRF và XSS

### 👥 Quản lý Bạn bè
- Tìm kiếm người dùng
- Gửi yêu cầu kết bạn
- Chấp nhận/Từ chối yêu cầu
- Quản lý danh sách bạn bè
- Hủy kết bạn

### 💬 Chat Real-time
- Tin nhắn tức thời
- Chỉnh sửa hồ sơ cá nhân
- Upload ảnh đại diện (Cloudinary)
- Trạng thái đang gõ
- Đánh dấu đã đọc
- Trạng thái online/offline

### 🎨 Giao diện người dùng
- Thiết kế responsive
- Dark/Light theme (có thể mở rộng)
- Emoji picker
- Giao diện hiện đại với Bootstrap 5
- Font chữ Inter

### 📱 Tính năng nâng cao
- Cache thông minh cho hiệu suất
- Performance monitoring
- File upload với Cloudinary
- WebSocket connection management
- Error handling và logging

---

## 🛠️ Công nghệ sử dụng

### Backend
- **Laravel 9.x**: PHP Framework
- **MongoDB**: NoSQL Database
- **Pusher**: WebSocket Service
- **Laravel Sanctum**: API Authentication
- **Cloudinary**: Image Management
- **Docker**: Containerization

### Frontend
- **Vue.js 3.x**: JavaScript Framework
- **Bootstrap 5**: CSS Framework
- **Tailwind CSS**: Utility-first CSS
- **Vite**: Build Tool
- **Axios**: HTTP Client
- **Laravel Echo**: WebSocket Client

### DevOps & Tools
- **Docker Compose**: Multi-container orchestration
- **Nginx**: Web Server
- **PHP-FPM**: PHP Process Manager
- **Node.js**: Frontend build environment
- **Git**: Version Control

### Dependencies
```json
// Backend (composer.json)
{
  "laravel/framework": "^9.19",
  "mongodb/laravel-mongodb": "^3.9",
  "pusher/pusher-php-server": "^7.0.0",
  "laravel/sanctum": "^3.0",
  "cloudinary-labs/cloudinary-laravel": "^2.1"
}

// Frontend (package.json)
{
  "vue": "^3.2.37",
  "bootstrap": "^5.2.1",
  "tailwindcss": "^3.1.8",
  "pusher-js": "^7.4.0",
  "laravel-echo": "^1.14.0"
}
```

---

## 🚀 Hướng dẫn cài đặt

### Yêu cầu hệ thống
- Docker Desktop (WSL2 recommended cho Windows)
- PowerShell hoặc Terminal
- MongoDB Atlas account (hoặc MongoDB local)

### Cài đặt với Docker (Không Khuyến nghị -- request chậm)

#### 1. Clone repository
```bash
git clone <repository-url>
cd chat-real-time-laravel-sokishiX
```

#### 2. Cấu hình môi trường
```bash
# Copy file cấu hình
Copy-Item .env.example .env

# Chỉnh sửa .env
APP_URL=http://localhost
DB_CONNECTION=mongodb
MONGODB_DSN=mongodb+srv://<username>:<password>@<cluster>.<hash>.mongodb.net
MONGODB_DATABASE=laravel_chat
VITE_HOST=0.0.0.0
```

#### 3. Build và chạy containers
```bash
# Build containers
docker compose build --no-cache app

# Start services
docker compose up -d

# Install dependencies
docker compose exec app git config --global --add safe.directory /var/www/html
docker compose run --rm app composer install --no-interaction --prefer-dist --no-progress
docker compose exec app php artisan key:generate
docker compose exec app php artisan config:clear
docker compose exec app php artisan cache:clear
docker compose exec app php artisan config:cache
```

#### 4. Truy cập ứng dụng
- **Web App**: http://localhost
- **API**: http://localhost/api

### Cài đặt Native (Không dùng Docker -- Nhanh hơn)

#### Yêu cầu
- PHP 8.2+ với extensions: mbstring, bcmath, intl, openssl, pdo, mongodb
- Composer 2.x
- Node.js 18.x và npm
- MongoDB (local hoặc Atlas)

#### Các bước
```bash
# 1. Cài đặt dependencies
composer install --no-interaction --prefer-dist --no-progress
npm install

# 2. Cấu hình
cp .env.example .env
# Chỉnh sửa .env với thông tin MongoDB

# 3. Generate key và migrate
php artisan key:generate
php artisan migrate

# 4. Build frontend
npm run dev

# 5. Chạy server
php artisan serve --host=0.0.0.0 --port=8000
```

### Cài đặt Production

```bash
# Optimize Laravel
php artisan config:cache
php artisan route:cache
php artisan view:cache
composer dump-autoload --optimize

# Build frontend
npm run build
```

---

## 📚 API Documentation

### Authentication Endpoints
```http
POST /register
POST /login
POST /logout
GET  /user
```

### Friends Management
```http
GET  /friends/search?q={query}           # Tìm kiếm người dùng
POST /friends/send                       # Gửi yêu cầu kết bạn
GET  /friends/incoming                   # Yêu cầu đến
GET  /friends/outgoing                   # Yêu cầu đã gửi
POST /friends/respond                    # Phản hồi yêu cầu
GET  /friends                           # Danh sách bạn bè
POST /friends/unfriend                   # Hủy kết bạn
```

### Chat & Messaging
```http
GET  /contacts                          # Danh sách liên hệ
GET  /contacts/preload                  # Preload conversations
POST /conversation/send                 # Gửi tin nhắn
GET  /conversation/{id}                 # Lấy tin nhắn
```

### WebSocket
```http
GET  /websocket/info                    # Thông tin kết nối
POST /websocket/test                    # Test connection
POST /websocket/typing                  # Gửi typing indicator
POST /websocket/read                    # Đánh dấu đã đọc
POST /websocket/online                  # Cập nhật trạng thái
GET  /websocket/preload-realtime        # Preload với real-time
```

### Profile Management
```http
GET  /profile                          # Xem profile
GET  /profile/edit                     # Form chỉnh sửa
PUT  /profile/update                   # Cập nhật profile
```

---

## 🔌 WebSocket Events

### Client → Server Events
```javascript
// Gửi tin nhắn
{
  "event": "new_message",
  "data": {
    "to": "user_id",
    "text": "Nội dung tin nhắn"
  }
}

// Typing indicator
{
  "event": "typing",
  "data": {
    "to": "user_id",
    "is_typing": true
  }
}

// Đánh dấu đã đọc
{
  "event": "message_read",
  "data": {
    "message_id": "message_id"
  }
}
```

### Server → Client Events
```javascript
// Tin nhắn mới
{
  "event": "new_message",
  "data": {
    "message": {...},
    "from_contact": {...}
  }
}

// Typing indicator
{
  "event": "typing",
  "data": {
    "from_user_id": "user_id",
    "is_typing": true,
    "timestamp": "2024-01-01T00:00:00Z"
  }
}

// Trạng thái online
{
  "event": "user_status",
  "data": {
    "user_id": "user_id",
    "is_online": true,
    "timestamp": "2024-01-01T00:00:00Z"
  }
}
```

---

## 🎯 Quy trình Sprint Meeting

### Sprint Planning Meeting

#### Mục đích
Lập kế hoạch cho sprint tiếp theo, ước tính công việc và phân công nhiệm vụ.

#### Thành phần tham gia
- Product Owner
- Scrum Master
- Development Team
- Stakeholders (nếu cần)

#### Thời gian
- **Tần suất**: 2 tuần/lần
- **Thời lượng**: 2-4 giờ
- **Thời điểm**: Đầu mỗi sprint

#### Quy trình

##### 1. Chuẩn bị (30 phút)
- [ ] Review Product Backlog
- [ ] Chuẩn bị User Stories
- [ ] Kiểm tra Definition of Done
- [ ] Cập nhật Sprint Goal

##### 2. Sprint Goal Definition (15 phút)
- [ ] Xác định mục tiêu sprint
- [ ] Đảm bảo mục tiêu có thể đo lường được
- [ ] Thống nhất với team

##### 3. Story Selection (60-90 phút)
- [ ] Review User Stories từ Product Backlog
- [ ] Ước tính story points (Fibonacci: 1,2,3,5,8,13,21)
- [ ] Chọn stories phù hợp với velocity
- [ ] Đảm bảo stories đáp ứng Definition of Ready

##### 4. Task Breakdown (30-45 phút)
- [ ] Chia nhỏ stories thành tasks
- [ ] Ước tính thời gian cho từng task
- [ ] Xác định dependencies
- [ ] Phân công ownership

##### 5. Sprint Commitment (15 phút)
- [ ] Team cam kết hoàn thành sprint goal
- [ ] Xác nhận capacity và availability
- [ ] Điều chỉnh scope nếu cần

#### Deliverables
- [ ] Sprint Goal
- [ ] Sprint Backlog
- [ ] Task assignments
- [ ] Sprint timeline
- [ ] Risk assessment

### Daily Standup Meeting

#### Mục đích
Đồng bộ tiến độ, xác định blockers và cập nhật kế hoạch.

#### Thời gian
- **Tần suất**: Hàng ngày
- **Thời lượng**: 15 phút
- **Thời điểm**: Cùng giờ mỗi ngày (thường 9:00 AM)

#### Format (3 câu hỏi)
1. **Hôm qua tôi đã làm gì?**
2. **Hôm nay tôi sẽ làm gì?**
3. **Có gì cản trở không?**

#### Quy tắc
- [ ] Đứng trong meeting
- [ ] Tập trung vào progress, không phải problems
- [ ] Nếu có vấn đề, discuss sau meeting
- [ ] Update task status trên board

### Sprint Review Meeting

#### Mục đích
Demo sản phẩm, thu thập feedback và cập nhật Product Backlog.

#### Thời gian
- **Tần suất**: Cuối mỗi sprint
- **Thời lượng**: 1-2 giờ
- **Thành phần**: Team + Stakeholders

#### Quy trình

##### 1. Sprint Summary (15 phút)
- [ ] Tóm tắt sprint goal
- [ ] Báo cáo completed stories
- [ ] Metrics và KPIs

##### 2. Product Demo (45-60 phút)
- [ ] Demo completed features
- [ ] Live testing với stakeholders
- [ ] Q&A session

##### 3. Feedback Collection (15 phút)
- [ ] Thu thập feedback
- [ ] Ghi nhận improvement suggestions
- [ ] Update requirements nếu cần

##### 4. Retrospective Planning (15 phút)
- [ ] Identify items cho retrospective
- [ ] Schedule retrospective meeting

### Sprint Retrospective Meeting

#### Mục đích
Cải thiện quy trình làm việc và team dynamics.

#### Thời gian
- **Tần suất**: Cuối mỗi sprint
- **Thời lượng**: 1 giờ
- **Thành phần**: Development Team only

#### Format (Start-Stop-Continue)

##### 1. Data Gathering (20 phút)
- [ ] **Start**: Những gì nên bắt đầu làm
- [ ] **Stop**: Những gì nên dừng lại
- [ ] **Continue**: Những gì nên tiếp tục

##### 2. Insights Generation (20 phút)
- [ ] Phân tích patterns
- [ ] Xác định root causes
- [ ] Prioritize improvements

##### 3. Action Items (20 phút)
- [ ] Tạo action items cụ thể
- [ ] Assign ownership
- [ ] Set deadlines
- [ ] Update team agreements

#### Templates

##### Sprint Planning Template
```
Sprint #X Planning Meeting
Date: [Date]
Duration: [Time]
Attendees: [List]

Sprint Goal:
[Clear, measurable goal]

Stories Selected:
- [Story 1] - [Points] - [Owner]
- [Story 2] - [Points] - [Owner]

Tasks Breakdown:
- [Task 1] - [Estimate] - [Owner]
- [Task 2] - [Estimate] - [Owner]

Risks & Dependencies:
- [Risk 1] - [Mitigation]
- [Dependency 1] - [Action]

Sprint Commitment:
Team commits to completing [X] story points
```

##### Daily Standup Template
```
Daily Standup - [Date]
Attendees: [List]

Yesterday's Progress:
- [Name]: [What was done]

Today's Plan:
- [Name]: [What will be done]

Blockers:
- [Name]: [Blocking issue] - [Action needed]

Action Items:
- [Item 1] - [Owner] - [Due date]
```

##### Sprint Review Template
```
Sprint #X Review Meeting
Date: [Date]
Duration: [Time]
Attendees: [List]

Sprint Goal Achievement:
[ ] Completed [ ] Partially [ ] Not achieved

Completed Stories:
- [Story 1] - [Demo notes]
- [Story 2] - [Demo notes]

Demo Results:
- [Feature 1]: [Feedback]
- [Feature 2]: [Feedback]

Stakeholder Feedback:
- [Feedback 1]
- [Feedback 2]

Next Sprint Priorities:
- [Priority 1]
- [Priority 2]
```

##### Retrospective Template
```
Sprint #X Retrospective
Date: [Date]
Duration: [Time]
Attendees: [Development Team]

What Went Well:
- [Item 1]
- [Item 2]

What Could Be Improved:
- [Item 1]
- [Item 2]

Action Items:
- [Action 1] - [Owner] - [Due date]
- [Action 2] - [Owner] - [Due date]

Team Agreements:
- [Agreement 1]
- [Agreement 2]
```

---

## 👨‍💻 Hướng dẫn phát triển

### Development Workflow

#### 1. Branch Strategy
```bash
main                 # Production branch
├── develop         # Development branch
├── feature/xxx     # Feature branches
├── bugfix/xxx      # Bug fix branches
└── hotfix/xxx      # Hot fix branches
```

#### 2. Git Workflow
```bash
# Tạo feature branch
git checkout -b feature/new-feature

# Commit changes
git add .
git commit -m "feat: add new feature"

# Push và tạo PR
git push origin feature/new-feature
# Tạo Pull Request trên GitHub/GitLab
```

#### 3. Code Standards
- **PHP**: PSR-12 coding standard
- **JavaScript**: ESLint + Prettier
- **Vue.js**: Vue style guide
- **CSS**: BEM methodology

#### 4. Testing Strategy
```bash
# Backend tests
php artisan test

# Frontend tests
npm run test

# E2E tests
npm run test:e2e
```

### Development Environment Setup

#### 1. IDE Configuration
- **VS Code**: Recommended extensions
  - Laravel Extension Pack
  - Vue Language Features (Volar)
  - PHP Intelephense
  - MongoDB for VS Code

#### 2. Debugging
```bash
# Laravel debugging
php artisan tinker

# Vue.js debugging
# Install Vue DevTools browser extension

# WebSocket debugging
# Use browser Network tab > WS
```

#### 3. Performance Monitoring
- Laravel Telescope (development)
- Laravel Debugbar
- Browser DevTools
- MongoDB Compass

### Code Review Process

#### 1. Pull Request Template
```markdown
## Description
[Brief description of changes]

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Testing
- [ ] Unit tests pass
- [ ] Integration tests pass
- [ ] Manual testing completed

## Checklist
- [ ] Code follows style guidelines
- [ ] Self-review completed
- [ ] Documentation updated
- [ ] No console.log statements
```

#### 2. Review Criteria
- [ ] Code quality và readability
- [ ] Performance implications
- [ ] Security considerations
- [ ] Test coverage
- [ ] Documentation updates

### Deployment Process

#### 1. Staging Deployment
```bash
# Deploy to staging
git checkout develop
git pull origin develop
docker compose -f docker-compose.staging.yml up -d
```

#### 2. Production Deployment
```bash
# Deploy to production
git checkout main
git pull origin main
docker compose -f docker-compose.prod.yml up -d
```

#### 3. Rollback Process
```bash
# Rollback to previous version
git checkout [previous-commit]
docker compose down
docker compose up -d
```

---
## Ảnh Demo
<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/0cd46fde-334a-41c4-9cc4-ecfcd6f37087" />
<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/38219400-026c-4281-9bb4-8a78bd036374" />
<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/35acec5e-3af7-45b1-ad97-f931c8639b58" />
<img width="1916" height="1078" alt="image" src="https://github.com/user-attachments/assets/64061fd5-9441-44ea-9c87-43424338bcf0" />
<img width="1918" height="1073" alt="image" src="https://github.com/user-attachments/assets/9fa8beb9-0a28-4757-9290-030db3a75d33" />
<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/477ba4e2-c085-45d8-b9e5-965c9648c726" />

---
## 🔧 Troubleshooting

### Common Issues

#### 1. Docker Issues
```bash
# Container không start
docker compose logs app
docker compose restart app

# Permission issues
docker compose exec app chown -R www-data:www-data storage
```

#### 2. MongoDB Connection
```bash
# Test connection
docker compose exec app php -r "try{ new MongoDB\\Driver\\Manager(getenv('MONGODB_DSN')); echo 'OK'; }catch(Throwable \$e){ echo \$e->getMessage(); }"

# Check MongoDB extension
docker compose exec app php -m | grep mongodb
```

#### 3. WebSocket Issues
```bash
# Test Pusher connection
curl -X POST http://localhost/websocket/test

# Check broadcasting config
docker compose exec app php artisan config:show broadcasting
```

#### 4. Frontend Build Issues
```bash
# Clear cache
npm run dev -- --force

# Reinstall dependencies
rm -rf node_modules package-lock.json
npm install
```

### Performance Optimization

#### 1. Laravel Optimization
```bash
# Cache optimization
php artisan config:cache
php artisan route:cache
php artisan view:cache
composer dump-autoload --optimize
```

#### 2. Database Optimization
- Index MongoDB collections
- Use MongoDB aggregation pipelines
- Implement query caching

#### 3. Frontend Optimization
- Code splitting
- Lazy loading components
- Image optimization
- Bundle analysis

### Monitoring & Logging

#### 1. Application Logs
```bash
# View Laravel logs
docker compose logs -f app

# View specific log files
docker compose exec app tail -f storage/logs/laravel.log
```

#### 2. Performance Monitoring
- Laravel Telescope
- MongoDB Profiler
- Browser Performance tab
- WebSocket connection monitoring

#### 3. Error Tracking
- Laravel Log channels
- Custom error handlers
- WebSocket error handling
- Frontend error boundaries

---

## 📞 Support & Contact

### Team Contacts
- **Project Lead**: [Name] - [Email]
- **Backend Lead**: [Name] - [Email]
- **Frontend Lead**: [Name] - [Email]
- **DevOps**: [Name] - [Email]

### Resources
- **Documentation**: [Wiki Link]
- **API Docs**: [Swagger/Postman]
- **Issue Tracker**: [GitHub Issues]
- **Slack Channel**: #sokishix-dev

### Contributing
Xem [CONTRIBUTING.md](CONTRIBUTING.md) để biết cách đóng góp vào dự án.
