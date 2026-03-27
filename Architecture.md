# Architecture.md

## 1. System Overview

### 1.1. Mô tả tổng quan hệ thống
Hệ thống được xây dựng nhằm hỗ trợ **tạo sinh và quản lý ngân hàng câu hỏi trắc nghiệm** phục vụ sinh viên các khoa thuộc **khối ngành kỹ thuật trong giáo dục đại học**. Trọng tâm của hệ thống là kết hợp **kiến trúc microservice**, **nền tảng quản lý thông điệp RabbitMQ** và **trí tuệ nhân tạo tạo sinh (Generative AI)** để tự động hóa một phần quy trình xây dựng ngân hàng câu hỏi từ tài liệu học tập.

Về mặt nghiệp vụ, hệ thống cho phép giảng viên hoặc người quản trị:
- tải lên tài liệu học tập theo môn học hoặc chủ đề;
- yêu cầu hệ thống phân tích nội dung và tạo sinh câu hỏi trắc nghiệm;
- rà soát, chỉnh sửa, phê duyệt và lưu trữ câu hỏi vào ngân hàng đề;
- tổ chức đề thi, sinh đề theo tiêu chí môn học, chủ đề và độ khó;
- theo dõi lịch sử làm bài, kết quả và hiệu quả sử dụng ngân hàng câu hỏi.

Điểm khác biệt của hệ thống nằm ở việc sử dụng **RabbitMQ** để tổ chức giao tiếp bất đồng bộ giữa các dịch vụ. Các tác vụ tốn thời gian như phân tích tài liệu, gọi mô hình AI, sinh câu hỏi hoặc gửi thông báo không làm chậm luồng xử lý chính của người dùng. Điều này đặc biệt phù hợp với bài toán tạo sinh nội dung giáo dục, nơi một yêu cầu có thể cần nhiều bước xử lý và thời gian phản hồi không nên phụ thuộc hoàn toàn vào giao diện người dùng.

### 1.2. Mục tiêu của hệ thống
Tài liệu kiến trúc này bám sát mục tiêu của đề tài nghiên cứu:

> **Nghiên cứu và ứng dụng nền tảng quản lý thông điệp RabbitMQ kết hợp với trí tuệ nhân tạo tạo sinh (Generative AI) nhằm hỗ trợ tạo sinh và quản lý ngân hàng câu hỏi trắc nghiệm phục vụ sinh viên các khoa thuộc khối ngành kỹ thuật trong giáo dục đại học.**

Từ mục tiêu chính trên, hệ thống hướng tới các mục tiêu cụ thể sau:
- Xây dựng mô hình phần mềm có khả năng **mở rộng**, **linh hoạt** và **dễ bảo trì** thông qua kiến trúc microservice.
- Ứng dụng **RabbitMQ** để tổ chức giao tiếp bất đồng bộ giữa các thành phần, giúp hệ thống ổn định hơn khi tải tăng cao.
- Tích hợp **Generative AI** để hỗ trợ tự động tạo câu hỏi trắc nghiệm từ nội dung học tập.
- Hỗ trợ quản lý ngân hàng câu hỏi theo **môn học**, **chủ đề**, **độ khó**, **đáp án** và **đề thi**.
- Tạo nền tảng để phát triển phiên bản thử nghiệm phục vụ hoạt động dạy học, ôn tập và đánh giá trong giáo dục đại học.

### 1.3. Công nghệ sử dụng
Trong phạm vi tài liệu kiến trúc, hệ thống được mô tả theo một **stack công nghệ tham chiếu** phù hợp với định hướng của đề tài và mô hình microservice.

#### Frontend
- **Web Frontend**: React / Next.js
- **UI Library**: Ant Design hoặc Material UI
- **Chức năng chính**: giao diện cho giảng viên, quản trị viên và sinh viên; quản lý câu hỏi, đề thi, lịch sử sinh câu hỏi và kết quả làm bài.

#### Backend
- **Microservices**: Node.js (NestJS/Express) hoặc Java Spring Boot
- **API style**: RESTful API
- **Authentication**: JWT / Role-based Access Control
- **Chức năng chính**: xử lý nghiệp vụ, điều phối luồng dữ liệu, giao tiếp với RabbitMQ và cơ sở dữ liệu.

#### Database
- **PostgreSQL**
- Lưu trữ dữ liệu người dùng, môn học, câu hỏi, đáp án, đề thi, lượt làm bài và lịch sử xử lý.

#### Message Broker
- **RabbitMQ**
- Đảm nhiệm hàng đợi thông điệp, giúp các service giao tiếp bất đồng bộ và tách biệt trách nhiệm xử lý.

#### AI
- **AI Service / AI Worker**: Python + FastAPI
- **LLM / Generative AI**: mô hình ngôn ngữ lớn dùng để tóm tắt, phân tích nội dung và tạo sinh câu hỏi trắc nghiệm.
- **Tiền xử lý văn bản**: tách đoạn, làm sạch văn bản, tạo prompt, chuẩn hóa đầu ra trước khi lưu vào hệ thống.

---

## 2. System Architecture

### 2.1. Kiến trúc tổng thể
Hệ thống được thiết kế theo mô hình **microservice kết hợp message broker**. Frontend gửi yêu cầu đến các backend service thông qua API. Những tác vụ cần phản hồi nhanh như đăng nhập, xem danh sách câu hỏi, xem đề thi có thể xử lý đồng bộ. Những tác vụ nặng như tải tài liệu, phân tích nội dung, gọi mô hình AI để sinh câu hỏi sẽ được đẩy qua RabbitMQ để các worker xử lý bất đồng bộ.

Kiến trúc này mang lại các lợi ích chính:
- Tách biệt nghiệp vụ theo từng domain rõ ràng.
- Dễ mở rộng từng service độc lập.
- Giảm phụ thuộc trực tiếp giữa các service.
- Phù hợp với các tác vụ AI có thời gian xử lý dài hoặc không ổn định.
- Tạo điều kiện thuận lợi cho kiểm thử, triển khai và giám sát hệ thống.

### 2.2. Sơ đồ kiến trúc tổng thể hệ thống

```mermaid
flowchart LR
    U[Giảng viên / Sinh viên / Quản trị viên] --> FE[Frontend Web]

    FE --> US[User Service]
    FE --> QBS[Question Bank Service]
    FE --> ES[Exam Service]
    FE --> AGS[AI Generation Service]

    US --> DB[(PostgreSQL)]
    QBS --> DB
    ES --> DB
    AGS --> DB
    NWS --> DB

    QBS --> RMQ[(RabbitMQ)]
    ES --> RMQ
    AGS --> RMQ
    NWS[Notification / Worker Service] --> RMQ
    AIW[AI Worker / AI Model Service] --> RMQ

    AIW --> DB
    NWS --> FE
```

### 2.3. Các thành phần chính

#### Frontend
Frontend là lớp giao tiếp với người dùng, chủ yếu phục vụ ba nhóm đối tượng:
- **Giảng viên**: tải tài liệu, yêu cầu sinh câu hỏi, chỉnh sửa và phê duyệt câu hỏi, tạo đề thi.
- **Sinh viên**: làm bài trắc nghiệm, xem kết quả, lịch sử làm bài.
- **Quản trị viên**: quản lý người dùng, môn học, trạng thái xử lý và theo dõi hệ thống.

Frontend không xử lý AI trực tiếp mà chỉ gửi yêu cầu tới backend services và hiển thị trạng thái xử lý, ví dụ: “đang phân tích tài liệu”, “đang sinh câu hỏi”, “đã hoàn thành”.

#### Backend Microservices
Các backend service được chia theo nghiệp vụ để đảm bảo mỗi service có trách nhiệm rõ ràng. Một service có thể cung cấp API đồng bộ, đồng thời phát thông điệp sang RabbitMQ để kích hoạt các tác vụ nền.

#### RabbitMQ
RabbitMQ là thành phần trung tâm cho giao tiếp bất đồng bộ. Khi một service cần giao cho service khác xử lý một tác vụ dài hoặc độc lập, nó sẽ phát thông điệp vào exchange/queue phù hợp. Nhờ đó:
- giảm coupling giữa các service;
- xử lý retry khi có lỗi tạm thời;
- cân bằng tải giữa nhiều worker;
- tăng tính ổn định cho toàn hệ thống.

#### AI Service
AI Service chịu trách nhiệm xử lý các tác vụ liên quan đến trí tuệ nhân tạo tạo sinh, bao gồm:
- trích xuất nội dung từ tài liệu;
- làm sạch và tiền xử lý văn bản;
- tạo prompt phù hợp;
- gọi mô hình AI để sinh câu hỏi;
- chuẩn hóa kết quả đầu ra trước khi lưu.

#### Database
PostgreSQL lưu trữ dữ liệu nghiệp vụ chính của hệ thống. Trong kiến trúc microservice ở mức prototype, các service có thể cùng khai thác một cụm PostgreSQL nhưng tách schema hoặc bảng theo trách nhiệm. Khi hệ thống phát triển lớn hơn, có thể tách cơ sở dữ liệu riêng cho từng service để tăng tính độc lập.

---

## 3. Microservice Architecture

### 3.1. User Service
**Nhiệm vụ chính**:
- Quản lý tài khoản người dùng.
- Xác thực và phân quyền theo vai trò.
- Lưu thông tin hồ sơ giảng viên, sinh viên, quản trị viên.
- Cung cấp thông tin người dùng cho các service khác.

**Trách nhiệm nghiệp vụ**:
- Đăng ký, đăng nhập, đổi mật khẩu.
- Quản lý vai trò: `admin`, `teacher`, `student`.
- Quản lý trạng thái tài khoản.
- Kiểm soát truy cập API theo quyền.

User Service là nền tảng bảo mật và quản trị truy cập của toàn hệ thống. Những service khác không tự quản lý danh tính người dùng mà chỉ tiêu thụ thông tin định danh do User Service cung cấp.

### 3.2. Question Bank Service
**Nhiệm vụ chính**:
- Quản lý ngân hàng câu hỏi trắc nghiệm.
- Lưu trữ câu hỏi, đáp án, chủ đề, môn học, độ khó.
- Hỗ trợ nhập câu hỏi thủ công hoặc tiếp nhận câu hỏi do AI sinh ra.
- Quản lý trạng thái câu hỏi: nháp, chờ duyệt, đã duyệt, bị từ chối.

**Trách nhiệm nghiệp vụ**:
- Giảng viên tải tài liệu lên hệ thống.
- Tạo yêu cầu sinh câu hỏi từ tài liệu.
- Nhận kết quả AI trả về và lưu câu hỏi vào ngân hàng.
- Cho phép chỉnh sửa, duyệt hoặc xóa câu hỏi.
- Hỗ trợ tìm kiếm và lọc câu hỏi theo tiêu chí.

Đây là service trung tâm của đề tài vì gắn trực tiếp với mục tiêu “tạo sinh và quản lý ngân hàng câu hỏi trắc nghiệm”.

### 3.3. Exam Service
**Nhiệm vụ chính**:
- Quản lý đề thi và các lượt làm bài.
- Sinh đề từ ngân hàng câu hỏi.
- Lưu kết quả làm bài và thống kê cơ bản.

**Trách nhiệm nghiệp vụ**:
- Tạo đề thi theo môn học, chủ đề và độ khó.
- Chọn câu hỏi theo tiêu chí hoặc theo ma trận đề.
- Quản lý thời gian làm bài, số lần làm bài.
- Lưu câu trả lời của sinh viên và chấm điểm.
- Truy xuất lịch sử làm bài và kết quả.

Exam Service giúp khai thác hiệu quả ngân hàng câu hỏi đã được tạo sinh và phê duyệt, từ đó biến dữ liệu câu hỏi thành công cụ phục vụ kiểm tra đánh giá thực tế.

### 3.4. AI Generation Service
**Nhiệm vụ chính**:
- Điều phối luồng xử lý tạo sinh câu hỏi bằng AI.
- Tiếp nhận yêu cầu từ Question Bank Service.
- Tạo job sinh câu hỏi, theo dõi trạng thái và lưu log xử lý.

**Trách nhiệm nghiệp vụ**:
- Nhận yêu cầu phân tích tài liệu.
- Phát thông điệp sang RabbitMQ để AI Worker xử lý.
- Quản lý vòng đời của job: `pending`, `processing`, `completed`, `failed`.
- Kiểm tra định dạng đầu ra từ AI trước khi chuyển cho Question Bank Service.
- Hỗ trợ retry nếu quá trình gọi AI thất bại tạm thời.

AI Generation Service đóng vai trò cầu nối giữa nghiệp vụ quản lý câu hỏi và tầng xử lý AI chuyên sâu.

### 3.5. Notification / Worker Service
**Nhiệm vụ chính**:
- Gửi thông báo trạng thái xử lý.
- Xử lý các tác vụ nền không cần phản hồi trực tiếp cho người dùng.
- Theo dõi kết quả job bất đồng bộ.

**Trách nhiệm nghiệp vụ**:
- Gửi thông báo khi job AI hoàn thành hoặc thất bại.
- Gửi sự kiện cập nhật trạng thái lên giao diện.
- Thực hiện retry hoặc dead-letter handling trong một số trường hợp lỗi.
- Có thể mở rộng để gửi email, thông báo trong ứng dụng hoặc log hệ thống.

Service này làm tăng trải nghiệm người dùng vì giảng viên không phải chờ trực tiếp trong một request dài để biết việc sinh câu hỏi đã hoàn tất hay chưa.

---

## 4. RabbitMQ Message Flow

### 4.1. Vai trò của RabbitMQ trong hệ thống
RabbitMQ được sử dụng để thực hiện **giao tiếp bất đồng bộ** giữa các service. Thay vì để service này gọi trực tiếp service khác và chờ phản hồi, một service có thể phát thông điệp tới queue hoặc exchange. Service nhận sẽ xử lý thông điệp theo thời điểm phù hợp.

Điều này đặc biệt hữu ích với các tình huống sau:
- tác vụ AI có thời gian xử lý dài;
- hệ thống có nhiều yêu cầu sinh câu hỏi cùng lúc;
- cần tách rời service tiếp nhận yêu cầu và service xử lý chuyên sâu;
- cần retry khi có lỗi mạng hoặc lỗi tạm thời từ AI model.

### 4.2. Ví dụ flow bất đồng bộ
Ví dụ điển hình của hệ thống:

**Teacher upload tài liệu → Queue → AI Worker → sinh câu hỏi → lưu DB**

Chi tiết luồng xử lý:
1. Giảng viên tải tài liệu học tập lên từ Frontend.
2. Question Bank Service tiếp nhận tài liệu và tạo bản ghi yêu cầu sinh câu hỏi.
3. Service phát một thông điệp `question.generate.request` vào RabbitMQ.
4. AI Generation Service hoặc AI Worker tiêu thụ thông điệp từ queue.
5. Worker phân tích tài liệu, xử lý văn bản và gọi mô hình Generative AI.
6. Kết quả sinh câu hỏi được chuẩn hóa thành cấu trúc dữ liệu gồm câu hỏi, đáp án, đáp án đúng, mức độ khó, chủ đề.
7. Worker phát tiếp thông điệp `question.generate.completed` hoặc lưu trực tiếp kết quả vào hệ thống.
8. Question Bank Service nhận kết quả, lưu vào PostgreSQL.
9. Notification Service gửi thông báo cho giảng viên biết quá trình đã hoàn tất hoặc thất bại.

### 4.3. Sơ đồ RabbitMQ message flow

```mermaid
sequenceDiagram
    participant T as Teacher
    participant FE as Frontend
    participant QBS as Question Bank Service
    participant RMQ as RabbitMQ
    participant AI as AI Worker
    participant DB as PostgreSQL
    participant NTF as Notification Service

    T->>FE: Upload tài liệu / yêu cầu sinh câu hỏi
    FE->>QBS: Gửi file và metadata
    QBS->>DB: Lưu thông tin tài liệu + job
    QBS->>RMQ: Publish question.generate.request
    RMQ->>AI: Deliver message
    AI->>AI: Text processing + prompt building + AI generation
    AI->>DB: Lưu kết quả câu hỏi sinh ra
    AI->>RMQ: Publish question.generate.completed
    RMQ->>NTF: Notify job completed
    NTF->>FE: Cập nhật trạng thái cho người dùng
```

### 4.4. Gợi ý thiết kế queue
Một số queue tham chiếu có thể sử dụng trong hệ thống:
- `question.generate.request`
- `question.generate.completed`
- `question.generate.failed`
- `exam.publish.event`
- `notification.dispatch`

Ngoài ra có thể bổ sung:
- **dead-letter queue** để lưu thông điệp lỗi;
- **retry queue** để thử lại các tác vụ AI thất bại tạm thời;
- **priority queue** nếu muốn ưu tiên yêu cầu theo vai trò hoặc mức độ quan trọng.

---

## 5. AI Question Generation Pipeline

### 5.1. Mục tiêu pipeline
Pipeline tạo câu hỏi là phần cốt lõi thể hiện việc ứng dụng **Generative AI** trong hệ thống. Mục tiêu không chỉ là sinh câu hỏi tự động mà còn đảm bảo dữ liệu đầu ra có cấu trúc, có thể kiểm tra, chỉnh sửa và lưu trữ an toàn trong ngân hàng câu hỏi.

### 5.2. Flow tạo câu hỏi bằng AI

**Document → Text Processing → Prompt → AI Model → Generate Questions → Save DB**

### 5.3. Diễn giải từng bước

#### Bước 1. Document
Tài liệu đầu vào có thể là giáo trình, bài giảng, đề cương môn học hoặc nội dung học tập do giảng viên tải lên. Tài liệu này thường thuộc các môn trong khối ngành kỹ thuật như Công nghệ thông tin, Điện - Điện tử, Tự động hóa hoặc các học phần liên quan.

#### Bước 2. Text Processing
Hệ thống thực hiện tiền xử lý dữ liệu:
- trích xuất văn bản từ tài liệu;
- loại bỏ nhiễu, ký tự thừa;
- chia nội dung thành các đoạn hợp lý;
- xác định chủ đề hoặc chương mục;
- chuẩn hóa đầu vào cho mô hình AI.

Đây là bước quan trọng để tăng chất lượng prompt và giảm nguy cơ AI sinh nội dung sai cấu trúc.

#### Bước 3. Prompt
Từ nội dung đã xử lý, hệ thống xây dựng prompt theo khuôn mẫu, ví dụ yêu cầu mô hình:
- sinh câu hỏi trắc nghiệm 4 lựa chọn;
- chỉ có 1 đáp án đúng;
- bám sát nội dung tài liệu;
- phân loại theo mức độ dễ, trung bình, khó;
- trả kết quả theo định dạng JSON hoặc schema có cấu trúc.

#### Bước 4. AI Model
Prompt được gửi tới mô hình Generative AI hoặc LLM. Mô hình phân tích ngữ cảnh học tập và tạo ra bộ câu hỏi phù hợp với nội dung đầu vào.

#### Bước 5. Generate Questions
Kết quả từ mô hình được kiểm tra và chuẩn hóa:
- tách câu hỏi và phương án trả lời;
- xác định đáp án đúng;
- gán chủ đề, độ khó, môn học;
- kiểm tra dữ liệu thiếu hoặc sai định dạng;
- loại bỏ các câu hỏi trùng lặp hoặc chất lượng thấp nếu cần.

#### Bước 6. Save DB
Sau khi vượt qua bước kiểm tra, câu hỏi được lưu vào Question Bank Service và PostgreSQL. Các câu hỏi có thể ở trạng thái **chờ duyệt** để giảng viên xem xét trước khi chính thức đưa vào ngân hàng đề.

### 5.4. Sơ đồ pipeline AI

```mermaid
flowchart LR
    D[Document] --> TP[Text Processing]
    TP --> P[Prompt Builder]
    P --> M[AI Model / LLM]
    M --> G[Generate Questions]
    G --> V[Validation & Structuring]
    V --> S[Save to Database]
```

---

## 6. Database Architecture

### 6.1. Tổng quan
Cơ sở dữ liệu của hệ thống cần phản ánh đầy đủ các thực thể nghiệp vụ liên quan đến người dùng, học phần, câu hỏi, đáp án, đề thi và lịch sử làm bài. Trong phạm vi phiên bản thử nghiệm, các bảng chính được tổ chức để phục vụ ba nhóm chức năng:
- quản lý người dùng và môn học;
- quản lý ngân hàng câu hỏi;
- tổ chức đề thi và ghi nhận kết quả.

### 6.2. Các bảng chính của hệ thống

#### 1. Users
Lưu thông tin người dùng của hệ thống.
- `id`
- `full_name`
- `email`
- `password_hash`
- `role`
- `status`
- `created_at`
- `updated_at`

#### 2. Courses
Lưu thông tin môn học hoặc học phần.
- `id`
- `course_code`
- `course_name`
- `description`
- `faculty`
- `created_by`
- `created_at`

#### 3. Questions
Lưu nội dung câu hỏi trắc nghiệm.
- `id`
- `course_id`
- `content`
- `topic`
- `difficulty`
- `source_type` (manual / ai_generated)
- `status` (draft / pending / approved / rejected)
- `created_by`
- `created_at`

#### 4. Answers
Lưu các phương án trả lời cho từng câu hỏi.
- `id`
- `question_id`
- `answer_text`
- `is_correct`
- `order_no`

#### 5. Exams
Lưu thông tin đề thi.
- `id`
- `course_id`
- `title`
- `description`
- `duration_minutes`
- `created_by`
- `created_at`

#### 6. Attempts
Lưu lượt làm bài của sinh viên.
- `id`
- `exam_id`
- `user_id`
- `score`
- `started_at`
- `submitted_at`
- `status`

### 6.3. Quan hệ dữ liệu cơ bản
- Một **Course** có nhiều **Questions**.
- Một **Question** có nhiều **Answers**.
- Một **Course** có nhiều **Exams**.
- Một **Exam** có nhiều **Attempts**.
- Một **User** có thể tạo nhiều **Questions**, **Exams** hoặc thực hiện nhiều **Attempts**.

Trong triển khai thực tế, hệ thống thường cần thêm bảng trung gian như `exam_questions` để biểu diễn quan hệ nhiều-nhiều giữa đề thi và câu hỏi. Tuy nhiên, để bám sát yêu cầu hiện tại, ERD dưới đây tập trung vào các bảng chính đã được nêu.

### 6.4. Sơ đồ ERD đơn giản

```mermaid
erDiagram
    USERS ||--o{ QUESTIONS : creates
    USERS ||--o{ EXAMS : creates
    USERS ||--o{ ATTEMPTS : performs

    COURSES ||--o{ QUESTIONS : contains
    COURSES ||--o{ EXAMS : contains

    QUESTIONS ||--o{ ANSWERS : has
    EXAMS ||--o{ ATTEMPTS : has

    USERS {
        bigint id
        string full_name
        string email
        string role
        string status
    }

    COURSES {
        bigint id
        string course_code
        string course_name
        string faculty
    }

    QUESTIONS {
        bigint id
        bigint course_id
        text content
        string topic
        string difficulty
        string source_type
        string status
    }

    ANSWERS {
        bigint id
        bigint question_id
        text answer_text
        boolean is_correct
        int order_no
    }

    EXAMS {
        bigint id
        bigint course_id
        string title
        int duration_minutes
        bigint created_by
    }

    ATTEMPTS {
        bigint id
        bigint exam_id
        bigint user_id
        decimal score
        datetime started_at
        datetime submitted_at
        string status
    }
```

---

## 7. Deployment Architecture

### 7.1. Nguyên tắc triển khai
Hệ thống được triển khai theo hướng các thành phần có thể vận hành độc lập nhưng vẫn phối hợp thông qua mạng nội bộ hoặc môi trường container hóa. Trong phạm vi prototype, có thể đóng gói từng thành phần thành container và triển khai trên một máy chủ hoặc một cụm máy chủ nhỏ.

### 7.2. Các thành phần triển khai

#### Frontend
- Triển khai như một ứng dụng web tĩnh hoặc SSR.
- Có thể đặt sau Nginx để phục vụ giao diện và proxy API.

#### Backend Services
- Mỗi microservice triển khai thành một service/container riêng.
- Có thể scale độc lập khi tải tăng, đặc biệt với Question Bank Service và Exam Service.

#### RabbitMQ
- Triển khai như message broker trung tâm.
- Quản lý queue, exchange, binding và theo dõi số lượng message đang chờ xử lý.

#### PostgreSQL
- Triển khai như cơ sở dữ liệu quan hệ trung tâm của hệ thống.
- Hỗ trợ backup, restore và phân quyền truy cập theo service.

#### AI Worker
- Triển khai thành một hoặc nhiều worker riêng biệt.
- Có thể mở rộng số lượng worker để tăng khả năng xử lý song song các yêu cầu sinh câu hỏi.

### 7.3. Sơ đồ triển khai

```mermaid
flowchart TB
    subgraph Client Layer
        C1[Teacher Browser]
        C2[Student Browser]
        C3[Admin Browser]
    end

    subgraph Application Layer
        FE[Frontend Web]
        US[User Service]
        QBS[Question Bank Service]
        ES[Exam Service]
        AGS[AI Generation Service]
        NWS[Notification / Worker Service]
    end

    subgraph Messaging Layer
        RMQ[(RabbitMQ)]
    end

    subgraph AI Layer
        AIW[AI Worker]
        AIM[Generative AI Model]
    end

    subgraph Data Layer
        PG[(PostgreSQL)]
    end

    C1 --> FE
    C2 --> FE
    C3 --> FE

    FE --> US
    FE --> QBS
    FE --> ES
    FE --> AGS

    US --> PG
    QBS --> PG
    ES --> PG
    AGS --> PG
    NWS --> PG

    QBS --> RMQ
    AGS --> RMQ
    NWS --> RMQ
    AIW --> RMQ

    AIW --> AIM
    AIW --> PG
```

### 7.4. Hướng triển khai thực tế
Trong môi trường phát triển và thử nghiệm, hệ thống có thể triển khai bằng **Docker Compose** với các container sau:
- `frontend`
- `user-service`
- `question-bank-service`
- `exam-service`
- `ai-generation-service`
- `notification-worker`
- `rabbitmq`
- `postgres`
- `ai-worker`

Khi mở rộng lên môi trường production, có thể chuyển sang Kubernetes hoặc một nền tảng container orchestration khác để:
- scale service tự động;
- giám sát tài nguyên;
- quản lý secret và cấu hình;
- triển khai rolling update;
- đảm bảo tính sẵn sàng cao.

---

## 8. Kết luận
Tài liệu kiến trúc này mô tả một mô hình hệ thống phù hợp với định hướng của đề tài nghiên cứu: **ứng dụng RabbitMQ kết hợp Generative AI trong phát triển hệ thống hỗ trợ tạo sinh và quản lý ngân hàng câu hỏi trắc nghiệm** phục vụ sinh viên khối ngành kỹ thuật trong giáo dục đại học.

Kiến trúc microservice giúp hệ thống dễ mở rộng và dễ bảo trì. RabbitMQ đóng vai trò trung tâm trong giao tiếp bất đồng bộ, đặc biệt hữu ích với các tác vụ AI có thời gian xử lý dài. AI Generation Service và AI Worker là hạt nhân công nghệ để tự động hóa việc sinh câu hỏi từ tài liệu học tập. Trong khi đó, Question Bank Service và Exam Service đảm nhiệm việc chuyển kết quả AI thành giá trị sử dụng thực tế trong hoạt động kiểm tra, đánh giá và quản lý học tập.

Từ kiến trúc này, nhóm nghiên cứu có thể tiếp tục phát triển prototype, xây dựng API chi tiết, thiết kế database vật lý và triển khai kiểm thử hiệu năng cho các luồng nghiệp vụ chính của hệ thống.
